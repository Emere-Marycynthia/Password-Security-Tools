
# Password Security and Password-Cracking Tools

## Project Overview

This project documents practical cybersecurity exercises involving the investigation and use of password security and password-cracking tools in a controlled laboratory environment.

The exercises explore how password hashes can be examined and how different password recovery techniques operate.

## Tools Investigated

- **Hashcat:** Password recovery using dictionary-based attacks.
- **John the Ripper:** Password auditing and recovery.
- **RainbowCrack:** Rainbow table generation and lookup.
- **Ophcrack:** Graphical password-cracking tool investigated during the practical exercise.
- **Kali Linux:** Laboratory environment used to explore password security tools.

## Practical Activities

1. Investigating password attack tools available in Kali Linux.
2. Generating and examining sample MD5 hashes.
3. Exploring Hashcat options and dictionary-based attacks.
4. Examining password recovery with John the Ripper.
5. Generating and using rainbow tables with RainbowCrack.
6. Discussing password security risks and protective measures.

## Key Findings

- Dictionary attacks test password candidates against password hashes.
- Password recovery results depend on the available wordlist, hash format, and attack configuration.
- Rainbow tables cover only the candidate space for which they were generated.
- Weak and reused passwords increase security risks.
- MD5 is unsuitable for securely storing passwords.

## Security Recommendations

- Use strong, unique passwords.
- Use a password manager.
- Enable multi-factor authentication.
- Store passwords using modern salted password-hashing algorithms such as Argon2id.
- Avoid storing passwords using unsalted MD5 hashes.

## Project Documentation

The complete practical report is available below:

- [PDF Report](Password_Security_Tools_GitHub_Professional_ImagesOnly.pdf)
- [Editable Word Report](Password_Security_Tools_GitHub_Professional_ImagesOnly.docx)

## Ethical Considerations

All practical activities were conducted for educational purposes in a controlled laboratory environment. The exercises were intended to demonstrate password security concepts and the importance of protecting authentication credentials.

## Author

Emere Marycynthia Chioma

Cybersecurity Practical Project
