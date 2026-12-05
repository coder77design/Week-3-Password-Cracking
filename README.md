# Week-3-Password-Cracking
# 🔐 NETWORKWALKS CYBERSECURITY INTERNSHIP
## WEEK 03 – PASSWORD SECURITY & PASSWORD CRACKING

**W3-PM1: John the Ripper (JTR)**

**W3-PM2: NetworkWalks Password Cracking Tools**

---

## 1. Internship Information

| Field | Details |
|---|---|
| Name | Urooj Fatima |
| Organization | NetworkWalks |
| Program/Batch | B084– NetworkWalks |
| Week | 03 |
| Date | 05/12/2026 |
| Module 1 | W3-PM1 – Password Cracking with JTR |
| Module 2 | W3-PM2 – Password Cracking with NetworkWalks Tools |
| Operating System | Kali Linux / Windows |
| Project Type | Authorized Educational Lab |

---

## 2. Introduction

This repository documents my Week 03 practical activities as part of the NetworkWalks Cybersecurity and Ethical Hacking Internship.

The main objective of this week's activities was to understand password security, PDF hash extraction and password recovery using different cybersecurity tools.

The practical work was divided into two modules:

- **W3-PM1:** Password cracking using John the Ripper (JTR).
- **W3-PM2:** Password cracking using NetworkWalks security tools.

These activities helped me understand how password-protected PDF files can be analyzed and how dictionary-based password testing works in an authorized laboratory environment.

---

## 3. Learning Objectives

The main objectives of Week 03 were:

1. Understand password-protected PDF files.
2. Learn about password hashes.
3. Understand PDF hash extraction.
4. Install and configure John the Ripper.
5. Learn how to use JTR for password security testing.
6. Understand dictionary-based password recovery.
7. Explore NetworkWalks Hash Calculator.
8. Explore NetworkWalks Password Cracker.
9. Verify recovered passwords using provided practice files.
10. Understand the importance of strong and unique passwords.

---

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Password security testing environment |
| John the Ripper | Password hash auditing and recovery |
| Johnny GUI | Graphical interface for John the Ripper |
| PDF Hash Extractor | Extract password hashes from protected PDFs |
| NetworkWalks Hash Calculator | PDF hash processing |
| NetworkWalks Password Cracker | Dictionary-based password testing |
| PDF Reader | Verify recovered passwords |

---

## 5. W3-PM1 – John the Ripper (JTR)

### 5.1 Introduction

John the Ripper is a password security auditing tool used to test password strength and recover passwords from supported hash formats.

It supports dictionary-based password testing and can be used to assess password-protected PDF files in an authorized laboratory.

### 5.2 Objective

The objective of this module was to understand how John the Ripper processes PDF password hashes and performs password recovery.

### 5.3 Methodology

The following workflow was used:

1. Set up the password testing environment.
2. Prepare the provided password-protected PDF files.
3. Extract the PDF password hashes.
4. Save the extracted hashes in text files.
5. Process the hashes using John the Ripper.
6. Analyze the results.
7. Verify the results using the original practice PDFs.

### 5.4 John the Ripper Commands

Check whether John the Ripper is installed:

```bash
john --version
```

Display supported formats:

```bash
john --list=formats
```

Process an extracted PDF hash:

```bash
john --format=PDF hash.txt
```

Display recovered results:

```bash
john --show --format=PDF hash.txt
```

**Note:** The commands above are examples. The actual hash filename and format must match the extracted practice-file hash and installed JTR version.
---

## 6. W3-PM2 – NetworkWalks Password Cracking Tools

### 6.1 Introduction

The second module focused on using NetworkWalks-provided tools for PDF hash extraction and dictionary-based password testing.

The practical introduced two main tools:

- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker

### 6.2 Objective

The objective was to understand how password-protected PDF files can be processed into hash representations and tested using password candidates.

### 6.3 NetworkWalks Hash Calculator

**Purpose:**

To process the provided password-protected PDF and obtain its password hash representation.

**Methodology:**

1. Open the authorized NetworkWalks Hash Calculator.
2. Select the provided practice PDF.
3. Process the file.
4. Review the generated hash.
5. Save the result for the next activity.


### 6.4 NetworkWalks Password Cracker

**Purpose:**

To understand dictionary-based password testing using the extracted PDF hash.

**Methodology:**

1. Open the NetworkWalks Password Cracker.
2. Provide the extracted hash.
3. Select the appropriate available password-testing options.
4. Start the authorized testing process.
5. Observe the output.
6. Verify any recovered password using the provided practice PDF.

---

## 7. Password Security Analysis

The practical activities demonstrated several important password security concepts.

### 7.1 Password Strength

Weak and predictable passwords are more vulnerable to dictionary-based password testing.

### 7.2 Password Reuse

Using the same password for multiple files can increase security risks.

### 7.3 Hash Security

Password hashes should be protected because they can be targeted by offline password recovery techniques.

### 7.4 Dictionary-Based Testing

Dictionary-based testing checks password candidates against a given hash until a match is found or the available candidates are exhausted.

### 7.5 Strong Password Practices

Strong passwords should be:

- Long and difficult to predict.
- Unique for each account or protected file.
- Avoidant of common dictionary words.
- Stored securely using a password manager where appropriate.

---

## 8. Risk Analysis

| No. | Security Risk | Potential Impact | Risk Level |
|---|---|---|---|
| 1 | Weak passwords | Unauthorized access to protected files | High |
| 2 | Password reuse | Multiple files may be affected if one password is recovered | High |
| 3 | Exposed password hashes | Hashes may be targeted by offline attacks | Medium |
| 4 | Common dictionary passwords | Easier password recovery | High |
| 5 | Poor password management | Increased risk of credential exposure | Medium |

These are potential risks identified through the educational exercises, not confirmed vulnerabilities in any external system.

---

## 9. Security Recommendations

1. Use strong and unique passwords.
2. Avoid common words and predictable password patterns.
3. Never reuse passwords across sensitive files.
4. Protect password hashes and sensitive authentication information.
5. Use appropriate encryption for confidential documents.
6. Use password managers to manage unique passwords.
7. Perform password security testing only with authorization.
8. Regularly review password policies and security practices.

---

## 10. Conclusion

During Week 03 of my NetworkWalks Cybersecurity Internship, I explored password security and password recovery techniques.

In W3-PM1, I learned about John the Ripper and its role in password hash auditing and dictionary-based password testing.

In W3-PM2, I explored the NetworkWalks Hash Calculator and Password Cracker to understand PDF hash processing and password testing.

These practical activities improved my understanding of password hashes, password strength, dictionary-based testing and secure password management.

Overall, Week 03 provided valuable hands-on exposure to password security tools and demonstrated why strong and unique passwords are important for protecting sensitive information.



## Ethical Disclaimer

All activities documented in this repository are intended for educational purposes and authorized laboratory testing only.

Password recovery and security testing must only be performed on files and systems owned by you or for which explicit permission has been granted.

Never use these techniques to access someone else's protected files without authorization.

---

**NetworkWalks Cybersecurity Internship | Week 03 | B084**
