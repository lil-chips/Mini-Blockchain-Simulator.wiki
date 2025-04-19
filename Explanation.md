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
`This is a beginner-friendly simulator of a blockchain. Here's what it does:`

`Creates digital wallets with cryptographic keys.`

`Sends signed transactions between wallets.`

`Stores transactions temporarily in a "mempool."`

`Every 10 seconds, groups transactions into a block.`

`Links blocks together using hashes to form a secure chain.`

`Saves the entire blockchain into a JSON file.`


<h2 data-start="1808" data-end="1842" class="">🧩 Key Concepts and Terminology</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows group relative"><span class="absolute end-2 top-2 z-10" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span>
Term | Explanation
-- | --
Blockchain | A chain of blocks, where each block contains transaction data and links to the previous one.
Hash | A unique fingerprint of data. SHA-256 is used here.
hexdigest() | Converts the hash result to a human-readable hexadecimal string.
Mempool | A temporary queue for pending transactions waiting to be added to a block.
Wallet | A pair of private/public keys used for sending and receiving.
Signature | A cryptographic proof that a transaction came from the wallet's private key.
Mining | The process of collecting transactions and packaging them into a new block.

</div></div>


📦 How the Simulator Works
Generates random transactions (every 3–6 seconds).

Bundles 1–3 transactions into a block every 10 seconds.

Links each new block to the previous one using hashes.

All blocks are saved into blockchain.json.



📜 Full Code Breakdown

🧱 Block Class
class Block:
    def __init__(self, index, timestamp, transactions, previous_hash):
        ...

Each block includes:

index: Its position in the blockchain.

timestamp: When it was created.

transactions: Transactions bundled in the block.

previous_hash: The hash of the previous block.

hash: Hash of the current block (calculated).


def calculate_hash(self):
    block_string = json.dumps(...).encode()
    return hashlib.sha256(block_string).hexdigest()
This method turns the block into a JSON string, encodes it, and hashes it using SHA-256.


🌱 Genesis Block
def create_genesis_block():
    return Block(0, time.time(), [], "0")

The first block in the chain. It has no previous block, so its previous hash is "0".


💸 Wallets and Signatures
def generate_wallet():
    sk = SigningKey.generate(curve=NIST384p)
    vk = sk.verifying_key
    return sk, vk

sk: Private key — used to sign transactions.

vk: Public key — shared for transaction verification.


✅ Transaction Signing and Verification
def sign_transaction(transaction, sk):
    ...

Converts the transaction to JSON and signs it with the private key.


def verify_transaction(transaction, signature, vk):
    ...

Re-verifies that the signature matches the transaction and public key.


🚀 Creating and Handling Transactions
def create_transaction(sender_vk_hex, receiver_vk_hex, amount, sender_sk):
    ...

Builds a transaction.

Signs it.

Returns it with the signature included.


⛏️ Mining / Block Producer
def block_producer():
    while True:
        if len(mempool) >= 1:
            ...

Every 10 seconds:

Takes 1–3 transactions from the mempool.

Creates a new block.

Adds it to the blockchain.

Saves everything to blockchain.json.


🤖 Random Transaction Generator
def random_transaction_generator():
    while True:
        ...

Every 3–6 seconds:

Generates random wallets.

Picks a random amount.

Creates a new transaction.

Adds it to the mempool.



🎬 Main Execution Logic
if __name__ == "__main__":
    ...

Starts the simulator.

Runs two background threads:

One for block creation (block_producer)

One for generating random transactions

Keeps running until manually stopped.


✅ Summary Table

Feature | What it Does
-- | --
🧱 Blocks | Stores grouped transactions, links to previous block
🔐 Wallets | Cryptographic key pairs for users
✍️ Signatures | Secures transactions
💸 Transactions | Simulated value transfers
⛏️ Mining | Groups transactions into new blocks
🗃️ Blockchain | Stores blocks and transactions
💾 Save to File | Saves blockchain to blockchain.json


