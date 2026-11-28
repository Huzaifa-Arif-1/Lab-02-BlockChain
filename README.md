# Blockchain Lab 02: Transactions, Blocks, and Integrity Validation
 
| | |
|---|---|
| **Name** | Huzaifa Arif |
| **Roll No** | 132251129 |
| **Semester** | 8 |
| **Course** | Introduction to Blockchain |
 
---
 
## 1. Objective
 
This lab shows how a simple blockchain works. It has three main ideas:
 
1. A transaction is checked before it is accepted (insufficient funds check).
2. Accepted transactions are grouped into a block. Each block stores the hash of the previous block.
3. If someone changes old data, the hash no longer matches and the change is detected.
> **Note:** This is a simplified toy model. It does not have digital signatures, nonce checking, or consensus like a real blockchain.
 
---
 
## 2. Files in this repository
 
| File | Description |
|---|---|
| `solution.py` | Python code for the lab |
| `README.md` | This report |
 
---
 
## 3. Setup (Linux commands)
 
```bash
mkdir Lab02Huzaifa
cd Lab02Huzaifa
nano solution.py
ls
```
 
| Command | What it does |
|---|---|
| `mkdir Lab02Huzaifa` | Creates a folder for the lab |
| `cd Lab02Huzaifa` | Moves into that folder |
| `nano solution.py` | Opens an editor to save the code as `solution.py` |
| `ls` | Lists files to confirm `solution.py` was created |
 
---
 
## 4. Commands used to run the lab
 
```bash
python3 solution.py
python3 solution.py --tamper
python3 -m py_compile solution.py
```
 
| Command | What it does |
|---|---|
| `python3 solution.py` | Runs the code normally. The chain is valid. |
| `python3 solution.py --tamper` | Changes an amount after the block is created. The chain becomes invalid. |
| `python3 -m py_compile solution.py` | Checks the code for syntax errors without running it. No output means no errors. |
 
---
 
## 5. How the code works
 
The code has three main functions:
 
| Function | Purpose |
|---|---|
| `digest(obj)` | Creates a SHA-256 hash (fingerprint) of any data |
| `make_block(index, previous, transactions)` | Creates a block with height, previous hash, transactions, and its own hash |
| `validate(chain)` | Checks every block: (1) the hash matches the content, (2) `previous_hash` matches the previous block |
 
Main program flow:
 
1. Start with balances: Alice = 100, Bob = 10.
2. Check each transaction. If the sender has enough balance, accept it. Otherwise, reject it.
3. Create the genesis block (height 0, previous hash is 64 zeros).
4. Create block 1 with the accepted transactions and the genesis hash as `previous_hash`.
5. Validate the chain.
6. If `--tamper` is used, change the first amount from 60 to 999 and validate again.
---
 
## 6. Results
 
### Balances step by step
 
| Stage | Alice | Bob | Result |
|---|---|---|---|
| Start | 100 | 10 | |
| Tx 1: Alice sends 60 to Bob | 40 | 70 | Accepted |
| Tx 2: Bob sends 50 to Alice | 90 | 20 | Accepted |
 
Final balances: **Alice = 90, Bob = 20**
 
### Validation results
 
| Check | Result |
|---|---|
| Before tamper | `True` (hash links correct) |
| After tamper | `False` (block 1 content changed) |
 
### Program output
 
```
ACCEPTED: [{'from': 'Alice', 'to': 'Bob', 'amount': 60, 'nonce': 1}, {'from': 'Bob', 'to': 'Alice', 'amount': 50, 'nonce': 1}] BALANCES: {'Alice': 90, 'Bob': 20}
CHAIN: [(0, 'a6f9467941b1'), (1, 'd6a1a4a2a158')]
VALID BEFORE TAMPER: (True, 'hash links correct')
VALID AFTER TAMPER: (False, 'block 1 content changed')
PASS: transaction admission and tamper evidence demonstrated.
```
 
---
 
## 7. Block structure
 
- **Genesis block:** height 0, `previous_hash` is sixty-four zeros, and it has its own hash.
- **Block 1:** height 1, contains the accepted transactions, and `previous_hash` equals the genesis block hash.
---
 
## 8. Chain diagram
 
```
GENESIS BLOCK                     BLOCK 1
+---------------------------+     +---------------------------------+
| height: 0                 |     | height: 1                       |
| previous_hash: 000...000  |     | previous_hash: a6f9467941b1...  |
| hash0: a6f9467941b1...    | --> | transactions: Alice->Bob 60,    |
+---------------------------+     |               Bob->Alice 50     |
                                  | hash1: d6a1a4a2a158...          |
                                  +---------------------------------+
```
 
Short form: `GENESIS[hash0] -> BLOCK1[previous_hash=hash0; hash1]`
 
`hash1` is the fingerprint of the block body. If the amount or the order of transactions changes, `hash1` also changes.
 
---
 
## 9. How tamper detection works
 
1. The block is created and its hash is saved.
2. The `--tamper` option changes the first amount from 60 to 999.
3. The `validate` function calculates the hash again.
4. The new hash does not match the saved hash.
5. Result: `False, block 1 content changed`.
This shows that blockchain history cannot be changed quietly. Any change is detected.
 
---
 
## 10. Required extension
 
The first transfer was changed from 25 to 60.
 
| | Original (25) | Extension (60) |
|---|---|---|
| Alice sends to Bob | 25 | 60 |
| Bob's balance before Tx 2 | 35 | 70 |
| Bob wants to send | 50 | 50 |
| Tx 2 result | Rejected (35 is less than 50) | Accepted (70 is enough) |
 
With 60, both transactions are accepted. The code checks this with an `assert`: two accepted transactions and final balances Alice = 90 and Bob = 20.
 
---
 
## 11. Viva questions and answers
 
**Q1. What is the difference between submitted and confirmed?**
A submitted transaction is only a request. It is confirmed when it passes the rules and is added to an accepted block.
 
**Q2. Why do we keep `previous_hash`?**
It links each block to the one before it. Without it, a broken link between blocks cannot be detected.
 
**Q3. Does hashing prove that the sender approved the transfer?**
No. A hash only shows that data was not changed. Digital signatures are needed to prove who approved a transfer.
 
---
 
## 12. Important notes
 
- A syntax check (`py_compile`) only checks grammar. It does not prove the code is secure or correct.
- Integrity (data was not changed) is different from authorization (the sender approved the transfer).
- The `nonce` in this example is only data. The code does not enforce nonce order.
- This lab is educational and simulated. Real blockchains also use signatures, consensus, fees, and finality.
 
