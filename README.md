# All Assignments: Cisco Packet Tracer

> A collection of Cisco Packet Tracer lab activities, solutions and reports from a Computer Networks course, covering router configuration, static and dynamic routing (RIPv2, EIGRP, OSPF, BGP), IPv6 and inter-VLAN routing.

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Overview

This repository collects networking lab work done in **Cisco Packet Tracer**. Most labs include:

- a Packet Tracer **activity** file (`.pka`) or **network** file (`.pkt`)
- the lab **directions/instructions** (`.pdf` / `.doc`)
- a **solution** or **solution report** (`.doc` / `.docx`) and, for some labs, an addressing table

Lab numbers follow the Cisco Networking Academy (CCNA) curriculum numbering used in the file names. Files prefixed with `E2_` come from the CCNA Exploration 2 (*Routing Protocols and Concepts*) material.

## Contents

### Top-level assignments (`Assignments/`)

| File | Description |
|------|-------------|
| `1.1.4.6 Lab - Configuring Basic Router Settings with IOS CLI.pdf` + `1.1.4.6.pkt` | Basic router configuration using the IOS command line |
| `1.1.4.7 Lab - Configuring Basic Router Settings with CCP.pdf` + `1.1.4.7.pkt` | Basic router configuration using Cisco Configuration Professional |
| `E2_PTAct_1_6_1_Directions.(pdf/docx/pka)` | Packet Tracer activity 1.6.1 with directions |
| `Assignment 01.docx` | Routing concepts and configuration study guide (based on CCNA Routing and Switching Essentials v6) |
| `IP V6.docx` | IPv6 protocol engineering and deployment assignment report |

### Basic Routing Lab (`Assignments/Basic Routing Lab/`)

| Lab folder | Contents |
|------------|----------|
| `Lab (1.6.1)` | Activity, directions, solved directions |
| `Lab (2.9.1)`, `Lab (2.9.1.3)` | Activities, directions, solution report, addressing table |
| `Lab (3.6.1)`, `Lab (3.6.1.3)` | Activities, directions, solution report, addressing table, `MID EXAM.pka` |
| `Lab (4.6.1)`, `Lab (4.7.1)` | Lab and activity files, directions, solutions / solution report |
| `Lab (5.6.1)`, `Lab (5.6.2.2)`, `Lab (5.7.1)`, `Lab (5.7.1.3)` | Activities (incl. 5.6.1.2a/b/c), directions, solutions |
| `Lab (6.4.1)` to `Lab (6.4.6.2)`, `Lab (6.5.1)` | Activity series 6.4.x with solutions, addressing table, 6.5.1 activity |
| `Lab (8.4.2)`, `Lab (8.5.1)` | Activities, lab and directions documents |
| `Lab (9.6.2)`, `Lab (9.6.3)`, `Lab (9.7.1)` | Activities, labs, solutions, directions |
| `Lab (11.6.3)`, `Lab (11.7.1)` | OSPF lab and activity with solution and directions |

### Dynamic Routing Protocols (`Assignments/Dynamic Routing protocol/`)

| Lab folder | Protocol | Contents |
|------------|----------|----------|
| `RIP 2 Lab (7.5.1)`, `(7.5.2)`, `(7.5.3)`, `(7.6.1)` | RIPv2 | Activities (incl. a completed 7.5.2.2 file), solutions, directions, scripts |
| `EIGRP Lab (9.6.1)`, `EIGRP Lab (10.3.1)` | EIGRP | Activities, solutions, directions |
| `New EIGRP` | EIGRP (IPv4) | 4.0.1.2 Classless EIGRP, 4.2.2.4 Configuring Basic EIGRP with IPv4 (activity + instructions), 4.2.2.5 lab |
| `OSPF Lab (11.6.1)`, `OSPF Lab (11.6.2)` | OSPF | Activities and solutions |
| `ID-2102049.zip` | – | Zipped archive of this folder's labs |

### BGP labs

| Folder | Contents |
|--------|----------|
| `Assignments/Problem_Lab_BGP/` | Starting `.pkt` files: BGP Configuration, BGP Multihomed Network, BGP Troubleshooting 1 to 4 |
| `Assignments/BGP Assignment solve/` | Completed / fixed versions of the same six BGP labs |
| `Assignments/Problem_Lab_BGP/Dynamic Route BGP/` | Reference course material for labs 50 to 55 (BGP Configuration, Troubleshooting 1 to 4, Multihomed Network): video walkthroughs (`.mp4` / `.vtt` subtitles), course notes and initial/completed Packet Tracer files (zipped) |

### Inter-VLAN routing (`Assignments/Problem_Lab_Extra_Vlan_Config/`)

| File | Description |
|------|-------------|
| `6.3.3.6 Packet Tracer - Configuring Router-on-a-Stick Inter-VLAN Routing` (`.pka` + instructions) | Router-on-a-stick inter-VLAN routing |
| `6.4.1.2 Packet Tracer - Skills Integration Challenge` (`.pka` + instructions) | Skills integration challenge, with a link to a solution video |
| `Problem_Lab_Extra_Vlan_Config - Copy.zip` | Zipped copy of the folder |

## How to Use

1. Install **[Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)** (free with a Cisco Networking Academy account). Older `.pka` files may need a compatible Packet Tracer version.
2. Clone the repository:

   ```bash
   git clone https://github.com/epsilonnotpstu/All-Assignment--Cisco-Packet-Tracer-.git
   ```

   The repository is large (about 300 MB, mostly the BGP video material).
3. Open a `.pka` (activity) or `.pkt` (network) file in Packet Tracer and follow the matching directions document in the same folder.

## License

The author's own work in this repository (solutions, reports and completed Packet Tracer files) is released under the [MIT License](LICENSE). Lab instructions, original activity files and course videos/notes from Cisco Networking Academy or other course providers remain the property of their respective owners and are included for educational reference only.

## Author

**Md. Afridi Alom Pranto**
Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
