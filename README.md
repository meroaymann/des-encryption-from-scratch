
# DES Encryption from Scratch

## Overview

This project implements the Data Encryption Standard (DES)
algorithm entirely from scratch using Python.

The implementation performs all 16 rounds of DES encryption,
including initial permutation, expansion, key mixing,
S-Box substitution, P-Box permutation, and final permutation.

The project explores the internal workings of symmetric
block ciphers and demonstrates fundamental cryptographic
concepts through bit-level operations.

## Project Objectives

- Implement the DES encryption algorithm from scratch.
- Perform all 16 encryption rounds.
- Understand symmetric-key cryptography.
- Apply binary and bitwise operations.
- Explore substitution and permutation techniques.
- Understand confusion and diffusion in block cipher design.
- Validate encryption results using standard DES test vectors.

## Encryption Workflow

### Step 1: Initial Permutation (IP)

Applies the DES initial permutation table to the 64-bit
plaintext block.

The resulting block is divided into two 32-bit halves:

- Left half (L)
- Right half (R)

### Step 2: DES Encryption Rounds

The algorithm performs 16 encryption rounds.

Each round includes the following operations:

#### E-Bit Expansion

Expands the 32-bit right half into a 48-bit block using
the DES expansion table.

#### Key Mixing

Performs an XOR operation between the expanded right half
and the corresponding 48-bit round key.

#### S-Box Substitution

Applies substitution boxes to transform the 48-bit result
into a 32-bit block, introducing non-linearity into the
encryption process.

#### P-Box Permutation

Rearranges the resulting 32 bits using the DES
permutation table.

#### Feistel Round

Combines the processed right half with the left half
using XOR and updates both halves for the next round.

### Step 3: Final Swap

After completing all 16 encryption rounds, the left
and right halves are swapped.

### Step 4: Final Permutation

Applies the inverse initial permutation table to
produce the final 64-bit ciphertext.

## Key Features

- DES encryption implemented from scratch
- 64-bit plaintext block processing
- 16-round Feistel network
- Initial and final permutations
- E-bit expansion
- XOR-based key mixing
- S-Box substitution
- P-Box permutation
- Binary data manipulation
- Standard test vector validation

## Testing and Results

The implementation was tested using standard DES test
vectors to verify encryption correctness.

Expected ciphertext (binary):

1000010111101000000100110101010000001111000010101011010000000101

The implementation successfully generated the expected
ciphertext during project testing.

## Technologies Used

- Python
- Binary Operations
- Bitwise Operations
- Cryptographic Algorithms

## Key Concepts Applied

- Symmetric-Key Cryptography
- Data Encryption Standard (DES)
- Block Ciphers
- Feistel Networks
- Substitution Boxes (S-Boxes)
- Permutation Boxes (P-Boxes)
- XOR Operations
- Confusion and Diffusion
- Binary Data Processing
- Cryptographic Algorithm Validation

## Skills Developed

- Python Programming
- Cryptography
- Information Security
- Algorithm Implementation
- Binary and Bitwise Operations
- Logical Thinking
- Problem Solving

## Project Information

- University: German International University (GIU)
- Duration: April 2024
- Project Type: Academic Project
- Programming Language: Python

## Security Disclaimer

This project was developed for academic and educational
purposes.

DES is considered obsolete for modern cryptographic
applications due to its limited effective key length
of 56 bits.

This implementation is intended for learning and
demonstrating cryptographic principles, not for
protecting sensitive information in production systems.

## References

- NIST FIPS 46-3: Data Encryption Standard (DES)
- https://csrc.nist.gov/pubs/fips/46-3/final
