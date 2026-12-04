<h1>Secure password manager, HEimdall</h1>
<p>A hybrid architecture with AES and HE.</p>

### Introduction
HEimdall is a desktop software project for securely storing credentials such as email addresses, IDs, and passwords.

The project explores the selective use of symmetric-key encryption and homomorphic encryption, considering data processing efficiency and the minimization of plaintext exposure in memory.

Future goals include implementing credential search and duplicate password detection on encrypted data using Microsoft SEAL, and comparing security and computational efficiency with AES encryption.

### References

1. [Proton Pass](https://proton.me/pass) - Proton AG.
2. [1Password](https://1password.com/) - AgileBits Inc.


### Current Functionality

Once a master password is set, passwords are encrypted and stored in the Windows Registry.

The master password must be entered when launching the application, saving a new password, or setting or changing the master password itself.

The master password and the encryption and decryption keys generated from it(the master password) are not stored in the Registry. Instead, only the public parameters needed to generate the keys are stored. These parameters allow the same keys to be generated again whenever the user enters the master password.


