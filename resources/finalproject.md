# Cyber Capstone Requirements


Your capstone project is an opportunity to apply the cybersecurity tools and scripting skills you have learned throughout this course. The goal is to create a project that demonstrates both technical cybersecurity concepts and your ability to script solutions in a cybersecurity context.

Your capstone is your chance to demonstrate technical competence and problem-solving skills. Think about how your project relates to real-world cybersecurity jobs, whether in network security, penetration testing, security automation, incident response, or IT operations.

Most importantly, make it something you're proud to present!

---

#### You may choose one of the following project structures:

#### 1) Integrated Project:
A single project that both utilizes cybersecurity tools/software and incorporates scripting. 

#### 2) Split Approach:
Two smaller projects:

- A cybersecurity-focused project that demonstrates your understanding of cybersecurity tools/scripting.
- A scripting-focused project that demonstrates your coding proficiency in a cybersecurity-related context.

*This option is for those whose primary project doesn’t require much scripting but still need to showcase their coding skills.*

---

### Presentation Expectations

You will give an approx. 15 minute live demo showcasing your project to your cohort. 

Your presentation should generally follow this schema:
- Demo your project(s) use case and effective end result
- After you conclude presenting your project, provide a behind-the-scenes look at the underlying structure and development of your project.
- Discuss troubleshooting and issues you encountered while creating your project
- End by discussing the cyber relevance of your project (careers, jobs, situations, etc.)

There will be an approximately 10 min Q&A from your cohort following the presentation.

---

### Project Requirements
Expectations for the scope and robustness of your coding and technical project can be found below. These should both be satisfied regardless of your the project structure.

#### Coding Expectations
Your code should demonstrate a solid understanding of the programming and scripting concepts covered in this course. Bash, PowerShell, and Python are all acceptable lanaguages to demo, as well as other languages you care to explore. 

Whichever language you use, your script(s) should generally include the following:

##### Core Concepts:

- Execution of scripts & Shebang (for Bash scripts)
- Variable declaration & assignment
- User input and input validation
- Common data types: int, char, str, float, list, array, etc.
- Arithmetic operations (+, -, *, /, %)
- Logical control structures (if, elif, for, while, case)
- Error handling (try... except)
- Clean output
- Commenting for readability

#### Advanced Concepts (if applicable):

- File handling (reading/writing files)
- Output redirection
- Index referencing
- Using external libraries/modules (import in Python)
- Function definitions & function calls
- Library, class, and object members and methods

*You will not need to use all these concepts, but your project should naturally incorporate many.*

#### Technical Expectations

Your capstone project should demonstrate hands-on technical skills using cybersecurity tools, platforms, or concepts relevant to real-world security roles that go beyond lab exercises. Your project should demonstrate your deeper knowledge of a particular tool or demonstrate your ability to leverage many tools to work together.

--- 

#### Best Practices and Hints

Test your project in advance to avoid fixing broken code or features during your demo.

Comment a ton in your code — it helps with clarity and keeps you on track during the presentation.

Understand your project fully and don’t rely on code you don’t understand. You do not need to know the minute details of how your code works like how it iteracts with memory or with the operating system, etc. Just be able to explain the broader programming concepts.

Use external resources like AI tools to help inspire your project, but make sure you can explain what you implement.


Write step-by-step notes to structure your presentation smoothly.

Use your cohort or instructors to help inform your ideas, demo your project, or get troubleshooting advice!

---

Below are some examples of tools and technologies you can use, but you are not limited to these options:

#### Network Security & Analysis

Wireshark – Packet capture and network traffic analysis.

tcpdump - CLI packet capture

Hping3 – Craft and send custom TCP, UDP, and ICMP packets for network testing.

Traceroute / MTR – Analyze network paths and latency between systems.

Nmap – Network scanning, service enumeration, and vulnerability detection.

Dig – Query DNS records to analyze domain configurations.

Advanced IP Scanner - Windows tool for network reconnaissance

#### Offensive Security & Ethical Hacking

theHarvester - Information gathering against target URLs

Hydra – Automated password brute-forcing.

arp-scan - IP/MAC address mapping

SQL Injection Testing – Using SQL-based attacks to test database security.

Site Cloning - Clone a web site in an effort to harvest credentials (man in the middle).

#### Cloud & Infrastructure Security

AWS – Security configurations (security policies), IAM roles (IAM), monitoring (CloudWatch), and cloud-based security solutions (Directory, etc.).

Windows Server – Active Directory setup, GPO(Group Policy Object)s, user management, and security policies.

PowerShell – Scripting automation for Windows security tasks.

#### Security Tools

Firewall Configuration - Use Windows Defender or Linux firewall tools to create or manage rules for network traffic

Curl / Wget – Retrieve web-based data or test APIs for vulnerabilities.

Log Analysis/Registry Edits - Diagnose issues with machines using logs or configuring system settings


#### Virtualization and Cloud

Virtualbox - Locally create VMs to create an isolated environment to test your tools

AWS/Azure - Create cloud resources and demonstrate your ability to effectively use those services to test your project

#### General IT Operations

Linux/Windows CLI commands - Utilize ping, ipconfig, netstat, etc. to get basic information about a given machine.

Backups and Data Restoration - Disaster recovery practices

Disk Management/Partitioning - Data storage optimizations

Process Explorer

Network Configuration (ipconfig - Windows, ifconfig - Linux)

#### Etc Tools

Issue Tracking (Jira, Spiceworks)

Test Malware (EICAR)

OS Imaging/Deployment

SQL Servers

Linux Distros (Kali Purple, Ubuntu, etc.)

Cisco Packet Tracer Network Simulation

AWS/Azure Fundamentals


#### Example Integrated Projects
1) Automated Recon Tool
- Create a SOC analyst's automated network reconnaissance tool using Nmap, Traceroute, Dig, to generate a structured and presentable security report. The tool is always active, collecting data against its given targets, and generates its report via PDF or datasheet. Demo the tool against a locally run sandbox environment to validate the results of the tool.

2) Network Traffic Analysis and Alert Tool
- Create an incident responder's network capture tool that yields suspicious traffic based on predefined rules.
Use Wireshark, tcpdump, or TShark to capture packets, and create a script to scan the files for anomalies, generating an alert on findings. Demo this tool by simulating an attack (the host runs the tool capturing and analyzing the packets, a locally hosted VM attacks the host using nmap, hping3, or some other brute-force attempt)

3) AWS Security Scanner
- Create a cloud ops' security scanner looking for misconfiguration in AWS resources. Deploy lightweight resources like empty S3 (Simple Storage Solution) buckets, and use the tool to generate a security compliance report. Utilize AWS CLI or Python's boto3 SDK to script the tool, and demo faults in the poorly configured resources.

4) Windows Active Directory Security Lab
- Playing both the role of red and blue team, create a domain through a Windows Server VM and simulate an attack against it to gain illegitimate authentication and authorization to example users/machines/resources hosted in the domain. The red team could use phishing or brute force tools, while the blue team uses PowerShell scripting to create security audits, log failed authentication attempts, automatically disable attacked accounts, etc.

---

Think about:
- What security problems interest you?
- How do cybersecurity professionals solve them?
- How can scripting make their job easier?