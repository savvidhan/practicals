# Blockchain Fundamentals – Practical Viva Questions and Answers

**Subject:** Blockchain Fundamentals (7IT08)  
**Course:** B.E. Information Technology  
**University:** SGBAU

---

## Table of Contents

1. [Practical 1 – SHA-256 Hashing and Digital Signature](#practical-1--sha-256-hashing-and-digital-signature)
2. [Practical 2 – Blockchain of Blocks](#practical-2--blockchain-of-blocks)
3. [Practical 3 – Simple Storage Smart Contract](#practical-3--simple-storage-smart-contract)
4. [Practical 4 – ERC-20 Token Development](#practical-4--erc-20-token-development)
5. [Practical 5 – Web3 Application Using Web3.js](#practical-5--web3-application-using-web3js)
6. [Practical 6 – Web3 DApp with MetaMask](#practical-6--web3-dapp-with-metamask)
7. [Practical 7 – Hyperledger Fabric Architecture](#practical-7--hyperledger-fabric-architecture)
8. [Practical 8 – Emerging Blockchain Platform (Kadena)](#practical-8--emerging-blockchain-platform-kadena)

---

# Practical 1 – SHA-256 Hashing and Digital Signature

### Basic Concepts

**Q1. What is Blockchain?**

Blockchain is a distributed digital ledger that stores transactions in blocks linked together using cryptographic hashes.

**Q2. What is SHA-256?**

SHA-256 stands for Secure Hash Algorithm 256-bit. It is a cryptographic hash function that generates a fixed 256-bit hash value.

**Q3. What is the output size of SHA-256?**

It produces a 256-bit (32-byte) hash, represented by 64 hexadecimal characters.

**Q4. What is a hash function?**

A hash function converts input data of any size into a fixed-size output called a hash.

**Q5. What are the characteristics of SHA-256?**

1. Fixed-size output.
2. Deterministic.
3. Fast computation.
4. Preimage resistance.
5. Collision resistance.
6. Avalanche effect.

**Q6. What is a deterministic hash function?**

A deterministic hash function always produces the same output for the same input.

**Q7. What is the Avalanche Effect?**

A small change in the input produces a significantly different hash output.

**Q8. What is Preimage Resistance?**

It is computationally infeasible to find the original input from its hash.

**Q9. What is Collision Resistance?**

It is computationally difficult to find two different inputs that produce the same hash.

**Q10. Can we convert a hash back into the original message?**

No. Cryptographic hashing is designed to be a one-way process.

**Q11. What is the difference between Encryption and Hashing?**

- Encryption is reversible using the appropriate decryption key.
- Hashing is a one-way process and is not designed to be reversed.

**Q12. What are the applications of SHA-256?**

1. Blockchain security.
2. Data integrity verification.
3. Digital signatures.
4. Password storage systems (as part of suitable password-hashing schemes).

### Digital Signature

**Q13. What is a Digital Signature?**

A digital signature is a cryptographic technique used to verify the authenticity and integrity of a digital message or document.

**Q14. What are the two keys used in a digital signature?**

1. Private Key.
2. Public Key.

**Q15. What is a Private Key?**

A private key is a secret cryptographic key used to create a digital signature.

**Q16. What is a Public Key?**

A public key is shared with others and used to verify a digital signature.

**Q17. Which key is used for signing?**

The private key.

**Q18. Which key is used for verification?**

The corresponding public key.

**Q19. What happens if a signed message is modified?**

Signature verification fails because the message content has changed.

**Q20. What is ECDSA?**

ECDSA stands for Elliptic Curve Digital Signature Algorithm. It is used to create and verify digital signatures.

**Q21. Which elliptic curve is used in this practical?**

SECP256k1.

**Q22. Which cryptographic library is used for digital signatures in Python?**

The `ecdsa` library.

**Q23. Which Python library is used for SHA-256?**

The built-in `hashlib` library.

### Python Program

**Q24. What is hashlib?**

`hashlib` is a built-in Python library that provides cryptographic hash algorithms such as SHA-256.

**Q25. What is the use of `hashlib.sha256()`?**

It creates a SHA-256 hash object.

**Q26. What is the use of `update()`?**

It provides input data to the hash object.

**Q27. What is the use of `hexdigest()`?**

It returns the hash value in hexadecimal format.

**Q28. Why do we use `encode('utf-8')`?**

Hash functions process bytes, so the string must be converted into bytes before hashing.

**Q29. What is the use of `SigningKey.generate()`?**

It generates a new private key.

**Q30. What is the use of `get_verifying_key()`?**

It obtains the public verification key corresponding to the private key.

**Q31. What is the use of `sign()`?**

It creates a digital signature using the private key.

**Q32. What is the use of `verify()`?**

It checks whether the signature is valid for the given message using the public key.

**Q33. Why does the signature change every time the program runs?**

Because a new random key pair is generated each time the program executes.

**Q34. What is the purpose of this practical?**

To understand SHA-256 hashing, the avalanche effect and digital signature generation and verification.

---

# Practical 2 – Blockchain of Blocks

### Basic Concepts

**Q1. What is a Blockchain?**

Blockchain is a growing list of records called blocks, which are linked using cryptographic hashes.

**Q2. What is a Block?**

A block is a data structure that stores information, the previous block's hash and its own hash.

**Q3. What is a Genesis Block?**

The Genesis Block is the first block of a blockchain. It has no previous block.

**Q4. What is the previous hash?**

It is the hash value of the block immediately before the current block.

**Q5. Why is the previous hash important?**

It connects blocks together and helps detect changes in earlier blocks.

**Q6. What happens if data in a block is modified?**

The block's hash changes, which breaks its connection with subsequent blocks.

**Q7. What is the purpose of SHA-256 in blockchain?**

It generates a unique hash representation of block contents.

**Q8. What are the important characteristics of blockchain?**

1. Immutable.
2. Distributed.
3. Persistent.
4. Tamper-evident.

**Q9. What is Immutability?**

Immutability means that recorded data cannot be easily changed without detection.

**Q10. What is a Distributed Ledger?**

A distributed ledger is a database shared and maintained across multiple network participants.

**Q11. Is blockchain limited to financial transactions?**

No. Blockchain can store different types of data.

### Python Program

**Q12. Which Python library is used in this practical?**

The `hashlib` library.

**Q13. Do we need to install hashlib separately?**

No. It is included in Python's standard library.

**Q14. Why do we create a Block class?**

To represent each block and store its index, data, previous hash and current hash.

**Q15. What information is stored in each block in this practical?**

1. Index.
2. Data.
3. Previous Hash.
4. Block Hash.

**Q16. Why is the previous hash of the Genesis Block set to "0"?**

Because the Genesis Block is the first block and has no previous block.

**Q17. What is the use of `calculate_hash()`?**

It calculates the SHA-256 hash of the block's contents.

**Q18. What is the use of `self` in Python?**

`self` refers to the current object of the class.

**Q19. What is the use of `__init__()`?**

It is a constructor method that initializes the object's attributes.

**Q20. Why do we use `blockchain[-1].hash`?**

It accesses the hash of the last block in the blockchain list.

**Q21. How is Block 1 connected to the Genesis Block?**

Block 1 stores the hash of the Genesis Block as its previous hash.

**Q22. How is Block 2 connected to Block 1?**

Block 2 stores the hash of Block 1 as its previous hash.

**Q23. What happens if the data of Block 1 is changed?**

Its hash changes, and Block 2's previous hash no longer matches it.

**Q24. Does this practical create a real distributed blockchain?**

No. It creates a simple blockchain simulation using Python. It does not implement network distribution or consensus.

**Q25. What is the purpose of this practical?**

To create a chain of at least three blocks, including a Genesis Block, and understand hash-based linking.

---

# Practical 3 – Simple Storage Smart Contract

### Basic Concepts

**Q1. What is a Smart Contract?**

A smart contract is a program stored and executed on a blockchain according to predefined rules.

**Q2. What is Solidity?**

Solidity is a high-level programming language used to develop smart contracts, especially on Ethereum.

**Q3. What is Remix IDE?**

Remix is a browser-based development environment used to write, compile, deploy and test Solidity smart contracts.

**Q4. Do we need to install Remix IDE?**

No. Remix IDE can be accessed through a web browser.

**Q5. What is Ethereum?**

Ethereum is a blockchain platform that supports smart contracts and decentralized applications.

**Q6. What is EVM?**

EVM stands for Ethereum Virtual Machine. It executes smart contract bytecode on Ethereum.

**Q7. What is a State Variable?**

A state variable stores data in the smart contract's persistent blockchain storage.

**Q8. What is the purpose of `uint256`?**

It represents an unsigned 256-bit integer.

**Q9. What is the purpose of the `public` keyword?**

It makes a function or variable accessible according to Solidity's public visibility rules.

**Q10. What is the purpose of the `view` keyword?**

It indicates that a function reads contract state but does not modify it.

### SimpleStorage Contract

**Q11. What is SimpleStorage?**

SimpleStorage is a smart contract that stores a number and provides functions to set and retrieve it.

**Q12. What is the purpose of `storedNumber`?**

It stores the number permanently in the contract's state.

**Q13. What is the purpose of the `set()` function?**

It changes the value of the `storedNumber` variable.

**Q14. What is the purpose of the `get()` function?**

It returns the currently stored number.

**Q15. What is the difference between `set()` and `get()`?**

- `set()` modifies blockchain state and requires a transaction.
- `get()` reads blockchain state and does not require a transaction when called externally as a view call.

**Q16. Why does `set()` require gas?**

Because it changes the smart contract's stored data.

**Q17. Why is `get()` free when called externally?**

Because it is a read-only call and does not create a blockchain transaction.

**Q18. What is Gas?**

Gas is the unit used to measure computational work performed on Ethereum.

**Q19. What is Remix VM?**

Remix VM is a built-in simulated blockchain environment used to test smart contracts.

**Q20. What is contract deployment?**

Contract deployment means publishing the compiled smart contract to a blockchain network.

**Q21. What happens after deploying a smart contract?**

The contract is assigned a blockchain address and can be interacted with.

**Q22. What is a compiler?**

A compiler converts source code into another executable representation, such as EVM bytecode.

**Q23. What is the purpose of the Solidity Compiler tab?**

It compiles Solidity source code and reports compilation errors.

**Q24. What is the purpose of the Deploy & Run Transactions tab?**

It deploys smart contracts and allows users to interact with their functions.

**Q25. What is the purpose of this practical?**

To write, compile and deploy a SimpleStorage smart contract using Solidity and Remix IDE.

---

# Practical 4 – ERC-20 Token Development

### Basic Concepts

**Q1. What is a Token?**

A token is a digital asset created and managed by a smart contract on a blockchain.

**Q2. What is ETH?**

ETH is the native cryptocurrency of the Ethereum network.

**Q3. What is the difference between ETH and an ERC-20 token?**

ETH is Ethereum's built-in cryptocurrency, whereas ERC-20 tokens are created and managed through smart contracts.

**Q4. What is ERC-20?**

ERC-20 stands for Ethereum Request for Comments 20. It defines a standard interface for fungible tokens on Ethereum.

**Q5. What is a Fungible Token?**

A fungible token is interchangeable with another unit of the same token. Every unit has equal value.

**Q6. What is a Non-Fungible Token (NFT)?**

An NFT is a unique digital asset that is not interchangeable on a one-to-one basis with another NFT.

**Q7. What is the difference between Fungible and Non-Fungible Tokens?**

- Fungible tokens are interchangeable.
- Non-fungible tokens are unique.

**Q8. What are the main functions of ERC-20?**

1. `name()`
2. `symbol()`
3. `totalSupply()`
4. `balanceOf()`
5. `transfer()`
6. `approve()`
7. `transferFrom()`

**Q9. What is the purpose of `balanceOf()`?**

It returns the token balance of a specified account.

**Q10. What is the purpose of `transfer()`?**

It transfers tokens from the caller's account to another account.

**Q11. What is the purpose of `approve()`?**

It allows another account to spend a specified number of tokens on behalf of the token owner.

**Q12. What is the purpose of `transferFrom()`?**

It transfers tokens from an account using an approved allowance.

**Q13. What is `totalSupply()`?**

It returns the total number of token units in circulation as defined by the contract.

### OpenZeppelin

**Q14. What is OpenZeppelin?**

OpenZeppelin provides secure, community-audited implementations of smart contract standards such as ERC-20.

**Q15. Why do we use OpenZeppelin?**

It provides tested implementations and reduces the need to write token logic from scratch.

**Q16. What is inheritance in Solidity?**

Inheritance allows a contract to reuse the properties and functions of another contract.

**Q17. What does `contract MyToken is ERC20` mean?**

It means that MyToken inherits the functionality of the ERC20 contract.

**Q18. What is the purpose of the constructor?**

The constructor executes once when the contract is deployed and initializes the contract.

**Q19. What is the purpose of `_mint()`?**

It creates new tokens and assigns them to a specified address.

**Q20. What is `msg.sender`?**

It represents the address that called the current function.

### Decimals, ABI and Bytecode

**Q21. How many decimal places are used by default in this practical's ERC-20 token?**

18 decimal places.

**Q22. Why do we multiply the initial supply by `10 ** decimals()`?**

To convert the human-readable token supply into the smallest on-chain units.

**Q23. What is ABI?**

ABI stands for Application Binary Interface. It is a JSON description of a smart contract's functions and events.

**Q24. Why is ABI required?**

Applications and wallets use ABI to understand and interact with smart contract functions.

**Q25. What is Bytecode?**

Bytecode is the low-level compiled code executed by the Ethereum Virtual Machine.

**Q26. What is the difference between ABI and Bytecode?**

- ABI describes how to interact with a contract.
- Bytecode contains the compiled executable contract code.

**Q27. What is Gas?**

Gas measures the computational work required to execute operations on Ethereum.

**Q28. Which operation generally costs more gas: deployment or balanceOf?**

Deployment generally costs more gas because it creates a contract on the blockchain. `balanceOf()` is a read operation and is free when called externally.

**Q29. What is the token name and symbol used in this practical?**

- Token Name: MyCollegeToken
- Token Symbol: MCT

**Q30. If the initial supply is 1000 tokens and 100 tokens are transferred, what are the balances?**

- Sender: 900 tokens.
- Receiver: 100 tokens.

**Q31. What is the purpose of this practical?**

To create and deploy an ERC-20 fungible token, transfer tokens and inspect ABI, bytecode and gas costs.

---

# Practical 5 – Web3 Application Using Web3.js

### Basic Concepts

**Q1. What is Web3.js?**

Web3.js is a JavaScript library used to interact with Ethereum blockchain networks and smart contracts.

**Q2. What is Web3?**

Web3 refers to a decentralized internet ecosystem that uses blockchain and related technologies.

**Q3. What is Node.js?**

Node.js is a JavaScript runtime environment that allows JavaScript code to execute outside a web browser.

**Q4. What is npm?**

npm stands for Node Package Manager. It is used to install and manage JavaScript packages.

**Q5. What is Ganache?**

Ganache is a local blockchain emulator used to develop and test Ethereum applications.

**Q6. Why do we use Ganache?**

It provides a local blockchain environment with test accounts and test ETH.

**Q7. What is a Provider?**

A provider is the connection point through which an application communicates with a blockchain node.

**Q8. What is the Ganache RPC URL used in this practical?**

`http://localhost:7545`

**Q9. What is an RPC URL?**

RPC stands for Remote Procedure Call. It is an endpoint through which an application communicates with a blockchain node.

**Q10. What is ABI?**

ABI is a JSON description of the smart contract's functions, parameters, return types and other interface information.

**Q11. Why is ABI required in Web3.js?**

Web3.js uses ABI to understand how to interact with smart contract functions.

**Q12. What is a Contract Instance?**

A contract instance is an object created using the contract address and ABI to interact with a deployed smart contract.

**Q13. How do we create a contract instance?**

```javascript
const contract = new web3.eth.Contract(
    contractABI,
    contractAddress
);
```

**Q14. What is the purpose of `web3.eth.getAccounts()`?**

It retrieves the available accounts from the connected blockchain provider.

### Call and Send

**Q15. What is `.call()`?**

`.call()` is used to execute read-only smart contract functions without creating a blockchain transaction.

**Q16. What is `.send()`?**

`.send()` is used to execute state-changing smart contract functions by submitting a transaction.

**Q17. What is the difference between `.call()` and `.send()`?**

- `.call()` reads data and does not require transaction gas.
- `.send()` changes blockchain state and requires gas.

**Q18. What is Gas Price?**

Gas price is the amount of cryptocurrency paid per unit of gas.

**Q19. What is Gas Limit?**

Gas limit is the maximum amount of gas allowed for a transaction.

**Q20. What is a Transaction Hash?**

A transaction hash is a unique identifier used to identify a blockchain transaction.

**Q21. What is a Block Number?**

It identifies the position of a block in the blockchain.

**Q22. What is `gasUsed`?**

It represents the amount of gas consumed by a transaction.

### Program and Execution

**Q23. Which smart contract is used in Practical 5?**

SimpleStorage.

**Q24. Which two functions are used in SimpleStorage?**

- `set()` – Writes a value.
- `get()` – Reads a value.

**Q25. What is the purpose of `prompt-sync`?**

It is a Node.js package used to accept user input from the terminal.

**Q26. What is the purpose of `require()`?**

It loads modules or packages into a Node.js program using CommonJS.

**Q27. What is the purpose of `async` and `await`?**

They are used to work with asynchronous operations and promises.

**Q28. What is the command to initialize a Node.js project?**

```bash
npm init -y
```

**Q29. What is the command to install Web3.js?**

```bash
npm install web3
```

**Q30. What is the command to install prompt-sync?**

```bash
npm install prompt-sync
```

**Q31. How do we execute the JavaScript application?**

```bash
node interact.js
```

**Q32. What is the difference between Remix and Web3.js?**

- Remix provides a graphical interface for writing, compiling, deploying and testing contracts.
- Web3.js allows applications to interact programmatically with deployed contracts.

**Q33. What is the purpose of this practical?**

To develop a Node.js application using Web3.js that connects to Ganache and interacts with a deployed smart contract.

---

# Practical 6 – Web3 DApp with MetaMask

### DApp Basics

**Q1. What is a DApp?**

DApp stands for Decentralized Application. It is an application that interacts with blockchain using smart contracts.

**Q2. What are the three main components of a DApp?**

1. Frontend.
2. Smart Contract Backend.
3. Wallet.

**Q3. Which technologies are used for the frontend in this practical?**

HTML5, CSS3 and JavaScript ES6.

**Q4. What is MetaMask?**

MetaMask is a browser wallet used to connect to blockchain networks, manage accounts and sign transactions.

**Q5. What is the role of MetaMask in a DApp?**

It connects the user to the blockchain, provides account access and requests approval for transactions.

**Q6. What is Web3.js?**

Web3.js is a JavaScript library that connects the frontend application to blockchain and smart contracts.

**Q7. What is the role of Ganache?**

Ganache provides a local Ethereum blockchain for testing.

**Q8. What is the difference between a traditional application and a DApp?**

Traditional applications generally depend on centralized servers, whereas DApps use blockchain-based smart contracts and decentralized infrastructure.

### HTML, CSS and JavaScript

**Q9. What is the purpose of HTML?**

HTML defines the structure and elements of a webpage.

**Q10. What is the purpose of CSS?**

CSS controls the appearance, layout, colours and styling of a webpage.

**Q11. What is the purpose of JavaScript?**

JavaScript handles user interactions, application logic and blockchain communication.

**Q12. What are the three files used in this practical?**

1. `index.html`
2. `app.js`
3. `styles.css`

**Q13. What is the purpose of `index.html`?**

It creates the DApp interface containing buttons, input fields and display areas.

**Q14. What is the purpose of `app.js`?**

It handles MetaMask connection, smart contract interaction and transaction processing.

**Q15. What is the purpose of `styles.css`?**

It provides styling and visual design to the DApp.

### MetaMask and Web3.js

**Q16. What is `window.ethereum`?**

It is the Ethereum provider object exposed by MetaMask in the browser.

**Q17. What is the purpose of `eth_requestAccounts`?**

It requests the user's permission to access their MetaMask accounts.

**Q18. What is the purpose of `new Web3(window.ethereum)`?**

It creates a Web3 instance using the provider injected by MetaMask.

**Q19. How is a contract instance created?**

```javascript
contract = new web3.eth.Contract(
    contractABI,
    contractAddress
);
```

**Q20. What is a Contract Address?**

It is the unique blockchain address of a deployed smart contract.

**Q21. What is ABI?**

ABI is a JSON interface that describes the smart contract's functions and how to interact with them.

### Transaction Processing

**Q22. What is the difference between `.call()` and `.send()`?**

- `.call()` reads data without gas.
- `.send()` changes blockchain state and requires gas.

**Q23. Why does a MetaMask popup appear during `set()`?**

Because `set()` changes blockchain state and requires the user's transaction approval.

**Q24. Why does no MetaMask popup appear during `get()`?**

Because `get()` is a read-only operation.

**Q25. What is Transaction Hash?**

It is the unique identifier of a blockchain transaction.

**Q26. What is Gas Used?**

It represents the computational gas consumed by a transaction.

**Q27. What is Block Number?**

It identifies the block in which a transaction is recorded.

**Q28. What is Chain ID?**

Chain ID is a numeric identifier used to distinguish blockchain networks.

**Q29. Which Chain ID is used for Ganache in this practical?**

1337.

**Q30. Which RPC URL is used for Ganache?**

`http://127.0.0.1:7545`

**Q31. Why do we use a local HTTP server?**

It serves the frontend files through HTTP so the browser can load and run the DApp.

**Q32. Which command starts the local HTTP server in this practical?**

```bash
python -m http.server 8000
```

**Q33. Which URL is used to open the DApp?**

`http://localhost:8000/index.html`

**Q34. What happens if the user rejects a MetaMask transaction?**

The transaction is not approved and the application can display an error message.

**Q35. What is the purpose of this practical?**

To develop a browser-based DApp that connects to a smart contract using Web3.js and MetaMask.

---

# Practical 7 – Hyperledger Fabric Architecture

### Blockchain Types

**Q1. What is Hyperledger Fabric?**

Hyperledger Fabric is a permissioned blockchain platform designed mainly for enterprise applications.

**Q2. What is a Permissioned Blockchain?**

A permissioned blockchain allows only authorized participants to join and interact with the network.

**Q3. What is a Permissionless Blockchain?**

A permissionless blockchain allows anyone to participate in the network.

**Q4. Give examples of Permissionless Blockchains.**

Bitcoin and Ethereum.

**Q5. Give examples of Permissioned Blockchains.**

Hyperledger Fabric, Corda and Quorum.

**Q6. What is the difference between Permissioned and Permissionless Blockchain?**

- Permissioned blockchain has controlled access.
- Permissionless blockchain allows open participation.

**Q7. What is the main purpose of Hyperledger Fabric?**

It is designed to provide a permissioned blockchain environment for enterprise applications.

### Hyperledger Fabric Components

**Q8. What is a Peer?**

A peer is a network node that maintains a copy of the ledger, validates transactions and executes chaincode.

**Q9. What is an Orderer?**

An orderer arranges endorsed transactions in a fixed sequence and creates blocks.

**Q10. What is a Channel?**

A channel is a private communication path between selected organizations.

**Q11. What is a Ledger?**

A ledger is a distributed database that stores transaction history and current asset values.

**Q12. What are the two components of a Ledger?**

1. Blockchain.
2. World State.

**Q13. What is Blockchain in the Ledger?**

It stores the immutable transaction history.

**Q14. What is World State?**

World State stores the current values of assets.

**Q15. What is Chaincode?**

Chaincode is application code that implements business rules in Hyperledger Fabric.

**Q16. What is Certificate Authority (CA)?**

Certificate Authority issues digital certificates and authenticates network participants.

**Q17. Why are digital certificates used?**

They help identify and authenticate authorized participants in the network.

**Q18. What is Modular Architecture?**

Modular architecture allows different components of the blockchain system to be configured or replaced according to requirements.

### Consensus and Transaction Processing

**Q19. What is Consensus?**

Consensus is the process through which network participants agree on the valid state of the blockchain.

**Q20. What is BFT?**

BFT stands for Byzantine Fault Tolerance. It is a consensus approach that allows participants to reach agreement despite certain faulty or malicious participants.

**Q21. What are the four phases of Hyperledger Fabric transaction processing described in the manual?**

1. Endorsement.
2. Ordering.
3. Validation.
4. Commit.

**Q22. What happens during Endorsement?**

The client submits a transaction to endorsing peers. Peers simulate its execution and return signed endorsements if valid.

**Q23. What happens during Ordering?**

The orderer collects endorsed transactions, arranges them in order and creates blocks.

**Q24. What happens during Validation?**

Peers check endorsement signatures, policies and transaction validity.

**Q25. What happens during Commit?**

Valid transactions are added to the ledger and the world state is updated.

**Q26. Does Hyperledger Fabric require mining like Proof of Work?**

No. It does not require Proof-of-Work mining.

**Q27. What are the advantages of Hyperledger Fabric?**

1. No mining.
2. Energy efficiency.
3. Fast transaction finality.
4. Private channels.
5. Customizable endorsement policies.
6. Enterprise access control.

### Enterprise Applications

**Q28. What is TradeLens?**

TradeLens was a blockchain-based shipping documentation platform built on Hyperledger Fabric, described in the practical manual.

**Q29. Which company is associated with TradeLens in this practical?**

Maersk.

**Q30. What problem did TradeLens address?**

It addressed delays and manual verification in international shipping documentation.

**Q31. What is Tracr?**

Tracr is a diamond-tracking platform described in the manual for recording diamond history and authenticity.

**Q32. Which company is associated with Tracr?**

De Beers.

**Q33. What is the purpose of Tracr?**

It helps track diamonds through the supply chain and verify their authenticity.

**Q34. What is the difference between Bitcoin and Hyperledger Fabric?**

- Bitcoin is permissionless and mainly used for digital currency.
- Hyperledger Fabric is permissioned and designed for enterprise applications.

**Q35. What is the purpose of this practical?**

To understand Hyperledger Fabric architecture and distinguish between permissioned and permissionless blockchains.

---

# Practical 8 – Emerging Blockchain Platform (Kadena)

### Blockchain Evaluation

**Q1. Why do we need alternative blockchain platforms?**

Alternative platforms aim to address limitations related to scalability, transaction speed, privacy, security and cost.

**Q2. What are the limitations of Bitcoin mentioned in the practical?**

Bitcoin supports approximately 7 TPS and lacks general-purpose smart contracts.

**Q3. What are the limitations of Ethereum mentioned in the practical?**

High gas fees during congestion and environmental concerns associated with Proof of Work.

**Q4. What are the main criteria used to evaluate a blockchain?**

1. Consensus Mechanism.
2. Scalability and Performance.
3. Security Model.

**Q5. What is Consensus Mechanism?**

It is the process through which network participants agree on the canonical blockchain state.

**Q6. What is PoW?**

Proof of Work is a consensus mechanism that uses computational work to validate transactions.

**Q7. What is PoS?**

Proof of Stake is a consensus mechanism in which participants stake cryptocurrency to take part in validation.

**Q8. What is BFT?**

Byzantine Fault Tolerance is a consensus approach that enables participants to agree despite certain faulty or malicious nodes.

**Q9. What is DPoS?**

Delegated Proof of Stake combines Proof of Stake with community voting to select validators.

**Q10. What is TPS?**

TPS stands for Transactions Per Second. It measures transaction throughput.

**Q11. What is Latency?**

Latency is the time taken for a transaction to reach finality.

**Q12. What is Bandwidth?**

Bandwidth is the amount of data that can be transferred over a network in a given time.

**Q13. What is Sharding?**

Sharding divides a blockchain network into smaller parts to enable parallel processing.

**Q14. What is a Sidechain?**

A sidechain is a separate blockchain connected to a main blockchain.

**Q15. What is a Layer-2 Solution?**

A Layer-2 solution processes transactions outside the main blockchain and periodically settles them on the main chain.

### Kadena

**Q16. What is Kadena?**

Kadena is a blockchain platform designed to improve scalability, privacy and security.

**Q17. What are the main features of Kadena?**

1. Scalable BFT consensus.
2. Pact smart contract language.
3. Key rotation.
4. Symmetric on-chain encryption.
5. Incremental hashing.
6. Double Ratchet protocol.

**Q18. What is Scalable BFT?**

It is Kadena's consensus algorithm, described in the manual as being based on Raft and designed to support thousands of nodes.

**Q19. What is Raft?**

Raft is a consensus algorithm used to maintain agreement among distributed nodes through leader-based coordination and log replication.

**Q20. What is Incremental Hashing?**

Incremental hashing updates the hash as new log entries are added.

**Q21. What is Key Rotation?**

Key rotation is the process of periodically changing cryptographic keys to improve security.

**Q22. What is Symmetric Encryption?**

Symmetric encryption uses the same secret key for encryption and decryption.

**Q23. What is the Double Ratchet Protocol?**

It is a cryptographic protocol that helps maintain confidentiality by continuously evolving cryptographic keys.

### Pact Smart Contract Language

**Q24. What is Pact?**

Pact is a Turing-incomplete smart contract language developed for Kadena.

**Q25. Why is Pact Turing-incomplete?**

It limits programming complexity and makes contracts easier to analyze, audit and test.

**Q26. What are the important features of Pact?**

1. Keysets.
2. Modules.
3. Tables.
4. Human-readable contracts.
5. Deterministic execution.
6. Immutable variables.

**Q27. What are Keysets in Pact?**

Keysets provide authorization mechanisms that control access to contract modules and tables.

**Q28. What are Modules in Pact?**

Modules contain and organize smart contract business logic.

**Q29. What are Tables in Pact?**

Tables store data and use access controls to restrict access.

**Q30. What is the difference between Turing-complete and Turing-incomplete languages?**

- Turing-complete languages support general computation, including unrestricted looping.
- Turing-incomplete languages restrict certain computational capabilities.

**Q31. Why is Pact considered safer?**

Its limited programming complexity makes smart contracts easier to analyze, audit and test.

### Kadena Transaction Process

**Q32. What are the main stages of Kadena transaction processing?**

1. Transaction Origination.
2. Replication and Consensus.
3. Smart Contract Execution.

**Q33. What happens during Transaction Origination?**

The user signs and broadcasts a transaction. A leader node receives it and adds it to an immutable log.

**Q34. What happens during Replication and Consensus?**

The leader broadcasts the transaction to other nodes. Nodes verify the leader's signature, replicate the log and calculate their own incremental hashes.

**Q35. What is Quorum?**

Quorum is the required number of nodes whose agreement is needed to commit a transaction.

**Q36. What happens during Smart Contract Execution?**

The system verifies signatures, compiles Pact code and executes the business logic.

**Q37. What is Rollback?**

Rollback reverts changes when an error occurs during transaction execution.

### Pact Execution and Determinism

**Q38. What are the three execution modes of Pact?**

1. Contract Definition.
2. Transaction Execution.
3. Querying.

**Q39. What is Contract Definition?**

It defines the contract structure and business logic.

**Q40. What is Transaction Execution?**

It executes the business logic encoded in a smart contract.

**Q41. What is Querying?**

Querying retrieves contract data without changing the blockchain state.

**Q42. What is Pervasive Determinism?**

It is the concept in Kadena where consensus and transaction execution are designed to produce predictable and consistent results.

**Q43. Why is determinism important in blockchain?**

It ensures that network nodes obtain consistent results from transaction execution.

### Comparison

**Q44. What is the difference between Kadena and Ethereum?**

- Kadena uses Pact, a Turing-incomplete smart contract language.
- Ethereum commonly uses Solidity, which is Turing-complete.
- Kadena emphasizes scalability, privacy and deterministic execution.
- Ethereum supports a broad ecosystem of smart contracts and DApps.

**Q45. What is the purpose of this practical?**

To study and evaluate an emerging blockchain platform and understand its consensus, scalability, security and smart contract features.

---

# Important One-Line Revision Questions

| Question | Answer |
|---|---|
| SHA-256 output size | 256 bits |
| SHA-256 hexadecimal length | 64 characters |
| Python hashing library | hashlib |
| Python digital signature library | ecdsa |
| Elliptic curve used in Practical 1 | SECP256k1 |
| First block of blockchain | Genesis Block |
| Hash algorithm used in Practical 2 | SHA-256 |
| Smart contract language | Solidity |
| Smart contract IDE | Remix |
| Ethereum virtual machine | EVM |
| Solidity storage type used | uint256 |
| ERC-20 token type | Fungible |
| Token name in Practical 4 | MyCollegeToken |
| Token symbol | MCT |
| ERC-20 default decimals in this practical | 18 |
| ABI full form | Application Binary Interface |
| Web3.js purpose | Blockchain interaction using JavaScript |
| Node.js purpose | JavaScript runtime |
| Ganache purpose | Local blockchain emulator |
| Web3 read operation | .call() |
| Web3 write operation | .send() |
| DApp full form | Decentralized Application |
| MetaMask purpose | Wallet and transaction signing |
| Ganache Chain ID in Practical 6 | 1337 |
| Hyperledger Fabric type | Permissioned blockchain |
| Hyperledger transaction phases | Endorsement, Ordering, Validation, Commit |
| Peer purpose | Maintains ledger and executes chaincode |
| Orderer purpose | Orders transactions and creates blocks |
| Chaincode purpose | Implements business rules |
| Certificate Authority purpose | Issues digital certificates |
| Kadena smart contract language | Pact |
| Pact type | Turing-incomplete |
| Kadena consensus | Scalable BFT |
| Kadena execution modes | Definition, Execution, Querying |
| Kadena transaction stages | Origination, Replication and Consensus, Smart Contract Execution |

---

# Final Viva Preparation Tips

1. Learn the aim of each practical.
2. Understand the purpose of every tool and technology used.
3. Remember important functions and commands from the programs.
4. Understand the difference between `.call()` and `.send()`.
5. Learn the difference between permissioned and permissionless blockchains.
6. Remember the four phases of Hyperledger Fabric transaction processing.
7. Understand Pact, Scalable BFT and Kadena transaction processing.
8. Be prepared to explain the output of each practical.
9. Practise explaining each practical in your own words.
10. If the examiner asks about a function, explain its purpose and give a simple example.

**Best of luck with your Blockchain Fundamentals practical viva!**
