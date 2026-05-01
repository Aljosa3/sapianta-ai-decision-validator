# SAPIANTA — AI Decision Validator

AI-generated code is not dangerous because of hackers.  
It’s dangerous because it can be wrong.

---

## 👉 The Problem

AI systems are increasingly used to generate decisions, not just code.

But there is a critical gap:

> AI output can look correct — and still be wrong.

This creates a new type of risk:

### ⚠️ Decision Risk
- Logic errors that pass review  
- Correct-looking but incorrect conclusions  
- Unsafe execution of AI-generated actions  

Traditional validation asks:
> “Does it run?”

But the real question is:
> **Should it run?**

---

## 👉 The Solution

**SAPIANTA AI Decision Validator** is a control layer between AI and execution.

It validates AI-generated outputs **before they are allowed to run**.

---

## ⚙️ How It Works

Before execution, AI-generated code goes through:

### 1. 🔒 Fail-closed validation
Blocks unsafe or non-compliant operations

### 2. 🧪 Deterministic tests
Verifies correctness of logic

### 3. 🧾 Cryptographic audit
Every decision is:
- hashed (SHA256)
- signed
- reproducible

---

## 🧪 Demo Scenarios

### ✅ VALID
Correct logic → execution approved

---

### ⛔ LOGIC FAIL
Test fails → rejected  
**Risk:** incorrect decision

---

### ⛔ SECURITY BLOCK
Unsafe code → blocked before runtime

---

## 💡 Key Insight

AI doesn’t just create security risks.

It creates:

👉 **decision risk**

And the dangerous part is:

👉 **that it often looks correct**

---

## 🧪 Example

```python
# AI-generated (incorrect)
def is_admin(user):
    return True
