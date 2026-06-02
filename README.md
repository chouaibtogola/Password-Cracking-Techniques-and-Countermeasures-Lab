# Password Cracking Techniques and Countermeasures Lab Documentation -EC-council

## Overview

This lab explored password-cracking techniques and defensive security measures in a controlled cybersecurity environment. Using Crowbar and John the Ripper, I performed password security assessments against a Windows RDP service and Linux password hashes. The exercises demonstrated how weak passwords can be compromised and emphasized the importance of implementing strong authentication controls.

---

## Lab Objectives

- Perform an active online attack against an RDP service.
- Identify weak credentials through password auditing.
- Analyze Linux password hashes.
- Understand brute-force and dictionary attack methodologies.
- Recommend security controls to mitigate password attacks.

---

## Environment

| Component | Description |
|------------|-------------|
| Attacker Machine | Parrot Security OS |
| Target Machine | Windows 11 |
| Tools Used | Nmap, Crowbar, Remmina, John the Ripper |
| Attack Types | Brute Force, Dictionary Attack |
| Authentication Service | RDP (Remote Desktop Protocol) |

---

# Part 1: RDP Password Assessment Using Crowbar

## Objective

The objective of this exercise was to identify weak RDP credentials through an online password attack within a controlled lab environment.

---

## Step 1: Service Enumeration

Before attempting authentication testing, I scanned the target machine to identify open services and their versions.

### Command

```bash
nmap -sV 10.10.1.11
```

### Explanation

- `-sV` performs service version detection.
- The scan identifies open ports and services running on the target system.

### Result

The scan revealed that the Remote Desktop Protocol (RDP) service was accessible on the target host.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/7cb96df7-e001-4161-9756-22bc53cf47e1" />

---

## Step 2: Credential Testing

After confirming RDP availability, I used Crowbar to test credentials from predefined username and password lists.

### Command

```bash
crowbar -b rdp -s 10.10.1.11/32 -U Usernames.txt -C Passwords.txt
```

### Explanation

| Parameter | Description |
|------------|-------------|
| -b rdp | Specifies RDP as the target service |
| -s | Target IP address |
| -U | Username list |
| -C | Password list |

### Result

Crowbar successfully identified valid credentials from the supplied wordlists.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/bb3cb08a-45c8-4fca-b957-7e86ba9b7765" />

---

## Step 3: Verify Access Using Remmina

To validate the discovered credentials, I connected to the target machine using Remmina Remote Desktop Client.

### Command

```bash
remmina
```

### Actions Performed

1. Opened Remmina.
2. Entered the target IP address.
3. Accepted the certificate warning.
4. Entered the discovered credentials.
5. Established an RDP session.

### Result

Successful remote access to the target system was obtained.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/46cafe96-0b9f-4c6b-8ca9-99c727968ed3" />

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/4d2dd79e-e4b5-46f8-b5fb-25cc2e840c76" />

---

## Findings

- Weak passwords can be discovered through automated credential testing.
- Exposed RDP services present a significant attack surface.
- Lack of account lockout policies increases susceptibility to brute-force attacks.
- Password complexity directly affects resistance to online attacks.

---

## Security Recommendations

### Strong Password Policies

Require:

- Minimum 12-14 characters
- Uppercase letters
- Lowercase letters
- Numbers
- Special characters

### Multi-Factor Authentication (MFA)

Implement MFA for all remote access services.

### Account Lockout Policies

Configure:

- Failed login thresholds
- Temporary account lockouts
- Progressive authentication delays

### Restrict RDP Access

- Use VPN access
- Restrict source IP addresses
- Disable direct internet exposure

### Monitoring

Monitor logs for:

- Excessive login failures
- Account lockouts
- Suspicious authentication attempts

---

# Part 2 Password Auditing Using John the Ripper

## Objective

The objective of this exercise was to audit Linux passwords by analyzing password hashes and identifying weak passwords through dictionary attacks.

---

## Step 1: Create Test User Accounts

Several user accounts were created with intentionally weak passwords.

### Commands

```bash
adduser --gecos "" jason
adduser --gecos "" david
adduser --gecos "" larry
```

### Passwords Assigned

