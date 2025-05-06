# Welcome to the HackSecure-Internship wiki!

## Here you would see the process and procedures I used to tackle every tasks in this internship.

The internship presented itself with the following tasks;

**Web Testing Section**
1) Find all the ports that are open on the website http://testphp.vulnweb.com/
2) Brute force the website http://testphp.vulnweb.com/ and find the directories that are present in the website.
3) Make a login in the website http://testphp.vulnweb.com/ and intercept the network traffic using Wireshark and find the credentials that were transferred through the network.
4) Perform SQL injection on the login or search page of http://testphp.vulnweb.com/ and check if the website is vulnerable to SQLi by extracting database information.
5) Inject malicious JavaScript payloads in input fields (such as the comment section or search box) to see if the website is vulnerable to stored or reflected XSS attacks.

**Programming Section**
1. Password Strength Checker
- Create a Python program to evaluate password strength based on length, uppercase/lowercase letters, numbers, and special characters.
- Provide feedback like "Weak," "Moderate," or "Strong."
2. Basic Port Scanner
- Write a Python script to scan open ports on a given IP address and port range.
- Handle invalid inputs and display open ports.
3. File Encryption/Decryption Tool
- Create a Python program to encrypt and decrypt text files using a secret key with the cryptography library.
- Include options to save the output as a new file.


My Experience in the Internship
I started off with the web testing section where I performed the below to determine the ip address of the website (note: the two command give the same output) 
host testphp.vulnweb.com 
and
nslookup testphp.vulnweb.com

Next, I went on with an nmap scan to determine the open ports which I was greeted with only one, **80/tcp open  http    nginx 1.19.0**. Everything was moving fine as I went on and on with the task. The first challenge I encountered was using gobuster which I was surprised that I was having issues with it. The first issue with gobuster was I didn't use the right command. I was missing some letters in the command I was using which I didn't notice but was able to solve it after thinking and looking. After that, I had issues with my directory scan finishing. It always ended with and error even when it started smoothly. Little did I know that it was my internet connection that was disrupting the scan, solved the problem by changing location, after that the scan result came in with the following directories;
* http://testphp.vulnweb.com/admin/
* http://testphp.vulnweb.com/Connections/
* http://testphp.vulnweb.com/CVS/
* http://testphp.vulnweb.com/Root
* http://testphp.vulnweb.com/CVS/Entries
* http://testphp.vulnweb.com/CVS/Repositories
* http://testphp.vulnweb.com/favicon.ico
* http://testphp.vulnweb.com/.idea/
* http://testphp.vulnweb.com/.idea/modules.xml
* http://testphp.vulnweb.com/.idea//modules.xml
* http://testphp.vulnweb.com/.idea/misc.xml
* http://testphp.vulnweb.com/.idea/encodings.xml
* http://testphp.vulnweb.com/.idea/scope/scope_settingd.xml
* http://testphp.vulnweb.com/.idea/.name
* http://testphp.vulnweb.com/.idea/vcs.xml
* http://testphp.vulnweb.com/.idea/workspace.xml
* http://testphp.vulnweb.com/images/
* http://testphp.vulnweb.com/index.bak
* http://testphp.vulnweb.com/index.php
* http://testphp.vulnweb.com/index.zip
* http://testphp.vulnweb.com/ilogin.php
* http://testphp.vulnweb.com/pictures/
* http://testphp.vulnweb.com/secured/
* http://testphp.vulnweb.com/Templates/
* http://testphp.vulnweb.com/vendor/

Feeling fulfilled, I went on to the next task which was easy. I booted up wireshark ready to capture some credentials. Logged in to the profile and capture the packets. on analyzing the result, I discovered the credential inputted to login were visible.


 