# Network-Traffic-Analysis-Wireshark-Basics
This project shows my first steps using Wireshark to capture and read network packets.

## 🏃 Steps I Took

* **Installation:** I installed Wireshark on Windows using the standard settings.
* **Capture:** I selected the active `Ethernet 3` interface and started recording live traffic.
* **Analysis:** I stopped the capture after a few moments to inspect the frozen packets.

---

## 🔍 Data Review

I analyzed **Frame 3** from my screen capture and found these key facts:

* **The Hosts:** The network talk is between two IP addresses: `172.31.37.205` and `172.31.55.248`.
* **The Ports:** I tracked TCP traffic moving between port `3389` and port `59248`.
* **The Security:** I saw `TLSv1.2` packets, confirming the connection is encrypted and safe.
* **The Hardware:** I opened the details layer to verify the source and destination MAC addresses.

---

## 🎓 Summary

* I learned how to target an active network line.
* I learned how to use basic Start and Stop functions.
* I learned how to find IPs and connection protocols in the packet list.
