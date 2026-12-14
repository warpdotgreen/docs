# Deployment

## Prerequisites

Before beginning this process, you should have:

* Synced Chia full node
* Synced Ethereum full node
* A Coinbase Cloud account and access to your base RPC URL (details in step 1)
* A Nostr relay (empty public key whitelist)
* Access to the machine you intend to run the validator software on
* Two hardware wallets, one for Ethereum (e.g., Trezor) and one for Chia (Tangem)
* &#x20;The Ozone wallet app installed on your phone

{% hint style="info" %}
Note: For testnet deployment, you don't need the Chia/Ethereum full nodes to get everything set up (see details in step 1). However, you should still sync nodes to test the setup is working as a whole.
{% endhint %}

## Step 0: Generate Keys

First, install the validator software from [here](https://github.com/warpdotgreen/cli) by following the [instructions](https://github.com/warpdotgreen/cli?tab=readme-ov-file#install). You'll then need generate your two (Chia/EVM) hot keys and a Nostr private key by running:

```bash
python3 cli.py keys generate-xch-key
python3 cli.py keys generate-eth-key
python3 cli.py keys generate-nostr-key
```

{% hint style="info" %}
Even if you're deploying on testnet, take the scenario seriously and handle keys properly.
{% endhint %}

{% hint style="info" %}
When running the commands, you'll see `Warning: Failed to load config.json` - ignore the warning for now, as we'll set up the config in later steps.
{% endhint %}

It is up to you if you want to back up mnemonics - a majority of validators can always rekey the portal. In the next step, you're going to use:

* Chia/Ethereum private keys (hex format)
* Nostr mnemonic

Before proceeding, please send a message that follows the template below on the deployment channel:

```
Validator #{validator_index}

Nostr relay: wss://{your-relay-domain}
Nostr public key: {your-newly-generated-nostr-pubkey-hex}

Ethereum hot address: {your-newly-generated-eth-address}
Ethereum cold address: {your-eth-hardware-wallet-address}

Chia hot key: {your-newly-generated-xch-pubkey-hex}
Chia cold key: {your-tangem-pubkey}

Attestation: {validator_index}-{your-signature}
```

{% hint style="info" %}
To get your Tangem public key, you'll need to use Ozone. Connect your Tangem card to the app. Once you're on the main screen (which displays your wallet balance), press on 'Settings' in the top right corner. Select 'Sign Messages' and put any message in the message field. Once you sign it, your card's key will be found in the response JSON ("pubkey").
{% endhint %}

{% hint style="info" %}
Please see '[Attestations](attestations.md)' to see how to generate an attestation for your cold XCH key. Note that the config is not yet set, so you'll need to use the optional `--pubkey` switch.
{% endhint %}

{% hint style="info" %}
A validator's index can always be used to get their details from lists. For example, in the `multisig_keys` list we'll set below, `multisig_keys[index]` will contain the multisig (cold) key of the validator for a given index. Note that these are 'code' lists - i.e., numbering starts at 0. Please do NOT make everything confusing by identifying yourself with a negative index.
{% endhint %}

Once you send the message, you may proceed to the next step and save the private keys in the config file.

## Step 1: Set up config.json

In the root of the 'cli' local copy, create a file called 'config.json' and paste the following template:

```json
{
  "xch": {
    "chia_root_or_chia_url": "",
    "agg_sig_data": "",
    "my_hot_private_key": "",
    "portal_threshold": 0,
    "portal_keys": [],
    "multisig_threshold": 0,
    "multisig_keys": [],
    "per_message_toll": 1000000000,
    "portal_launcher_id": "",
    "min_height": 0,
    "sign_min_height": 0,
    "monitoring_url": ""
  },
  "eth": {
    "rpc_url": "",
    "my_hot_private_key": "",
    "hot_addresses": [],
    "portal_threshold": 0,
    "deployer_safe_address": "",
    "create_call_address": "0x7cbB62EaA69F79e6873cD1ecB2392971036cFAa4",
    "portal_address": "",
    "erc20_bridge_address": "",
    "millieth_address": "",
    "portal_impl_codehash": "",
    "wei_per_message_toll": 10000000000000,
    "min_height": 0,
    "sign_min_height": 0,
    "monitoring_url": ""
  },
  "bse": {
    "rpc_url": "",
    "my_hot_private_key": "",
    "hot_addresses": [],
    "portal_threshold": 0,
    "l1_block_contract_address": "0x4200000000000000000000000000000000000015",
    "deployer_safe_address": "",
    "create_call_address": "0x9b35Af71d77eaf8d7e40252370304687390A1A52",
    "portal_address": "",
    "erc20_bridge_address": "",
    "millieth_address": "",
    "portal_impl_codehash": "",
    "wei_per_message_toll": 10000000000000,
    "min_height": 0,
    "sign_min_height": 0
  },
  "nostr": {
    "my_mnemonic": "",
    "relays": [],
    "control_stop_authors": [],
    "control_start_authors": []
  }
}
```

From the previous step, you should fill:

* `xch.my_hot_private_key` with your hot XCH key
* `eth.my_hot_private_key` and `bse.my_hot_private_key` with your hot Ethereum key
* `nostr.my_mnemonic` with your Nostr mnemonic

After all validators have submitted their details, validator 0 will send a message containing values for:

* `xch.portal_keys` and `xch.multisig_keys`
* `eth.hot_addresses` = `bse.hot_addresses`
* `nostr.relays`
* `nostr.control_stop_authors` and `nostr.control_start_authors`: the Nostr public keys (64-character hex) allowed to stop and start signing. Both lists must be non-empty and must not share a key. See [Control channel](#control-channel) below.

The message will also contain a list of public keys to add to your Nostr server whitelist. At this point, you may can set:

* `xch.chia_root_or_chia_url`
  * If you're running a node locally, replace this key with `xch.chia_root` and set it to the location of the 'mainnet' folder (e.g., `/home/yakuhito/.chia-testnet11/mainnet`)
  * If you are on testnet and your node is still syncing, replace the key with `xch.chia_url` and set it to `https://testnet.fireacademy.io`. Please make sure to switch it with the option above (`xch.chia_root`) once you're synced!
* `xch.agg_sig_data`: This is a constant that is specific to the network you're running.&#x20;
  * Testnet: `37a90eb5185a9c4439a91ddc98bbadce7b4feba060d50116a067de66bf236615` ([source](https://github.com/Chia-Network/chia-blockchain/blob/f6874394e22ffa7d947f3f12f4bb3f0ea9bae1a3/chia/util/initial-config.yaml#L35))&#x20;
  * Mainnet: `ccd5bb71183532bff220ba46c268991a3ff07eb358e8255a65c30a2dce0e5fbb` ([source](https://github.com/Chia-Network/chia-blockchain/blob/f6874394e22ffa7d947f3f12f4bb3f0ea9bae1a3/chia/util/initial-config.yaml#L19))
* `xch.portal_threshold`, `eth.portal_threshold`, `bse.portal_threshold`: Set to 3 for testnet, 6 for mainnet
* `xch.multisig_threshold`: Set to 2 for testnet, 6 for mainnet
* `xch.sign_min_height`: The minimum number of confirmations a message needs to have on Chia for it to be signed. Used to prevent attacks exploiting re-orgs - set this value to 5 for testnet and 32 for mainnet ([source](https://docs.chia.net/consensus-analysis/)).
* `eth.rpc_url`: Point this to your Ethereum RPC URL.
  * If you're on testnet and waiting for your node to sync, you can set the value to an Alchemy/Infura/etc. RPC URL. However, please make sure to make it point to your node later, as you should test your whole infrastructure.
* `eth.sign_min_height` and `bse.sign_min_height`: The minimum number of confirmations a message needs to have on L1 for it to be signed. Please see [this post](https://web.archive.org/web/20250615115903/https://jumpcrypto.com/writing/bridging-and-finality-op-and-arb/) about finality. For mainnet, set this value to 64 (2 epochs). For testnet, set the value to 10 (\~2 minutes) for Base and 64 for Ethereum (Sepolia).
* `xch.monitoring_url` and `eth.monitoring_url` (optional): The Chia and Ethereum monitoring URLs you were given for the validator status page. When set, `listen` checks the Chia height every 120 seconds and the Ethereum height every 60 seconds, and pings the URL when the height has changed. This replaces `monitor-chia.sh` and `monitor-eth.sh` from the [monitoring](https://github.com/warpdotgreen/monitoring) repository. Leave a value empty to disable it. Base is not monitored, so there is no `bse.monitoring_url`.
* `bse.rpc_url`: You can create a Coinbase Cloud account [here](https://portal.cloud.coinbase.com/). You'll be allowed to create a node for free (i.e., get an API key).
  * For mainnet, the value should look like this: `https://api.developer.coinbase.com/rpc/v1/base/[api-key]`
  * For testnet, please ensure that you select 'Base Sepolia' (i.e., testnet) before copying the URL. It's somewhere on the page, and the default is mainnet even if you 'created' a testnet node. The value should look like this: `https://api.developer.coinbase.com/rpc/v1/base-sepolia/[api-key]`

{% hint style="info" %}
Don't forget to update your Nostr server's pubkey whitelist - Validator 0 will share the list after all validators have submitted their attestations.
{% endhint %}

## Step 2:  Deploy contracts

Validator 0 will deploy the portal singleton on XCH and a multisig on each EVM network (Ethereum and Base). Once addresses are shared, fill in the following config values:

* `xch.portal_launcher_id` - Launcher id of portal singleton (will be sent in a message)
* `xch.min_height` - First block when messages can be sent. Will also be included in the message.
* `eth.deployer_safe_address` and `bse.deployer_safe_address`: This is the cold key multisig. Get the addresses from the message and access them using the Safe{Wallet} app. Check that the threshold and addresses are set appropriately (same values as config).

In the Safe app, a deployment transaction will also be created shortly after. After updating the config, you can verify the transactions using:

```
python3 cli.py deployment get-evm-deployment-data --weth-address meth --tip 30 --chain [chain-id]
```

{% hint style="info" %}
Slightly different versions of the solidity compiler might generate different addresses. Check the addresses from the output against what you got from Validator 0 - on mainnet, a specific docker image will be used, which you will be able to use yourself to get the same address.
{% endhint %}

Where `[chain-id]` is either 'eth' or 'bse.' For each EVM network, you can go on to fill the following config values:

* `portal_address`: The address of the portal. In the deploy command output, you can find it under `Tx 2: deploy TransparentUpgradeableProxy` as `Predicted address`.
* `erc20_bridge_address`: The address of the `ERC20Bridge` contract. It's the `Predicted address` under `Tx 3: deploy ERC20Bridge`.
* `millieth_address`: The address of the `MilliETH` contract. It's the `Predicted address` under `Tx 0: deploy MilliETH`.
* `portal_impl_codehash`: The keccak-256 hash of the runtime bytecode of the Portal logic contract (the `Predicted address` under `Tx 1: deploy Portal`), i.e., the implementation that the proxy at `portal_address` points to. The bytecode can only be read once validator 0 has executed the deployment, so fill this value in after that (see below). Before signing a message from or to that chain, the validator reads the implementation behind the proxy and compares its code hash with this value: for a message from the chain, at the block that contains the message; for a message to the chain, at the latest block. On a mismatch, it holds the message and does not sign it. After an approved portal upgrade, update this value to the hash of the new implementation.

{% hint style="info" %}
To allow the Portal contract to be updated, it'll be deployed behind a standard proxy called "TransparentUpgradeableProxy." The address of the 'Portal' contract is the 'logic address' (it implements the current logic of the portal, which means the address can change). However, when specifying the portal address, always refer to the address of the proxy contract, as that is the contract that runs the logic (e.g., sends and receives messages).
{% endhint %}

Once the transaction has enough confirmations, it will be executed by validator 0. You'll then be able to fill in the remaining config values:

* `eth.min_height` and `bse.min_height`: the block that the contract deployment transaction was confirmed at.
* `eth.portal_impl_codehash` and `bse.portal_impl_codehash`: read the implementation address from the proxy and hash its code. For example, with Foundry's `cast`:

```bash
cast keccak $(cast code $(cast implementation [portal-address] --rpc-url [rpc-url]) --rpc-url [rpc-url])
```

Check that the implementation address `cast implementation` returns is the Portal logic address from the deploy command output.

## Step 3: Run validator

Before starting, create an empty file named `stops` next to `config.json`:

```bash
touch stops
```

When running from source, create it in the root of the 'cli' local copy. When using the Docker image, create it on the host and mount it at `/app/stops`, as shown in the [cli README](https://github.com/warpdotgreen/cli/blob/master/README.md) (`-v "$(pwd)"/stops:/app/stops`). A file created inside the container is lost when the container is replaced.

The validator uses this file to remember stop notes from the control channel (see below). If the file is missing, the validator logs `WARNING: Could not find the 'stops' file in the app's folder; please create an empty one` and keeps stop notes in memory only, so they are forgotten on restart. If the file cannot be read or written, or contains anything other than the stop notes the validator wrote to it, the validator stops signing until it is fixed. Do not edit it by hand.

You're now ready to run the validator software! Start it using:

```
python3 cli.py listen
```

{% hint style="info" %}
At startup, `listen` exits with an error if `nostr.control_stop_authors` or `nostr.control_start_authors` is missing, empty, contains a key that is not 64-character hex, or shares a key with the other list, or if no control relays are configured. It also exits if `xch.portal_launcher_id` or any of the `portal_address`, `erc20_bridge_address`, `millieth_address`, and `portal_impl_codehash` keys for `eth` and `bse` is absent, or if the launcher id or one of the addresses is not valid hex. It does not catch values left empty: with an empty `portal_impl_codehash`, the validator starts normally and then holds every message from or to that chain. Fill in every value before starting.
{% endhint %}

## Control channel

Signing is gated by a Nostr control channel. Before signing or broadcasting a signature, the validator fetches text notes written by the keys in `nostr.control_stop_authors` and `nostr.control_start_authors` and decides whether it may continue:

* A stop note is a note from a stop author whose entire text is `stop <id>`. A start note is a note from a start author whose entire text is `start <id>`. Any other note is ignored.
* The validator signs only when all of these hold: (1) at least one stop note exists; (2) every stop note has a start note with the same id, dated no earlier than 120 seconds before the stop (an older start cannot cancel a later stop); (3) no start note has an id without a stop note. Ids are compared case-insensitively. In every other case, it does not sign.
* A note dated more than 120 seconds ahead of the validator's clock is ignored until the clock is within 120 seconds of that date.
* Every stop note seen is saved to the `stops` file, so it still applies if it later disappears from the relays.
* The notes are read from `nostr.control_relays` if set, otherwise from `nostr.relays`. At least `nostr.control_relay_quorum` relays (default 5, or all relays if fewer are configured) must answer; otherwise, the validator stops signing until they do.

A newly deployed validator does not sign until a stop author has published `stop <id>` and a start author has published `start <id>` with the same id. Authors publish notes with:

```
python3 cli.py control stop [id]
python3 cli.py control start [id]
```

Each command asks for the author's Nostr mnemonic, refuses a key that is not in the matching author list, and publishes the note to the control relays. To sign on one machine and publish from another, use `control sign-stop` / `control sign-start`, then pass a file containing the printed event JSON (or `-` to read it from standard input) to `control publish-signed-stop` / `control publish-signed-start`.

The control channel can only pause and resume signing. It cannot make the validator sign anything that the spend policy below would refuse.

## Spend policy

Before signing a message, the validator re-checks it against the chain it came from, using the routes in the config (`xch.portal_launcher_id` and, for `eth` and `bse`, `portal_address`, `erc20_bridge_address`, `millieth_address`, and `portal_impl_codehash`). Only messages created by the bridge apps are signed:

* From Chia: the message must come from a CAT burner (unwrapping an ERC-20) or a locker (wrapping a CAT or XCH) whose puzzles, destination, receiver, and amount match the configured routes. For a locker, the WrappedCAT contract on the destination chain must also match the expected bytecode and settings.
* From or to Ethereum or Base: the portal implementation on that chain must match `portal_impl_codehash`.
* From Ethereum or Base: the message must come from the configured `ERC20Bridge` (wrapping an ERC-20 or ether) or from a WrappedCAT contract (unwrapping a CAT), with the transaction's amounts, tip, and balance changes matching the message.

Each check ends in one of four results. The three that block signing are logged:

* `accept`: the message is signed.
* `reject` (logged as `REJECTED`): the message is marked as rejected and is never signed.
* `retry` (logged as `RETRY`): the data needed for the check was not available yet (for example, an RPC call failed); the message is checked again later.
* `hold` (logged as `HOLD`): the portal implementation does not match `portal_impl_codehash`; the message is not signed while the mismatch persists. For a message from Ethereum or Base, a mismatch found when the message is first read is logged as `portal impl hold; leaving unsigned`; the check before signing logs `HOLD`.
