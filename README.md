# 🔐 Password Strength Analyzer

A Python-based Password Strength Analyzer that evaluates password security using multiple validation rules and provides recommendations for creating stronger passwords.

---

## 📌 Project Overview

Passwords are the first line of defense against unauthorized access. This project analyzes the strength of a user-entered password by checking whether it follows common cybersecurity best practices.

The application evaluates the password based on:

- Minimum password length
- Uppercase letters
- Lowercase letters
- Numeric digits
- Special characters

It then classifies the password as **Weak**, **Medium**, or **Strong** and provides suggestions for improvement.

---

## 🚀 Features

- Analyze password strength
- Detect uppercase letters
- Detect lowercase letters
- Detect numeric digits
- Detect special characters
- Classify passwords as Weak, Medium, or Strong
- Display security recommendations
- Simple command-line interface

---

## 🛠 Technologies Used

- Python 3
- Regular Expressions (re Module)
- String Processing

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/devarshi1202/Password-Strength-Analyzer.git
```

Move to the project directory

```bash
cd Password-Strength-Analyzer
```

Run the program

```bash
python password_strength.py
```

---

## 💻 Example Output

```
==================================================
PASSWORD STRENGTH ANALYZER
==================================================

Enter your password:

Password123@

Password Analysis

Strength : STRONG

Analysis Completed
```

---

## 🔍 How It Works

1. User enters a password.
2. The program checks:
   - Password length
   - Uppercase letters
   - Lowercase letters
   - Numbers
   - Special characters
3. A score is calculated.
4. The password is classified as:
   - Weak
   - Medium
   - Strong
5. Suggestions are displayed to improve password security.

---

## 🏗 Project Workflow

```
Start
   │
   ▼
User Enters Password
   │
   ▼
Check Password Length
   │
   ▼
Check Uppercase Letter
   │
   ▼
Check Lowercase Letter
   │
   ▼
Check Numbers
   │
   ▼
Check Special Characters
   │
   ▼
Calculate Score
   │
   ▼
Display Password Strength
   │
   ▼
Show Security Suggestions
   │
   ▼
End
```

---

## 📚 Learning Outcomes

This project helped in understanding:

- Password Security
- Authentication Basics
- Regular Expressions (Regex)
- Python String Processing
- Cybersecurity Best Practices
- Secure Password Policies

---

## 🔮 Future Enhancements

- Password entropy calculation
- Password breach detection using public APIs
- GUI using Tkinter
- Password generator
- Password history checker
- Export analysis report to PDF

---

## 👨‍💻 Author

**Devarshi Atodariya**

Bachelor of Engineering (Computer Engineering)

UPL University

GitHub: https://github.com/devarshi1202

---

## 📜 License

This project is licensed under the MIT License.