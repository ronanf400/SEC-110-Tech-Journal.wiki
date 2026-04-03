# Cryptology Terms:

* Cryptography: The art of writing and solving codes
* Cryptology: The study of cryptography
* Cipher: Method/code used to disguise text
* Plaintext: the original text 
* Encrypt/Encode: the process of disguising
* Ciphertext: the disguised text
* Decrypt/Decode: Remove disguise
<img width="660" height="325" alt="image" src="https://github.com/user-attachments/assets/959c480e-0be4-4cdf-a29b-b0d49daf8801" />

# New CIA Terms:

* Authentication: Verifying that user is who they claim
* Non-repudiation: Ensure that user performed activity by proof that they cannot deny

<img width="512" height="546" alt="image" src="https://github.com/user-attachments/assets/d4483be3-3276-4f23-ab74-890951ee02d6" />

# Cryptography Methods Overview:
* Symmetric Encryption: One secret key. Applied to a message to change the content in a particular way. If sender and recipient know the secret key, they can encrypt and decrypt messages. Fast, efficient, simple, effective but secure key transmission difficulty, same key cannot be used with multiple parties
<img width="687" height="437" alt="image" src="https://github.com/user-attachments/assets/24c3541b-95a2-4b9d-bcfb-c9f685247dd8" />

* Asymmetric Encryption: Uses key pairs, Public key – A key made available to anyone, Private key – Only the key owner knows. Any message encrypted using the public key can only be decrypted by the matching private key. Any message encrypted using the private key can only be decrypted by the matching public key. No need to exchange keys, slow, requires more processing.
<img width="601" height="338" alt="image" src="https://github.com/user-attachments/assets/b2b59cd6-7f01-456e-9e57-b6c32d097493" />

# Data in Transit/At Rest:
* Data in Transit: Modern techniques use asymmetric encryption to start a communication and share a symmetric key going forward. 
* Data at Rest: Can apply to whole disk, volume, or file encryption, usually using symmetric encryption.

# Digital Certificates/Signatures:
* Digital Certificate: an electronic file that verifies the identity of of a user, device, or website. Contains the public key for the connection, Signed by a certificate authority (a trusted source for creating and issuing certificates), Systems exchange certificates or public keys using SSL/TLS to establish an encrypted connection.
* Digital Signature: Ensure that a party cannot deny the sending of a message that they originated. A “virtual fingerprint” unique to a person or entity. Uses both Digital Certificates and Hashes.
<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/e960e5f4-a937-49d3-b95b-6371ac309785" />

# How to encrypt/decrypt with GPG:
1. `gpg --full-generate-key`
* Choose 1 (RSA and RSA)  -> Press Enter
* Key Size: 2049 -> Press Enter
* Expiration: 0 (never expires) -> Press Enter
* Confirm these configurations with y
* Enter any name above 5 characters (Remember it!) -> Press Enter
* Any email valid or invalid (e.g., [spongebob@gmail.com](mailto:spongebob@gmail.com)) -> Press Enter
* Leave the comment blank  -> Press Enter
* Confirm this info by entering O for Okay
* A password prompt should appear. Choose a passphrase and remember it!
2. `gpg --encrypt --recipient "NAME USED IN KEY GENERATION" file.txt`
3. `gpg --output decrypted.txt --decrypt file.txt.gpg`

# How to encrypt/decrypt with Mcyrpt:
1. `sudo apt install mcrypt`
2. `mcrypt --help` to verify installation
3. `mcrypt file.txt`
4. `sudo rm file.txt`
5. `mcrypt -d file.txt.nc`