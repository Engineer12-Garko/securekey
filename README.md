# SecureKeyPro 🔐

**SecureKeyPro** is a professional-grade, offline password strength analyzer built with Python and Streamlit. It evaluates passwords based on entropy, pattern recognition, and common breach datasets without ever transmitting data over the internet.



## ✨ Features
- **Entropy Engine:** Calculates the mathematical complexity of your password.
- **Pattern Intelligence:** Detects keyboard sequences, repeated characters, and leet-speak.
- **Offline Breach Check:** Compares inputs against a local `common.txt` dataset.
- **Crack-Time Estimation:** Predicts resistance against basic and high-end GPU attacks.
- **Professional UI:** Dark-mode optimized interface with animated progress tracking.
- **CSV Reports:** Export your analysis results for security auditing.

## 🛠️ Project Structure

```text
.
├── app.py                # Main Streamlit application
├── common.txt            # Local database of common/breached passwords
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation