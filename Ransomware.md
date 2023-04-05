Here is our python code: 
[ransom.py](https://github.com/Sguinther/SEC440TJ/blob/main/ransom.py)

This code uses the pycryptodome module as well as OS. This code is a simple example of encryption that can be run against a system and lock it down completely in a few simple steps. 

1. hard code directory path and file extension type to be encrypted
2. choose if you want to encrypt or decrypt (should be in two separate files but this truncates that)
3. Run 

Here is our powershell code:


One thing we noticed throughout our testing is that permission controls on files were our biggest hinderance for trying to get these programs to run. If there error was not a missing module or syntax error it was 100% of the time a failure to execute operations on a file due to least access policies in place. This is useful to know when securing your systems. 

After reading a bunch online about preventative measures, here are some key takeaways for securing your system from ransomware:

For a Linux web server system:

- Keep your software up-to-date: Ensure that your Linux web server system is running the latest version of software with security patches. This includes not just the operating system, but also any applications and plugins that you may be using.

- Restrict user access: Limit access to your Linux web server system to only those who need it. This helps reduce the risk of a ransomware attack caused by a malicious insider or an unwitting user.

- Implement strong authentication: Use strong authentication methods such as two-factor authentication (2FA) to protect your Linux web server system from unauthorized access.

- Use backups: Regularly backup your data to an external source that is not connected to your Linux web server system. This ensures that in the event of a ransomware attack, you can restore your data without having to pay the ransom.

For a Windows domain system:

- Train your users: Educate your users on how to identify and avoid phishing emails, which are a common method for delivering ransomware.

- Patch and update: Keep your Windows domain system up-to-date with the latest security patches and updates to reduce the likelihood of a ransomware attack.

- Implement least privilege: Use the principle of least privilege to restrict user access and limit the damage that a ransomware attack can cause.

- Use backups: Regularly backup your data to an external source that is not connected to your Windows domain system. This ensures that in the event of a ransomware attack, you can restore your data without having to pay the ransom.

