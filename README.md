# Private Ethereum Network Lab (Geth)

**Author:** William Wu\
**Project Type:** Individual University Project (Cryptography)\
**Completed:** May 2025\
**Tools:** Go Ethereum (`geth` v1.9.15-stable), Linux

## Overview

This repository documents a hands-on Cryptography lab focused on deploying and interacting with a local, private Ethereum blockchain using Geth (`geth-linux-amd64-1.9.15-0f77f34b`):

1. Defining a custom genesis block (`genesis.json`) and initialising a private Ethereum network.
2. Creating accounts, setting an etherbase, and mining blocks via Proof-of-Work (Ethash).
3. Unlocking accounts, submitting transactions, inspecting the transaction pool (`txpool`), and mining transactions into blocks.

---

## Part I - Running a Private Ethereum Network

### 1.1 Create `genesis.json`

Created `genesis.json` inside `<project-dir>` to define the initial block of the private blockchain with a custom Chain ID (`2025`), low difficulty (`1`), and gas limit (`2100000`):

```json
{
  "config": {
    "chainId": 2025,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "gasLimit": "2100000",
  "difficulty": "1",
  "alloc": {}
}
```

### 1.2 Initialise the Blockchain

Navigated to the extracted Geth directory and initialised the custom genesis state:

```bash
cd <project-dir>/geth-linux-amd64-1.9.15-0f77f34b
./geth --datadir ~/ethereum_data init <project-dir>/genesis.json
```

This wrote the custom genesis block and initialised both `chaindata` and `lightchaindata` databases.

### 1.3 Launch the Geth Console

Started the private Ethereum node with peer discovery disabled (`--nodiscover`) and opened the interactive JavaScript console:

```bash
./geth --datadir ~/ethereum_data --networkid 2025 --nodiscover console
```

Verified the initial block height inside the console:

```javascript
> eth.blockNumber
0
```

---

## Part II - Creating Accounts and Mining Tokens

### 2.1 Create Accounts

Created two Ethereum accounts inside the Geth console, each generating a keystore file encrypted with its own passphrase:

```javascript
> eth.accounts
[]

> personal.newAccount()
Passphrase: <passphrase-1>
Repeat passphrase: <passphrase-1>
// Generated Account 0: 0xb5e080fae58905b90b767ad9bca8f555ee934a27

> personal.newAccount()
Passphrase: <passphrase-2>
Repeat passphrase: <passphrase-2>
// Generated Account 1: 0x0cf84098ae0ab2c5aec1f628c2551e10b676bc10
```

### 2.2 Set Etherbase and Start Mining

Assigned the first account as the `etherbase` (coinbase) to receive mining rewards, then started mining with 4 threads:

```javascript
> miner.setEtherbase(eth.accounts[0])
true

> miner.start()
```

### 2.3 Stop Mining and Check Rewards

After mining reached block `125`, stopped the miner and checked the accumulated reward balance:

```javascript
> miner.stop()
> eth.blockNumber
125
> eth.getBalance(eth.coinbase)
625000000000000000000
```

*(625 ETH in Wei, from 5 ETH block reward × 125 blocks mined.)*

---

## Part III - Creating Transactions and Mining into Blocks

### 3.1 Unlock Sender Account and Submit Transaction

Unlocked Account 0 using its passphrase and submitted a transaction to Account 1:

```javascript
> personal.unlockAccount(eth.accounts[0])
Passphrase: <passphrase-1>
true

> eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1]})
// Returned transaction hash (e.g. 0xb0e2dd9f...269dfd96)
```

### 3.2 Inspect the Transaction Pool

Verified the transaction entered the pending pool before being mined into a block:

```javascript
> txpool.content
```

Confirmed the transaction appeared under `pending` with `gas: "0x5208"` (21,000 gas), `gasPrice: "0x3b9aca00"` (1 Gwei), `nonce: "0x0"`, and `blockNumber: null`.

### 3.3 Mine Pending Transaction into a Block

Restarted the miner to include the pending transaction in a new block:

```javascript
> miner.start()
```

Logs confirmed block `220` sealed with `txs=1`, `gas=21000`, and `fees=2.1e-05` ETH.

### 3.4 Check Final Balances

Converted account balances from Wei to Ether to inspect the final state:

```javascript
> web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")
1505

> web3.fromWei(eth.getBalance(eth.accounts[1]), "ether")
0
```

*(Note: `eth.sendTransaction` was called without specifying a `value` parameter, so `value` defaulted to `0x0` Wei while gas fees were processed as expected.)*

---

## Key Concepts Demonstrated

* **Genesis Configuration:** Defining chain parameters, consensus rules, and initial state with `genesis.json`.
* **Keystore Management:** Generating ECDSA key pairs protected by passphrases via `personal.newAccount()`.
* **Proof-of-Work Mining:** DAG generation, thread allocation, and canonical chain block sealing via Ethash.
* **Transaction Lifecycle:** Account unlocking, submitting signed transactions, inspecting `txpool.content`, and mining transactions into blo