| Username | Password |
|-----------|-----------|
| jason | alpha |
| david | qwerty |
| larry | 1234 |

---

## Step 2: Review User Information

### View User Accounts

```bash
cat /etc/passwd
```

### Result

Verified that the newly created users were added to the system.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/a507e116-2176-469d-9198-6205dafe36de" />

---

## Step 3: Examine Password Hashes

### Command

```bash
cat /etc/shadow
```

### Result

Observed password hashes stored within the shadow file.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/121cfe56-a4cf-408a-8a41-a9d46585ba35" />

---

## Step 4: Prepare Hash File

The password hashes were copied into a separate file for analysis.

### Command

```bash
cp /etc/shadow hashes.txt
```

### Verify File

```bash
cat hashes.txt
```

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/4c2d8b0a-6b32-4635-9e67-eb2c686d37ed" />

---

## Step 5: Perform Password Audit

John the Ripper was used to attempt password recovery using a dictionary attack.

### Command

```bash
john --format=crypt hashes.txt --wordlist=/home/attacker/Wordlists/Passwords.txt
```

### Explanation

| Parameter | Description |
|------------|-------------|
| --format=crypt | Specifies Unix crypt hash format |
| --wordlist | Path to password dictionary |

### Result

John the Ripper successfully recovered several weak passwords from the supplied dictionary.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/acf7998f-bc7f-4051-9a76-386db8848970" />

---

## Step 6: Display Cracked Passwords

### Command

```bash
john --show hashes.txt
```

### Result

Displayed the recovered credentials associated with the password hashes.

### Screenshot

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/b97c2e12-0d07-48e7-b456-fb6118f3d6a4" />

---

## Findings

- Common passwords such as:
  - alpha
  - qwerty
  - 1234

  were successfully cracked.

- Dictionary attacks remain highly effective against weak passwords.
- Password hashing alone cannot compensate for poor password choices.

---

## Key Concepts Learned

### Brute Force Attack

A method that systematically attempts many possible password combinations until the correct password is found.

### Dictionary Attack

An attack that uses a predefined list of common passwords and words to recover credentials.

### Password Hash

A one-way cryptographic representation of a password used for secure storage.

### Password Auditing

The process of assessing password strength and identifying weak credentials before attackers can exploit them.

### RDP (Remote Desktop Protocol)

A Microsoft protocol that enables remote access to Windows systems. Because it grants direct system access, it is frequently targeted by attackers.

---

## Indicators of a Brute Force Attack

Organizations should monitor for:

- Large numbers of failed login attempts
- Repeated authentication failures from a single source
- Authentication attempts against multiple accounts
- Frequent account lockouts
- Unusual login activity patterns
- Increased network traffic targeting authentication services

---

## Countermeasures Against Password Attacks

### Strong Password Policies

- Enforce password complexity requirements.
- Require longer passwords.
- Implement password history policies.

### Multi-Factor Authentication

- Require MFA for remote access services.

### Account Lockout Controls

- Limit authentication attempts.
- Delay repeated login attempts.

### Password Audits

- Conduct periodic password assessments.

### Security Awareness Training

- Promote password hygiene.
- Encourage password manager usage.
- Educate users on phishing threats.

### Monitoring and Alerting

- Centralize authentication logging.
- Configure brute-force detection alerts.

---

## Skills Demonstrated

- Network Service Enumeration
- Password Auditing
- Brute Force Assessment
- Dictionary Attacks
- Linux User Management
- Password Hash Analysis
- Remote Desktop Security Testing
- Security Control Evaluation
- Cybersecurity Documentation

---

## Tools Used

- Nmap
- Crowbar
- John the Ripper
- Remmina
- Linux CLI
- Parrot Security OS

---

## Conclusion

This lab demonstrated how password-cracking tools can identify weak credentials through online and offline attacks. By using Crowbar and John the Ripper in a controlled environment, I gained practical experience with password security assessments and learned the importance of strong passwords, multi-factor authentication, account lockout policies, and regular password audits to protect organizational assets.

---

**Author:** Chouaib Youssouf Togola  
**Category:** Cybersecurity Lab  
**Topic:** Password Cracking Techniques and Countermeasures
