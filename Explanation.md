# 📘 Mini Blockchain Simulator – Wiki Home
Welcome to the Mini Blockchain Simulator wiki! This simulator is a fun and educational Python project that demonstrates how a basic blockchain works — including wallets, transactions, cryptographic signatures, and block creation.



## 📚 Table of Contents
* [🧠 Super Simple Blockchain Explanation](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-super-simple-blockchain-explanation)

* [🧩 Key Concepts and Terminology](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-key-concepts-and-terminology)

* [📦 How the Simulator Works](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-how-the-simulator-works)

* [📜 Full Code Breakdown](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-full-code-breakdown)

* [🧱 Block Class](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-block-class)

* [🌱 Genesis Block](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-genesis-block)

* [💸 Wallets and Signatures](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-wallets-and-signatures)

* [✅ Transaction Signing and Verification](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-transaction-signing-and-verification)

* [🚀 Creating and Handling Transactions](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-creating-and-handling-transactions)

* [⛏️ Mining / Block Producer](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#%EF%B8%8F-mining--block-producer)

* [🤖 Random Transaction Generator](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-random-transaction-generator)

* [🎬 Main Execution Logic](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-main-execution-logic)

* [✅ Summary Table](https://github.com/lil-chips/Mini-Blockchain-Simulator/wiki/_new#-summary-table)



## 🧠 Super Simple Blockchain Explanation
**This is a beginner-friendly simulator of a blockchain. Here's what it does:**

**Creates digital wallets with cryptographic keys.**

**Sends signed transactions between wallets.**

**Stores transactions temporarily in a "mempool."**

**Every 10 seconds, groups transactions into a block.**

**Links blocks together using hashes to form a secure chain.**

**Saves the entire blockchain into a JSON file.**




## 📦 How the Simulator Works
**Generates random transactions (every 3–6 seconds).**

**Bundles 1–3 transactions into a block every 10 seconds.**

**Links each new block to the previous one using hashes.**

**All blocks are saved into blockchain.json.**



## 📜 Full Code Breakdown

### 🧱 Block Class
`class Block:`
    `def __init__(self, index, timestamp, transactions, previous_hash):`
        `...`

**Each block includes:**

**index: Its position in the blockchain.**

**timestamp: When it was created.**

**transactions: Transactions bundled in the block.**

**previous_hash: The hash of the previous block.**

**hash: Hash of the current block (calculated).**


`def calculate_hash(self):`
    `block_string = json.dumps(...).encode()`
    `return hashlib.sha256(block_string).hexdigest()`
**This method turns the block into a JSON string, encodes it, and hashes it using SHA-256.**


## 🌱 Genesis Block
`def create_genesis_block():`
    `return Block(0, time.time(), [], "0")`

**The first block in the chain. It has no previous block, so its previous hash is "0".**


## 💸 Wallets and Signatures
`def generate_wallet():`
    `sk = SigningKey.generate(curve=NIST384p)`
    `vk = sk.verifying_key`
    `return sk, vk`

**sk: Private key — used to sign transactions.**

**vk: Public key — shared for transaction verification.**


## ✅ Transaction Signing and Verification
`def sign_transaction(transaction, sk):`
    `...`

**Converts the transaction to JSON and signs it with the private key.**


`def verify_transaction(transaction, signature, vk):`
    `...`

**Re-verifies that the signature matches the transaction and public key.**


## 🚀 Creating and Handling Transactions
`def create_transaction(sender_vk_hex, receiver_vk_hex, amount, sender_sk):`
    `...`

**Builds a transaction.**

**Signs it.**

**Returns it with the signature included.**


## ⛏️ Mining / Block Producer
`def block_producer():`
    `while True:`
        `if len(mempool) >= 1:`
            `...`

**Every 10 seconds:**

**Takes 1–3 transactions from the mempool.**

**Creates a new block.**

**Adds it to the blockchain.**

**Saves everything to blockchain.json.**


## 🤖 Random Transaction Generator
`def random_transaction_generator():`
    `while True:`
        `...`

**Every 3–6 seconds:**

**Generates random wallets.**

**Picks a random amount.**

**Creates a new transaction.**

**Adds it to the mempool.**



## 🎬 Main Execution Logic
`if __name__ == "__main__":`
    `...`

**Starts the simulator.**

**Runs two background threads:**

**One for block creation (block_producer)**

**One for generating random transactions**

**Keeps running until manually stopped.**


## ✅ Summary Table

**Feature | What it Does**
**-- | --**
**🧱 Blocks | Stores grouped transactions, links to previous block**
**🔐 Wallets | Cryptographic key pairs for users**
**✍️ Signatures | Secures transactions**
**💸 Transactions | Simulated value transfers**
**⛏️ Mining | Groups transactions into new blocks**
**🗃️ Blockchain | Stores blocks and transactions**
**💾 Save to File | Saves blockchain to blockchain.json**


