## CIA / AIC Triad
- Confidentiality - Limiting access to a resource
- Integrity - Ensuring proper use and distribution of resource
- Availability - Ensuring proper access to resource
- Non-Repudiation - Inability to deny an occurance
## National Institute of Standards and Technology (NIST) Framework
- Identify - Develop policies, evaluate risks and threats, recommend security controls
- Protect - Manage hardware and software, consider security at every stage
- Detect - Monitor systems and ensure effectiveness
- Respond - Identify, contain, analyze threats
- Recover - Restore systems and data after attack

## CIA vs NIST Framework
- CIA is collection of ideas about security
- NIST Framework can be applied more actively

## Device Security
- Control physical access to computers
- Computers are high-value targets
	- Physical value
	- Data value
- Equipment lock
	- Kensington Lock most common
	- Tethers device to a physical location
- USB Locks
	- Prevents use of a USB port
- Location
	- Put critical hardware in a locked server room

## Authentication
- Ensure a user is who they say they are
- Something You Know
	- Login credentials - username and password
	- Passphrase
	- PIN / Passcode (Personal Identification Number)
	- Pattern - Touchscreen draw on grid
	- PII - Security questions about the user
- Something You Have
	- Hardware Token - SecurID
	- Authenticator apps - Smart phones
- Something You Are
	- Biometric Authentication - fingerprint, retina, iris pattern scanner, facial, voice recognition
- MFA Multi-factor Authentication - Using 2 or more authentication methods
- 2FA Two-factor Authentication - Using exactly 2
- SSO Single Sign On - Sign into multiple services / applications with one set of credentials
	- Makes a system more vulnerable

## Authorization
- Ensure user is allowed certain privileges 
- Permissions
	- Read
	- Write
	- Execute
	- Delete
- Principle of least privilege
	- User only has privileges that let them do their job
- Users and groups
	- Administrators - Get all permissions, root user
	- Standard user - Default permissions, limited access to resources

## Accounting
- Documenting user actions on computer system
- Logging
- Sign-on attempts
- Software use
- File modification
- Time of event / access
-  Connection information / IP address
- Location tracking 
	- GPS
	- cell towers
	- Bluetooth
	- Wi-Fi
	- Geofencing
		- Drawing a line around asset location
		- If asset moves outside of line warning sent and must reauthenticate
 Browsing history
	- Track websites you go to
	- Track where you accessed website from
	- Also track your location

## Threat Actors
- Entity that poses / has capitalized on a security risk
- Social Media
	- Using social media to obtain PII
	- Will friend you on social media to phish information in DMs
- Lunchtime Attack
	- Attacker uses open device when user is not around
	- Use password-protected screen saver, set to a low time
	- Manually lock your screen
- Shoulder Surfing
	- Looking over your shoulder when you enter sensitive information
	- Be cautious
	- Use privacy screen
- Tailgating
	- Attacker gains entry by following authorized
	- Vestibule - Two doors, one door requires credentials, both can't be opened at the same

## Social Engineering
- Phishing
	- Using a false context to trick user into revealing private information
	- Fake website login page
		- User believes they are accessing the real site, entered credentials go straight to the user
	- Usually an email blast
	- Giveaways
		- Doesn't use your name, Generic Dear Customer greeting
		- Spelling / grammar errors
		- Call for immediate action, threatening account suspension
		- Unrecognized URL from link
- Spear Phishing
	- Directed / targeted phishing attacks
	- Attacker already knows some information about target
	- Use unique details specific to target to gain trust
	- Emails appearing to come from a friend
		- Reply to email to verify identity
- Smishing
	- SMS based phishing
	- Account verification scam - Scare user of unauthorized activity on their account, request login
	- Prize / Lottery scam - User won prize, request personal information to get prize
	- Tech Support scam
	- Bank Fraud Alerts
	- Tax Scams
	- Service Cancellation

## Malware
- Virus
	- Most dangerous, can spread
	- Needs a user device / host device
	- Can't break computer system
	- Stop programs / OS from functioning properly
	- Can delete / modify / corrupt data
- Ransomware
	- Locks up computer
	- Demands money to release it
- Worm
	- Like a virus but doesn't need human interaction / intervention
	- Faster, more aggressive
	- Can install backdoor, allows future unauthorized access
- Spyware
	- Records your interactions with computer
	- Keylogger - Records what you type
	- Make money by showing annoying pop ups / ads
		- Get into your computer by bundling themselves with legitimate programs

## Layered Security
- Security controls throughout the network
- Defense in depth
- Separation of duties
	- Defends against insider threats
	- Split steps of task amongst multiple parties
- Network segmentation
	- Separating file systems and resources

## Firewalls
- Filters network traffic
- Uses rules to accept / reject traffic
- Considers
	- Source
	- Destination
	- Protocol - http / https, TLS / SSL
- Hardware or software
- Sometimes come pre-installed
- Using multiple firewalls can have conflicts, use one trusted firewall

## Antivirus Software
- Have list of known virus patterns, definitions / signatures
- Heuristics - Looks for actions / behaviors similar to what viruses do
- Real time scanning
	- Virus / worms
	- Trojans
	- PUPs (Potentially Unwanted Programs)
- Slows computer, but adds protection
- Identifies / stops viruses
- Two types
	- Personal security suite - protects one computer
	- Network security suite - protects network
- Cleaning - Once virus is found, will remove virus
- Quarantining - Blocks attempts to open virus, locked box
	- Might not want to delete because could be false positive
- Keep them updated
- Using multiple antivirus can conflict, use one

## Patch Management
- Checking for software updates
- Testing updates
- Rolling out updates
- Application lifecycle
	- Pre-release, alpha, beta
	- Active release
	- Deprecated (no longer supported, don't use)
- Deprecated software still works but is no longer being supported / patched
- Zero Day Attack
	- Microsoft used to have patch Tuesdays
	- Vulnerable to vulnerabilities that are unknown since the software has been known for zero days

[Every Type of Computer Virus Explained in 8 Minutes](https://www.youtube.com/watch?v=VJFaO2-zsCU)
[What is a Firewall?](https://www.youtube.com/watch?v=kDEX1HXybrU)
[How Does Antivirus and Antimalware Software Work?](https://www.youtube.com/watch?v=bTU1jbVXlmM)