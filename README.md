# 🔐 Password Strength Checker

> A CLI tool that analyzes password strength based on length, character variety, and common password detection.  
> Built from scratch as a Python learning project — standard library only, no external dependencies.

---

## 📸 Demo

```
$ python main.py

Enter password: sgwsdG_23!_H?@

Password length is 17, adding 3 points!
Password has 4 different character types, adding 3 points!
The password is strong! Score: 6 / 7
```

---

## 🧠 What I Learned Building This

- Python string methods and the `string` module (`ascii_uppercase`, `digits`, `punctuation`)
- List comprehensions and how `any()` works with iterables
- How `True`/`False` behave as `1`/`0` in arithmetic — used for scoring
- File I/O with `open()` and `.splitlines()` for reading a wordlist
- Scoring logic with stacking conditionals
- How to exit early with `exit()` on a failed check

---

## ⚙️ How It Works

### Scoring System (0 – 7)

| Criteria | Points |
|---|---|
| Length > 8 | +1 |
| Length > 12 | +1 |
| Length > 17 | +1 |
| Length > 20 | +1 |
| 2+ character types | +1 |
| 3+ character types | +1 |
| All 4 character types | +1 |

### Character Types Checked
- Uppercase letters (`A-Z`)
- Lowercase letters (`a-z`)
- Digits (`0-9`)
- Special characters (`!@#$%` etc.)

### Common Password Detection
If the password is found in `pass.txt`, the score is immediately set to **0** and the program exits early.

---

## 🚀 Getting Started

**Requirements:** Python 3.x — no external libraries needed.

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/password-strength-checker.git
cd password-strength-checker

# Run it
python main.py
```

Make sure `pass.txt` is in the same directory. You can use any common passwords wordlist — the [SecLists top 1000](https://github.com/danielmiessler/SecLists) works well.

---

## 📁 Project Structure

```
password-strength-checker/
├── main.py       # core logic
├── pass.txt      # common passwords wordlist
└── README.md
```

---




