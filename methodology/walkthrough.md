# Methodology

## Setting Up the Kali Linux Environment

The practical activities were conducted using Kali Linux running in Oracle VirtualBox. The Kali Linux terminal was used to execute commands, manage tools, troubleshoot network connectivity, and perform security-related tasks.

The first step involved checking the system's network connectivity to ensure that the necessary tools and packages could be accessed.

## Network Connectivity Troubleshooting

During the initial setup, I encountered a DNS resolution problem while attempting to update the Kali Linux package repositories.

I first executed:

`sudo apt update`

The command returned a temporary failure resolving `http.kali.org`. To investigate the problem, I tested connectivity using Google's public DNS IP address:

`ping -c 4 8.8.8.8`

The test was successful, indicating that the system could communicate with an external IP address.

However, testing connectivity using:

`ping -c 4 google.com`

initially failed because the hostname could not be resolved.

To address this issue, I opened the DNS configuration file:

`sudo nano /etc/resolv.conf`

After making the necessary DNS configuration adjustment, I repeated the hostname connectivity test. Google successfully resolved to an IP address, and all four ping packets were received.

This confirmed that DNS resolution was working.

## Updating the Kali Linux System

After resolving the DNS issue, I updated the package repositories using:

`sudo apt update`

The update completed successfully, downloading approximately 77.2 MB of package information.

This ensured that the system could access the Kali Linux repositories and retrieve the required security tools.

## Identifying and Preparing Password Hashes

The next activity involved working with a password hash file named `admin`.

I used terminal commands such as:

- `pwd` – To identify the current working directory.
- `ls -la` – To list files, including hidden files.
- `cat admin` – To inspect the contents of the hash file.

The hash was identified as a SHA-256 hash.

This provided the necessary information for selecting the appropriate password-cracking format.

## Preparing the Password Wordlist

I identified the RockYou wordlist in the Kali Linux wordlists directory.

Since the wordlist was compressed, I extracted it using:

`sudo gunzip /usr/share/wordlists/rockyou.txt.gz`

I then confirmed that the extracted file was available:

`ls -lh /usr/share/wordlists/rockyou.txt`

The RockYou wordlist contains commonly used passwords and can be used for dictionary-based password auditing.

## Password Hash Cracking Using John the Ripper

I used John the Ripper to perform a dictionary-based password audit against the identified SHA-256 hash.

The command executed was:

`john --format=Raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt admin`

John the Ripper loaded the hash and compared it against password candidates from the RockYou wordlist.

The tool successfully identified the corresponding password.

To display the recovered result, I executed:

`john --show --format=Raw-SHA256 admin`

This confirmed that the password hash had been successfully cracked.

## Installing and Exploring Flask-Unsign

Another activity involved preparing Flask-Unsign, a security testing utility used to inspect and work with Flask session cookies.

My initial attempt to execute the module indicated that Flask-Unsign was not installed.

I therefore installed it using:

`python3 -m pip install flask-unsign --break-system-packages`

After installation, I verified that the utility was available by executing:

`python3 -m flask_unsign --help`

The help output displayed the available options, including:

- `--decode`: Decodes Flask session cookies.
- `--unsign`: Attempts to identify the secret key used to sign a session cookie.
- `--sign`: Creates a signed session cookie when provided with the required secret key.
- `--cookie`: Specifies the session cookie to be examined.

This confirmed that Flask-Unsign had been successfully installed and was ready for further security testing.

## Documentation and Evidence Collection

Throughout the practical activities, screenshots were captured to document the commands executed, tools installed, troubleshooting procedures, and results obtained.

The screenshots were uploaded to the GitHub repository under the `screenshots` directory to provide visual evidence of the practical work.

# Tools and Technologies Used

The following tools and technologies were used during the practical activities:

- **Kali Linux:** Operating system used for the security exercises.
- **Oracle VirtualBox:** Virtualization software used to run Kali Linux.
- **Terminal:** Used to execute Linux commands and manage the environment.
- **John the Ripper:** Used for dictionary-based password hash auditing.
- **RockYou Wordlist:** Used as a password candidate list.
- **Flask-Unsign:** Used to explore Flask session cookie security.
- **Ping:** Used to test network connectivity and DNS resolution.
- **APT:** Used to update package repositories.

# Challenges Encountered and Solutions

During the practical activities, I encountered several challenges:

**DNS Resolution Failure**

The Kali Linux system initially failed to resolve external domain names. Although connectivity to an external IP address was successful, domain-based connectivity tests failed.

*Solution:* I inspected and adjusted the DNS configuration through `/etc/resolv.conf`. Subsequent connectivity tests confirmed that DNS resolution was working.

**Compressed Wordlist**

The RockYou wordlist was initially stored in a compressed format.

*Solution:* I used the `gunzip` command to extract the wordlist before using it with John the Ripper.

**Flask-Unsign Not Installed**

My initial attempt to execute Flask-Unsign returned a module-not-found error.

*Solution:* I installed the utility using Python's package manager and verified its availability through the help command.

# Conclusion

The practical exercises provided valuable hands-on experience in using Kali Linux for cybersecurity activities.

I gained practical exposure to network troubleshooting, DNS configuration, Linux command-line operations, password hash auditing using John the Ripper, and preparing Flask-Unsign for session cookie security testing.

The exercises also demonstrated the importance of troubleshooting technical problems, understanding security tools, and documenting practical results.

Overall, the experience strengthened my understanding of Linux-based security testing and provided an opportunity to apply cybersecurity concepts in a practical environment.
