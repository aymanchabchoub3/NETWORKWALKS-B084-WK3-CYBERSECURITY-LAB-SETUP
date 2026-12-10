# Password Cracking with JTR & Networkwalks Tools

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Program](https://img.shields.io/badge/Networkwalks-Cybersecurity%20Internship-red)
![Week](https://img.shields.io/badge/Week-3-blue)

**Networkwalks Cybersecurity Internship — Batch B084**

| | |
|---|---|
| **Intern** | Ayman Chabchoub |
| **Track** | Cybersecurity & Ethical Hacking |
| **Module** | Week 3 — Project Modules 1 & 2 |
| **Topic** | Password / hash cracking of a protected PDF |

---

## Overview

This repository documents the two required Week 3 labs, both built around the
same scenario — recovering the password of a protected PDF file
(`My Locked PDF1.pdf`) — but solved with two different tool chains:

| Module | Tool chain | Cracked password |
|---|---|---|
| **PM1** | John the Ripper (`john` + `johnny` GUI), local Windows tool | `good-luck` |
| **PM2** | Networkwalks Hash Calculator + Password Cracker (browser-based) | `password1` |

The goal of both labs is the same: understand how a password hash is
extracted from a locked file and how a dictionary attack recovers the
original password, and see first-hand why short, common passwords fall
quickly to free, publicly available tools.

> ⚠️ **Scope & ethics:** All files used here were provided by Networkwalks
> Academy specifically for this training exercise. The techniques shown
> (hash extraction, dictionary attacks) should only ever be used against
> systems and files you own or are explicitly authorized to test.

---

## Repository structure

```
.
├── README.md
├── screenshots/
│   ├── PM1/
│   │   ├── Hash-Extract.png
│   │   ├── JTR-PM1-Setup.png
│   │   ├── JTR-PM1.png
│   │   └── W3-PM1-file-unlocked.png
│   └── PM2/
│       ├── Hash-Calculator.png
│       ├── Cracked.png
│       └── W3-PM2-File-Unlocked.png
```

---

## WK3-PM1 — Password Cracking with John the Ripper

**Task:** Crack the password of `My Locked PDF1.pdf` using JTR (`john`) and
its GUI front end, Johnny, on Windows.

### Steps performed

1. **Extracted the PDF's password hash** using the Online HashCrack PDF hash
   extractor (same `$pdf$...` format produced by `pdf2john` / `pdf2hashcat`),
   and saved it to `hash1.txt`.

   ![Hash extracted from the locked PDF](screenshots/PM1/Hash-Extract.png)

2. **Configured Johnny** with the path to `john.exe` under *Settings*.

   ![Johnny GUI with John's path configured](screenshots/PM1/JTR-PM1-Setup.png)

3. **Loaded `hash1.txt`** via *Open password file* and ran *Start new attack*.
   Johnny recovered the password: **`good-luck`**

   ![Johnny showing the cracked password — good-luck, 100% / 1 cracked](screenshots/PM1/JTR-PM1.png)

4. **Verified the result** by opening the PDF with the recovered password.

   ![PDF opened using the cracked password](screenshots/PM1/W3-PM1-file-unlocked.png)

---

## WK3-PM2 — Password Cracking with Networkwalks Tools

**Task:** Crack the password of the same PDF using two free, browser-based
Networkwalks tools — no installation required.

### Steps performed

1. **Uploaded the locked PDF to the Networkwalks Hash Calculator**
   ([networkwalks.com/hash-calculator](https://networkwalks.com/hash-calculator/)),
   which extracted the `$pdf$...` hash directly in the browser.

   ![Hash extracted via the Networkwalks Hash Calculator](screenshots/PM2/Hash-Calculator.png)

2. **Pasted the hash into the Networkwalks Password Cracker**
   ([networkwalks.com/password-cracker](https://networkwalks.com/password-cracker/))
   and ran the built-in dictionary attack (100-word list). The tool
   recovered the password: **`password1`**

   ![Password Cracker result screen — password1](screenshots/PM2/Cracked.png)

3. **Verified the result** by opening the PDF with the recovered password.

   ![PDF opened using the cracked password](screenshots/PM2/W3-PM2-File-Unlocked.png)

---

## Key takeaway

Both labs target the same class of artifact — a PDF owner/user password
hash — but reach it through different tool chains: a local GUI cracker
(John the Ripper / Johnny) versus two purpose-built, zero-install online
tools. Both land on the answer quickly because the target passwords
(`good-luck`, `password1`) are short and dictionary-guessable — which is
the whole point of the exercise: **weak, predictable passwords fail fast
against free, widely available tools**, whether run locally or in a
browser.

### What this reinforces

- The difference between **encryption** (reversible, protects data) and
  **hashing** (one-way, used to verify a password without storing it).
- Why a **dictionary attack** succeeds quickly against common or
  short passwords but scales poorly against long, random ones.
- That password-cracking tools are freely available to anyone — which is
  exactly why strong, unique passwords (and where possible, passphrases or
  a password manager) matter.

---

## Tools used

- [John the Ripper](https://www.openwall.com/john/) & [Johnny GUI](https://openwall.info/wiki/john/johnny)
- [Online HashCrack — PDF Hash Extractor](https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php)
- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)

---

*Part of the Networkwalks Cybersecurity Internship — Batch B084.*
*Lab files and target PDFs provided by Networkwalks Academy for training purposes only.*