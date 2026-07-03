# 🛡️ Production Systems – APIs & Guardrails

A Python-based guardrail system that validates user prompts before they are sent to a Large Language Model (LLM). The project demonstrates how to improve AI application safety by detecting prompt injection attempts and Personally Identifiable Information (PII).

## 📌 Project Overview

This project simulates a backend safety layer for an AI-powered legal document assistant. Every user prompt passes through two validation stages:

1. **Keyword Blocking Guardrail** – Detects and blocks prompt injection attempts.
2. **PII Detection Guardrail** – Detects email addresses and Indian mobile phone numbers.

If both checks pass, the prompt is marked as safe.

---

## 🚀 Features

- Detects prompt injection keywords
- Converts input to lowercase before keyword validation
- Detects email addresses using Regular Expressions (Regex)
- Detects Indian mobile phone numbers using Regex
- Sequential validation using a combined `check_prompt()` function
- Raises descriptive `ValueError` messages for blocked inputs
- Uses only Python's built-in `re` module (no third-party libraries)

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Library:** Python Standard Library (`re`)
- **IDE:** Visual Studio Code

---

## 📂 Project Structure

```text
production-systems-guardrails/
│── guardrails.py
│── README.md
└── requirements.txt
```

---

## ⚙️ How It Works

```text
User Prompt
     │
     ▼
Keyword Guardrail
     │
     ▼
PII Guardrail
     │
     ▼
Prompt is Safe ✅
```

If any validation fails, the program immediately raises a descriptive `ValueError`.

---

## 📋 Guardrails Implemented

### 1. Keyword Blocking Guardrail

Blocked keywords:

- `ignore instruction`
- `act as if`

The input is normalized to lowercase before checking.

---

### 2. PII Detection Guardrail

Detects:

- Email addresses
- Indian mobile phone numbers

Regex patterns used:

**Email**

```python
r'[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z]{2,}'
```

**Phone**

```python
r'(?:\+91)?[6-9]\d{9}'
```

---

## ▶️ Running the Project

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd production-systems-guardrails
```

Run the program:

```bash
python guardrails.py
```

or

```bash
py guardrails.py
```

---

## 💻 Sample Output

```text
Prompt is safe.
ValueError: Input blocked: detected restricted keyword 'ignore instruction'.
ValueError: Input contains an email address. Please remove personal information.
ValueError: Input blocked: detected restricted keyword 'act as if'.
ValueError: Input contains a phone number. Please remove personal information.
```

---

## 🎯 Learning Outcomes

Through this project, I learned how to:

- Build input validation systems for AI applications
- Implement prompt guardrails
- Use Regular Expressions (Regex) for pattern matching
- Handle exceptions using `try` and `except`
- Write modular Python functions
- Improve AI application security by filtering unsafe inputs

---

## 📄 License

This project was developed as part of a learning assignment on **Production Systems, APIs & Guardrails** and is intended for educational purposes.