### **[Kali Linux Cheat Sheet](https://docs.google.com/document/d/1aA8opcs1SnNZMf28bu7_R-iHtlGojcWP9Nxk4VqhqDA/edit?usp=sharing)**
# Make a User
<img width="637" height="400" alt="Screenshot 2026-01-28 185940" src="https://github.com/user-attachments/assets/28044635-7739-494f-a33f-7c3548822ff3" />

`sudo su`

`adduser [username]`

`usermod -aG sudo [username]`

# Making Scripts:
<img width="445" height="286" alt="image" src="https://github.com/user-attachments/assets/0348226b-862b-4f95-a8e0-ef20fef6e05f" />

`sudo nano [scriptname].sh`

`-l name-of-script.sh`

`sudo chmod +x [scriptname].sh` (If needed)

`./[scriptname.sh]`