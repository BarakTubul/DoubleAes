# 🔐 ROTES-AES: Double Encryption with AES S-Box

This project implements a custom **block cipher** called **ROTES** (Rotate–Substitute–Encrypt–Shift), built on transformations inspired by AES.  
It supports **double encryption/decryption** with two 128-bit keys, using the AES S-Box and Inverse S-Box.

---

## ✨ Features
- ✅ **Double encryption** using two independent 128-bit keys (`k1`, `k2`)  
- ✅ **AES S-Box & Inverse S-Box** for substitution  
- ✅ **Matrix transformations**: SubBytes, ShiftRows, Rotate, AddRoundKey  
- ✅ **Symmetric encryption/decryption**  
- ✅ **Key file management** (256-bit file split into two 128-bit keys)  

---

## 🔑 Key File Format
The key file must be **32 bytes (256 bits)**:
- First 16 bytes → Key 1 (`k1`)  
- Last 16 bytes → Key 2 (`k2`)  

Example in Python to generate a random key file:
```python
import os
with open("keys.txt", "wb") as f:
    f.write(os.urandom(32))  # 32 random bytes
```

---

## 🚀 Usage
```bash
python rotes_aes.py -e <input file> <key file> <output file>   # Encrypt
python rotes_aes.py -d <input file> <key file> <output file>   # Decrypt
```

### Arguments
- `-e` → Encrypt  
- `-d` → Decrypt  
- `<input file>` → Path to input data (must be multiple of 16 bytes)  
- `<key file>` → 32-byte key file  
- `<output file>` → Path for encrypted/decrypted result  

---

## ⚠️ Notes
- Input size **must be divisible by 16 bytes** (no padding included).  
- The algorithm is **for educational purposes only** — not suitable for production cryptography.  

---

## 🧑‍💻 Example
```bash
# Encrypt file
python rotes_aes.py -e plaintext.txt keys.txt ciphertext.txt

# Decrypt back
python rotes_aes.py -d ciphertext.txt keys.txt recovered.txt
```

---

## 📖 How It Works
1. **Block Processing**  
   Data is split into 16-byte blocks.  

2. **ROTES Transformations**  
   - `SubBytes` (AES S-Box substitution)  
   - `ShiftRows` (row shifting)  
   - `Rotate` (matrix rotation)  
   - `AddRoundKey` (XOR with key)  

3. **Double Encryption**  
   - First encrypt with `k1`  
   - Then encrypt again with `k2`  

4. **Decryption** reverses the steps with Inverse S-Box and reverse transforms.  

---

📌 *This project is a cryptography learning exercise and demonstrates how substitution, permutation, and key mixing can be combined to build a block cipher.*  
