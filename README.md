<h1 align="center">Privacy-preserving password manager, HEimdall</h1>
<p align="center">A hybrid architecture with AES and HE.</p>

### Introduction
HEimdall is a desktop software project for securely storing credentials such as email addresses, IDs, and passwords.

The project explores the selective use of symmetric-key encryption and homomorphic encryption, considering data processing efficiency and the minimization of plaintext exposure in memory.

Future goals include implementing credential search and duplicate password detection on encrypted data using Microsoft SEAL, and comparing security and computational efficiency with AES encryption.

### References

1. [Proton Pass](https://proton.me/pass) - Proton AG.
2. [1Password](https://1password.com/) - AgileBits Inc.


### 현재 기능 간단 설명

마스터 암호를 설정하면, 비밀번호들을 암호화하여 Windows 레지스트리에 저장합니다. 

마스터 암호는 암호관리자를 실행할 때, 새로운 비밀번호를 저장할 때, 마스터 암호를 설정할 때, 마스터 암호를 변경할 때 입력해야 합니다. 

마스터 암호와 이를 통해 생성된 암호화·복호화 키는 레지스트리에 저장하지 않습니다. 대신 키 생성에 필요한 일부 설정값(공개해도 되는 값)을 저장하여, 사용자가 마스터 암호를 입력했을 때 언제든 동일한 키를 다시 생성할 수 있도록 합니다.
