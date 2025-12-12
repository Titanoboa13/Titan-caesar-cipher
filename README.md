# Caesar Cipher Project

This project implements a classic Caesar cipher in Python.  
It supports both encryption and decryption, input validation, uppercase handling, 
and a simple API through separate `encrypt()` and `decrypt()` functions.

## Features
- Shift-based encryption using the Caesar cipher method  
- Decryption support using negative shift logic  
- Input validation (integer shift, allowed range 1–25)  
- Preserves both lowercase and uppercase characters  
- Clean, modular code with separate functions  

## How to Use
```python
from caesar import encrypt, decrypt
