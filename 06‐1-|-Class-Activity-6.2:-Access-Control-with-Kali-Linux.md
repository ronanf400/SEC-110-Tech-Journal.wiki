# How to set up time based restrictions:

1. `sudo nano /etc/pam.d/common-auth`
2. Add the following line at the top of the file: `account required pam_time.so`
<img width="602" height="93" alt="image" src="https://github.com/user-attachments/assets/935f9e2d-822e-4c23-9675-223a93d11852" />

3. Use the pam_time.so module to restrict login times `sudo nano /etc/security/time.conf`
4. Scroll down to the line that says `#blank;ttyl* & !ttyp*;you|meAl0000-24000`
5. Allow the guest user to login between a specified time window (here its 8am-7pm)
<img width="585" height="120" alt="Screenshot 2026-02-25 190432" src="https://github.com/user-attachments/assets/b8e0d85c-f48a-4bc2-820c-3c346e42126d" />

# How to set up Password Policies:

1. Install Password policy module: `sudo apt install libpam-pwquality`
2. Once everything is installed edit the password policy: `sudo nano /etc/security/pwquality.conf`
3. Set requirements for:
* Minimum length: Uncomment `minlin = 8`. Change 8 to 15, the NIST recommended minimum password length.
* Maximum repeating characters: Uncomment `maxrepeat = 0`. Change 0 to 3, so users can’t repeat the same character more than three times.
* Username exclusion: Uncomment `usercheck = 1`. This will prevent users from including their username in the password.
* Enable for root: Uncomment `enforce_for_root`. This means that even when you are the root user the password policy still applies.

# How to set file permisions:
1: Change read/write/execute access with `chmod: sudo chmod 600 /home/File` (only owner can read/write)
<img width="572" height="159" alt="Screenshot 2026-02-25 192650" src="https://github.com/user-attachments/assets/02b66784-f7e4-4cec-a696-a094a73b3c0a" />