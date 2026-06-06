*This project has been created as part of the 42 curriculum by nirugger*

# NetPractice

## Description

NetPractice is a networking project from the 42 curriculum designed to introduce the fundamental concepts of computer networking.

The goal of the project is to solve a series of network configuration exercises by correctly configuring IP addresses, subnet masks, gateways, and routers. Through 10 progressively challenging levels, students learn how devices communicate within and across networks using the TCP/IP protocol suite.

This project focuses on understanding:

- IP addressing
- Subnet masks
- Default gateways
- Routers and switches
- Network segmentation
- Basic TCP/IP networking concepts

---

## Instructions

### Running the Training Interface

1. Download and extract the NetPractice project files.
2. Open a terminal in the extracted folder.
3. Run:

```bash
./run.sh
```

This script starts a local web server and opens the training interface in your browser.

If `run.sh` does not work, start the server manually:

```bash
python3 -m http.server 49242
```

Then open:

```text
http://localhost:49242
```

in your web browser.

### Completing the Exercises

1. Enter your 42 login in the interface.
2. Solve each networking level by modifying the editable fields.
3. Use **Check again** to validate your configuration.
4. Once a level is completed, click **Get my config** to export the configuration file.
5. Repeat the process for all 10 levels.

### Submission Requirements

The repository root must contain:

- `README.md`
- 10 exported configuration files (one for each level)

Example:

```text
.
├── README.md
├── level1.json
├── level2.json
├── level3.json
├── level4.json
├── level5.json
├── level6.json
├── level7.json
├── level8.json
├── level9.json
└── level10.json
```

---

## Concepts Learned

During this project I studied and practiced:

- TCP/IP addressing
- IPv4 addressing
- Subnet masks
- Network and host portions of an address
- Default gateways
- Routers
- Switches
- Routing between networks
- Network troubleshooting
- Basic OSI model concepts
- Connectivity verification

---

## Resources

### Peers

- fbertozz
- tvanni

They've been my main resource, dissipating my doubts and enlightening my path to net comprehension.

### Useful Articles and Tutorials

- https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/
- https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/
- https://www.geeksforgeeks.org/computer-network-tutorials/
- https://www.cisco.com/c/en/us/products/switches/what-is-a-network-switch.html

### AI Usage

AI tools were used exclusively as learning aids during the project.

Tasks supported by AI included:

- Assisting in the creation of project documentation (README)


---

## Key Takeaways

NetPractice provided practical experience with network configuration and troubleshooting. By completing the exercises, I gained a stronger understanding of how IP addressing, subnet masks, gateways, routers, and switches work together to enable communication across networks.
