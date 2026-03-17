**Encrypted Chat (Python)**
This project implements a simple text-based encryption and decryption system using Python. It uses a randomized substitution cipher to convert readable messages into encoded text and back.

**🔧 How It Works**
1. The program creates a mapping between characters and a shuffled version of those characters:
2. A list called passcodes contains:
3. Alphabets (A–Z, a–z)
4. Digits (0–9)
5. Special characters (punctuation)
6. A copy of this list (key) is shuffled randomly using random.shuffle()
7. This shuffled list acts as the encryption key

**🔐 Encryption Process**
1. The user enters a message
2. Each character in the message is:
3. Found in the passcodes list
4. Replaced with the corresponding character from the shuffled key
5. The result is an encrypted message

**Example:**
1. Input: hello123
2. Output: x@9LpQ# (random each time due to shuffle)

**🔓 Decryption Process**
1. The user enters the encrypted message
2. Each character is:
3. Found in the shuffled key
4. Mapped back to the original character in passcodes
5. The original message is reconstructed

**Example:**
1. Input: x@9LpQ#
2. Output: hello123

**⚠️ Limitations**
1. The encryption key is not saved, so decryption only works within the same program run
2. If the program is restarted, the key changes and old messages cannot be decrypted
3. This is not secure for real-world use (basic substitution cipher)

**🧠 Concepts Used**
1. Lists and indexing
2. Randomization (random.shuffle)
3. String manipulation
