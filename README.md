# 🚀 Silicon Motion (SMI) USB Display Driver Installation Guide

This repository contains the installation file and step-by-step instructions to set up the **WL-UG7602HC** USB display adapter on **CachyOS / Arch Linux**.

---

## 📌 Device & Driver Info

* **Target Device:** WL-UG7602HC USB Video Adapter
* **Driver:** SMI USB Display (Silicon Motion)
* **Driver Version:** `v2.24.8.0`
* **File:** `SMIUSBDisplay-driver.2.24.8.0.run`

---

## 🛠️ Step-by-Step Installation

### 1. Install Kernel Headers and Dependencies
Before running the installer, ensure you have the correct kernel headers and the EVDI DKMS module installed:

  yay -S cachyos-headers evdi-dkms --noconfirm

---

### 2. Set Execution Permission
Make the installer executable:

  chmod +x SMIUSBDisplay-driver.2.24.8.0.run

---

### 3. Run the Installer
Execute the installer with root privileges:

  sudo ./SMIUSBDisplay-driver.2.24.8.0.run

---

### 4. Enable and Start the System Service
Enable the SMI display service so it starts automatically on boot, and start it immediately:

  sudo systemctl enable --now smiusbdisplay.service

---

### 5. Reboot System
Reboot your machine to apply all kernel module changes and initialize the adapter:

  sudo reboot

---

## 📤 Git Workflow (Adding Driver File to Repository)

If you are setting up this repository locally and want to push the installer executable to GitHub, execute:

  git add SMIUSBDisplay-driver.2.24.8.0.run
  git commit -m "Add SMI USB Display driver v2.24.8.0 for WL-UG7602HC"
  git push origin main
