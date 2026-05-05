# The Khazad Algorithm: Technical Analysis & Cryptographic Research

**Author:** Ioannis Sarris (Student ID: 325018)  
**Academic Year:** 2025-26  
**Course:** Information and Communication Systems Security / Cryptography  

## 📌 Overview
This repository contains a comprehensive bibliographic research paper and technical analysis of the **Khazad algorithm**, a legacy-free symmetric block cipher proposed during the NESSIE project era (2000). Designed by Paulo S. L. M. Barreto and Vincent Rijmen (co-creator of AES), Khazad is celebrated for its highly elegant mathematical symmetry and robust security design.

This analysis explores the algorithm's internal mechanics, comparing its structural paradigms against legacy systems like DES and contemporary standards like AES.

## ⚙️ Key Technical Characteristics
* **Block Size:** 64-bit 
* **Key Size:** 128-bit
* **Architecture:** Substitution-Permutation Network (SPN)
* **Rounds:** 8 identical iterative rounds
* **Design Philosophy:** "Legacy-Free" and highly optimized for 64-bit architectures.

## 🔬 Core Concepts Explored
1. **SPN vs. Feistel Networks:** Unlike legacy Feistel structures that process half-blocks, Khazad's SPN applies transformations to the entire 64-bit block simultaneously, ensuring rapid diffusion.
2. **The Involution Property:** Khazad is entirely symmetric. The encryption and decryption processes use the exact same hardware circuit, achieved via its mini-Feistel S-Box design and Cauchy-type MDS matrix.
3. **Avalanche Effect:** A demonstration of how a single-bit flip in the input plaintext propagates to affect the entire cipher block within just a few rounds.

### Mathematical Foundations
Khazad operates over the Galois Field $GF(2^8)$. Multiplication within the algorithm's diffusion layer utilizes the strictly chosen irreducible polynomial:
$$m(x) = x^8 + x^4 + x^3 + x + 1$$

The complete transformation of each round is defined elegantly by the state equation:
$$\text{State} = \theta(\gamma(\text{State} \oplus \text{RoundKey}))$$

## 📂 Repository Contents
* `Khazad_Algorithm_Research.pdf` - The complete research paper including functional analysis, key schedule mechanisms, and security/efficiency evaluations.

## 📝 Conclusion
While AES became the global standard primarily due to its 128-bit block size flexibility, Khazad remains a masterclass in cryptographic design. Its strict mathematical elegance, reliance on involution, and "Wide Trail Strategy" provide invaluable pedagogical insights into achieving maximum security and hardware efficiency through simplicity.