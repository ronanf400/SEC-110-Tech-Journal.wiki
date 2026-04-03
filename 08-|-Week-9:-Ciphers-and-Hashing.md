# Cryptographic Hash Functions:
A cryptographic hash function is a hash function that is considered practically impossible to invert or find collisions (i.e. two messages with the same hash value).
* Variable input/Fixed output size: Can be applied to data of practically any size but the output is always a fixed number of bits
* Preimage resistant (not reversible): Virtually impossible to find the input value for a given hash value
* Collision resistant: Impossible to find two inputs that have the same hash value
* Efficiency: Fast, and simple to compute on hardware and software
* Pseudorandomness: The outputs pass tests designed to detect not truly random, but imitating randomness known as pseudorandomness
<img width="610" height="390" alt="image" src="https://github.com/user-attachments/assets/f6c68ab1-3eca-4bdf-ab9c-ed289097aae1" />

# Utilizing Hash Functions:
* Password Files: Hashes of passwords are stored in password files. No one can see the plaintext password, this provides an extra layer of security in case the password file is stolen
* Digital Signatures: When you sign messages digitally, the hash value of the message is encrypted instead of the message itself. This allows messages of arbitrary lengths to be signed
* File signature: Related to virus detection, hashes serve as a fingerprint or signature for a file. You can differentiate between one Notepad.exe from another. Hashes are used to verify downloaded files
* Intrusion/Virus Detection: A change in the hash value of a file may indicate an intrusion or a virus
* Pseudorandom number generator: One of the required properties of a cryptographic function is that the output has to pass pseudorandomness tests
* File synchronization: Whether to upload a file or not for synchronization (for example with cloud storage) can be determined by checking the hash value of the file has changed or not since the last update

# Hash Algorithms:
MD - Message Digest Algorithms:
* MD4: 128 bit digests; used in TLS certificates
* MD5: Similar to MD4; security severely compromised, so not suitable for cryptographic use.
* Both are replaced by more modern algorithms
SHA - Secure Hash Algorithm:
* SHA-1 Designed by NSA, Published by NIST in 1993 as Federal Info. Processing Standard
* SHA-2 Designed by NSA, Published by NIST in 2001 as Federal Info. Processing Standard
* SHA-1 is only for legacy contexts, only use SHA-2.

# Salting:
* Another technique used for securing hash functions is the practice of salting.
* The idea of Cryptographic Salt is to add a string of random characters to a password before it is hashed and stored to create an extra layer of randomness.
* Salting helps prevent rainbow table attacks by ensuring that the same password used by two users will not return the same value because of the random salt value.
<img width="480" height="261" alt="image" src="https://github.com/user-attachments/assets/ef04ce3a-401c-4394-bbf2-66a234407342" />

# How to checksum a file:
1: Use one of these commands
* `md5sum file.txt`
* `sha1sum file.txt`
* `sha256sum file.txt`
* `sha512sum file.txt`
2: Check checksum with `___sum -c checksum.txt` (checksum.txt is the original hash)