# Virtual-AV-Room-Setup (Simulated Classroom Support Project)

### Created by: Lindsey Udeh

---

## Project Overview
This project simulates a **real classroom or conference room AV environment** using three Ubuntu virtual machines in VirtualBox.
It demonstrates the core responsibilities of an **Information Systems Technician** - including installation, configuration, troubleshooting, and support for computers, networks, and audio/visual systems.

---

## 🧩 Network Setup

| VM Name | Role | Tools Used | IP Address | Key Function |
|----------|------|-------------|-------------|---------------|
| **Instructor** | Ubuntu Desktop | Apache2 | `192.168.56.10` | Hosts and serves web content |
| **Projector** | Ubuntu Desktop | OBS Studio | `192.168.56.11` | Displays and broadcasts Instructor feed |
| **Student** | Ubuntu Desktop | Firefox Browser | `192.168.56.12` | Connects to Instructor’s webpage |

**Network Type:** Host-Only Adapter (192.168.56.0/24)
**Virtualization Platform:** Oracle VirtualBox
**Operating System:** Ubuntu 24.04 LTS

---

## ⚙️ Technologies & Tools
- **Apache2** – Configured as the web content host on the Instructor VM  
- **OBS Studio** – Used for capturing and overlaying the Instructor feed  
- **VirtualBox Networking** – NAT + Host-Only adapters for multi-VM communication  
- **Linux Tools** – `ping`, `ifconfig`, `nmcli`, `traceroute`, `systemctl`, `curl`

---

## 💡 Skills Demonstrated
✅ Network configuration between multiple VMs  
✅ Web server setup and management (Apache2)  
✅ AV system configuration using OBS Studio  
✅ Troubleshooting network and connectivity issues  
✅ Documentation and environment presentation for IT portfolios  

---

## 🧠 Troubleshooting Scenarios Practiced

| Issue | Resolution |
|--------|-------------|
| No network connectivity | Verified Host-Only adapters, restarted connections using `nmcli con up` |
| Webpage not loading | Restarted Apache service with `sudo systemctl restart apache2` |
| OBS mirror loop | Re-selected correct Firefox window under Window Capture |
| Connection timeout | Checked IP addresses and static assignment with `ip a` |

---

## 🖼️ Screenshots
**Instructor Webpage (Apache2 Output)**  
<img width="675" height="460" alt="instructor_server_file" src="https://github.com/user-attachments/assets/d958e240-8da4-4b9c-98a8-b08e68ce51f3" />

**OBS Display Scene (Projector VM)**
<img width="1353" height="751" alt="obs_virtual_av_room" src="https://github.com/user-attachments/assets/c6fdfde2-908c-42ef-917d-582176987d2d" />

**Student Viewing Instructor Feed**  
<img width="854" height="495" alt="student_view_of_instructor" src="https://github.com/user-attachments/assets/b63eef21-9991-428e-a334-6f2d1419613b" />

---

## 🧭 Network Diagram

<img width="845" height="501" alt="network-diagram drawio" src="https://github.com/user-attachments/assets/10ee38eb-a965-45bc-8d43-f49db4604cb3" />

[Uploading netwo<mxfile host="app.diagrams.net" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36" version="28.2.9">
  <diagram name="Page-1" id="xMJDt5WPWyC5LUZ5_hWb">
    <mxGraphModel dx="786" dy="469" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
rk-diagram.drawio…]()

> The Instructor VM (192.168.56.10) hosts Apache2 over the Host-Only network (192.168.56.0/24).  
> The Projector VM (192.168.56.11) and Student VM (192.168.56.12) both access the Instructor’s web page via HTTP.

         Host-Only Network (vboxnet0) — 192.168.56.0/24
                 /                 |                 \
                /                  |                  \
      192.168.56.10           192.168.56.11        192.168.56.12
       Instructor VM           Projector VM          Student VM
       (Apache2 web)           (OBS Studio)          (Firefox)
             ^                       |                    |
             |---- HTTP (80) --------|--------- HTTP (80)-|


---

## 🧰 Future Improvements
- Add login page for Instructor server using Flask  
- Enable SSH key-based access for secure remote administration  
- Expand to a 4-VM lab simulating a Help Desk support role  

---

## 🧾 Resume & LinkedIn Summary
> Built and documented a virtual classroom AV environment using Ubuntu, Apache2, and OBS.  
> Configured multi-VM networking, simulated video/audio routing, and authored troubleshooting procedures  
> to demonstrate enterprise-level IT and AV support capabilities.
> 
---

## 🏷️ Tags
`Linux` `VirtualBox` `Networking` `Apache` `OBS Studio` `Troubleshooting` `AV Systems` `IT Support`


























