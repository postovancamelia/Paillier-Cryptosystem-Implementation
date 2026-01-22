# Paillier Cryptosystem – Python Implementation

This repository contains a **from-scratch Python implementation of the Paillier public-key cryptosystem**, focusing on clarity and educational value. The project demonstrates key generation, encryption, decryption, and the homomorphic properties that make Paillier encryption especially useful in secure and privacy-preserving computations.

---

## 📖 Overview

The **Paillier cryptosystem** is a probabilistic asymmetric encryption scheme with **additive homomorphic properties**. This means that certain mathematical operations performed on ciphertexts correspond to meaningful operations on the plaintexts after decryption.

This implementation is designed to help understand:
- How Paillier keys are generated
- How encryption and decryption work internally
- How homomorphic addition and scalar multiplication are achieved

---

## ✨ Features

- 🔑 Public and private key generation  
- 🔒 Encryption of integer values  
- 🔓 Decryption of encrypted values  
- ➕ Homomorphic addition of encrypted numbers  
- ✖️ Homomorphic multiplication by a scalar  
- 📓 Implemented in a Jupyter Notebook for step-by-step exploration  

---

## 🔐 Homomorphic Properties

The Paillier cryptosystem supports:

- **Homomorphic Addition**  
  Encrypt(m₁) × Encrypt(m₂) → Encrypt(m₁ + m₂)

- **Homomorphic Scalar Multiplication**  
  Encrypt(m)ᵏ → Encrypt(k × m)

These properties allow computations to be performed **directly on encrypted data**, without revealing the original values.

---

## 🧪 Usage

1. Open the Jupyter Notebook in this repository.
2. Run the cells sequentially to:
   - Generate a Paillier key pair
   - Encrypt sample plaintext values
   - Perform homomorphic operations on ciphertexts
   - Decrypt results to verify correctness

---

## 🎯 Purpose

This project is intended for:
- Cryptography and security students  
- Academic coursework or lab assignments  
- Learning homomorphic encryption concepts  
- Experimentation and self-study  

The focus is on **readability and correctness**, not performance or real-world deployment.

---

## ⚠️ Disclaimer

**This implementation is for educational purposes only.**  
It is not optimized, audited, or hardened for production or real-world security use.

---

## 🛠️ Requirements

- Python 3.x
- Jupyter Notebook

No external cryptography libraries are used—everything is implemented manually to aid understanding.

---

## 📄 License

This project is provided for educational use.  
You may use, modify, and share it freely, with appropriate attribution.
