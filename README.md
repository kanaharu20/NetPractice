*This project has been created as part of the 42 curriculum by hkanamit.*

# NetPractice

## Description

NetPractice is a hands-on exercise that introduces the basics of computer networking.
Each of the 10 levels shows a small simulated network that does not work.
To fix it, you change the editable (unshaded) fields: IP addresses, subnet masks and routes.
A level is solved when every goal at the top of the page is reached, for example "host A must communicate with host B".

The aim is to understand TCP/IP addressing: subnet masks, network and broadcast addresses, default gateways, and how packets travel through switches and routers.

## Instructions

### Run the training interface

The training interface is not included in this repository.
Download the archive attached to the project page on the intranet, then:

```bash
tar -xzf net_practice.1.9.tgz
cd net_practice
./run.sh
```

`run.sh` starts a local web server (`python3 -m http.server`) and opens the browser.
If it does not work, run it manually **from inside the `net_practice/` folder**:

```bash
cd net_practice
python3 -m http.server 49242
# then open http://localhost:49242
```

> Start the server inside `net_practice/`. If you start it from another folder, the pages return 404.

### Use the interface

- **Training** tab: enter your intranet login and click *Start!*. The login selects your personal configuration.
- **Evaluation** tab: 3 random levels from 6 to 10, to solve in 15 minutes.
- **Check again**: checks your configuration.
- **Logs** at the bottom of the page: explain why a packet is rejected (missing route, invalid IP, ...).
- **Next level**: appears when the level is solved.

### Export configurations

On each level, click **Get my config** before you go to the next level.
This downloads `levelN.json` (for example `level3.json`).

### Submission

- The **10 exported configuration files** (`level1.json` to `level10.json`, one per level) must be placed at the **root of the repository**.
- They must be exported after entering your login in the interface.
- During the defense, you must solve 3 random levels in limited time. No external tools are allowed; a simple calculator such as `bc` is tolerated.

## Resources

### Networking concepts studied

- **TCP/IP addressing** (IPv4 addresses)
- **Subnet masks** and CIDR notation
- **Default gateways** and routing tables
- **Routers and switches**
- **OSI layers**

### References

- [【入門】ネットワークの仕組み。Ethernet、TCP/IP、TLS、DNS。 (Naoya Tech, YouTube)](https://youtu.be/t0tVQkIAfos) – introduction to Ethernet, TCP/IP, TLS and DNS (in Japanese).

### Use of AI

AI (Claude) was used as a study partner:

- Explaining networking concepts (subnetting, routing, gateways) and answering questions while studying.
- Debugging the local server setup (finding why the pages returned 404).
- Writing this README.
