# Attestations

Attestations are a way to prove that you still have access to your cold keys: your cold XCH key and your cold EVM address. Each attestation is a signature over a message containing a 32-byte challenge and your validator index.

## Challenges

The warp.green attestations service issues the challenges. Each challenge is the header hash of a recent Chia block: the service takes the block 64 blocks below the current peak, then uses the header hash of the transaction block before it. A header hash cannot be predicted before its block exists, so a valid attestation proves the key was used after that block. Along with each challenge, the service publishes the block height it came from and links to that block on [XCHscan](https://xchscan.com/) and [SpaceScan](https://www.spacescan.io/), so anyone can check that the challenge equals the block's header hash.

Challenges are numbered by week:

* Up to week 12, a new challenge is issued every week (7 days).
* From week 13, each challenge lasts 28 days and covers four weeks: week 13 is labelled 'Weeks #13-16', and the next challenge is week 17.

The service creates the next challenge the first time it is queried after the current one expires (7 or 28 days). Validators are expected to submit both a Chia and an EVM attestation for each challenge. Once a 28-day challenge is 14 days old, the service's `/notifications` endpoint lists each validator that has not submitted both. Weekly challenges are replaced after 7 days, so they are never listed.

During deployment, validator 0 instead generates a random challenge via:

```
python3 cli.py rekey create-challenge
```

{% hint style="info" %}
The attestations are part of the 'rekey' module - you'll follow a similar process to [rekey](rekeying.md) or update the portal.
{% endhint %}

Example challenge:

```
e5c6ef33e66149c6e0d694ebe3f2325ea5ac2a84e66635ce0a4355ce912443ca
```

## Chia attestation

Once you have the challenge, run:

```
python3 cli.py rekey sign-challenge --challenge [challenge] --validator-index [index]
```

{% hint style="info" %}
You can run all the attestation commands on a machine that does NOT have your hot keys in the config. Simply clone the 'cli' repository on your computer and copy config.json (with hot keys removed).
{% endhint %}

{% hint style="info" %}
By default, your public cold key is taken from the config. If you're just setting things up, specify your public key using the optional `--pubkey [tangem-public-key]` switch.
{% endhint %}

Remember to replace `[challenge]` with the given challenge and `[index]` with your assigned validator index. The command will generate a QR code and save it to 'qr.png.'

Example command output:

```
$ python3 cli.py rekey sign-challenge --challenge e5c6ef33e66149c6e0d694ebe3f2325ea5ac2a84e66635ce0a4355ce912443ca --validator-index 2
Message: b'Validator #2 attests having access to their cold private XCH key by signing this message with the following challenge: e5c6ef33e66149c6e0d694ebe3f2325ea5ac2a84e66635ce0a4355ce912443ca'
Message hash: e9a9144b1d4455448cf317b4d5da231c0e0893355c323e438ac1e3234f7fc7e9
Message to sign: e9a9144b1d4455448cf317b4d5da231c0e0893355c323e438ac1e3234f7fc7e9
Your validator index: 2
Validator public key: 8a5c3c9d08d667775d0045335b8c90941763cd00a8cd6ed867c03db243da9b4c227a7012859b9355376df297bd5d8811
Validator puzzle hash: 0830d088496e4d541012794d1ee6efcec4fdbe15fc7a4e2315a3ff4a9f939d0f
Validator address: xch1pqcdpzzfdex4gyqj09x3aeh0emz0m0s4l3ayugc450l548unn58s98cm7f
QR code data: {"validator_index": 2, "address": "xch1pqcdpzzfdex4gyqj09x3aeh0emz0m0s4l3ayugc450l548unn58s98cm7f", "message": "0xe9a9144b1d4455448cf317b4d5da231c0e0893355c323e438ac1e3234f7fc7e9", "bridge": true}
QR code saved to qr.png
```

To sign the challenge, open the Ozone Wallet app on your phone and sign in to the account associated with your validator Tangem card. Press the settings icon in the top right of the screen, and select 'Sign Messages.'

On the new screen, you'll have a QR icon in the top right corner - press on it, and scan the contents of the previously-generated QR code. The message field should be auto-filled with the `Message hash` outputted by the previous `cli.py` command.

{% hint style="info" %}
If you can't view 'qr.png', simply copy the JSON string after 'QR code data' and put it into any QR code generator (such as [this one](https://www.qr-code-generator.com/)). Scan the resulting QR code with Ozone. **DO NOT** simply copy the hash/JSON - the `"bridge": true` part of the JSON tells Ozone to use a special signing method.
{% endhint %}

After following the on-screen instructions (tap Tangem card, enter PIN, etc.), you'll see a box saying 'Signature' that contains JSON. Your attestation is a string in the following format: `{validator_index}-{signature}`, with both values taken from the JSON. Submit it as described in [Submitting attestations](#submitting-attestations).

Example attestation:

```
2-8bec3988424a2939facc24d83baf571e4dd4a91f7267ed4f61e3d85de9970e02c075e21f43ed98bb529b17f86d43e42f01d6767fa8439576a9708
45de508a41374a3774f8f357d5f90b539a3cf98334d89f9b11dd546244f6f15e1725128ba7e
```

Anyone can  verify the given attestation using:

```
python3 cli.py rekey verify-challenge --challenge [challenge] --sig [attestation]
```

{% hint style="info" %}
If your config has not been set up yet, this command also supports the `--pubkey [tangem-public-key]` switch.
{% endhint %}

Example command output:

```
python3 cli.py rekey verify-challenge --challenge e5c6ef33e66149c6e0d694ebe3f2325ea5ac2a84e66635ce0a4355ce912443ca --sig 2-8bec3988424a2939facc24d83baf571e4dd4a91f7267ed4f61e3d85de9970e02c075e21f43ed98bb529b17f86d43e42f01d6767fa8439576a9708
45de508a41374a3774f8f357d5f90b539a3cf98334d89f9b11dd546244f6f15e1725128ba7e
Message: b'Validator #2 attests having access to their cold private XCH key by signing this message with the following challenge: e5c6ef33e66149c6e0d694ebe3f2325ea5ac2a84e66635ce0a4355ce912443ca'
Message hash: e9a9144b1d4455448cf317b4d5da231c0e0893355c323e438ac1e3234f7fc7e9
Signature is valid!
```


## EVM attestation

The EVM attestation proves access to your cold EVM address (the Ethereum cold address you shared during [deployment](deployment.md)). It is an [EIP-712](https://eips.ethereum.org/EIPS/eip-712) typed-data signature made with that address over:

* Domain: `name` = `warp.green Validator Attestations`, `version` = `1` (no chain id or verifying contract)
* Primary type: `AttestationMessage`, with fields `challenge` (`bytes32`, the current challenge) and `validatorIndex` (`uint8`, your validator index)

The attestation uses the same `{validator_index}-{signature}` format as the Chia attestation. The signature must be hex without a `0x` prefix; the service rejects a prefixed one as `Invalid signature`. The attestations service recovers the signing address from the signature and accepts the attestation only if it matches the cold EVM address registered for your validator index.

{% hint style="info" %}
The attestations service also checks each Chia attestation against the cold XCH key registered for your validator index, and accepts only one attestation per validator, chain, and challenge.
{% endhint %}

## Submitting attestations

Submit each Chia and EVM attestation to the attestations service ([source](https://github.com/warpdotgreen/attestations-api)). It exposes:

* `GET /challenge`: the current challenge, as `week`, `challenge`, `time_proof` (the block height and explorer links), and `created_at`.
* `POST /attestation`: submits an attestation for the current challenge. The JSON body is `{"chain_type": "chia", "attestation": "{validator_index}-{signature}"}`, with `chain_type` set to `evm` for the EVM attestation. If the signature does not verify against your registered cold key or address, or an attestation for that chain and challenge already exists, the service returns HTTP 400 with the reason.
* `GET /overview`: recent challenges and the attestations submitted for each.

During deployment, there is no service challenge: validator 0 creates one with `rekey create-challenge`, and you send your Chia attestation to validator 0, who verifies it with `rekey verify-challenge` and reacts with a 'check' emoji to the message containing it. Any validator may verify any attestation and react the same way.
