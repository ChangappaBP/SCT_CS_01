SCT_CS_01:

GitHub Description
A simple Python implementation of the Caesar Cipher encryption algorithm. Shift characters in plaintext to encode/decode messages. Perfect for learning cryptography basics!

README.md
Caesar Cipher in Python
A basic Caesar Cipher tool to encrypt/decrypt text by shifting letters. Built in Python for educational purposes.

Features
- Encrypt & Decrypt: Shift text by a custom key.
- CLI: Easy command-line interface.
- Lightweight: No external dependencies.

Usage
python caesar.py --mode encrypt --text "HELLO" --shift 3
Output: KHOOR

How it works
- Shifts letters in the alphabet by a fixed number (key).
- Wraps around for `Z -> A`.
