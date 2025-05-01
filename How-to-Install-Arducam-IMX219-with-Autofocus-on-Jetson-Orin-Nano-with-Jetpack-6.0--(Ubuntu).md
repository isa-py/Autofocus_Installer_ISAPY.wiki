Welcome to the Autofocus_Installer_ISAPY wiki!

🔧 Installation Guide for Autofocus_Installer_ISAPY

To install the `Autofocus_Installer_ISAPY` package from GitHub on a Linux system (such as Jetson Orin Nano), follow these steps:

---

✅ 1. Clone the Repository

Open your terminal and run the following:

bash
git clone https://github.com/isa-py/Autofocus_Installer_ISAPY.git
cd Autofocus_Installer_ISAPY


---

✅ 2. Install Required Dependencies

Run the installer script provided in the repo:

bash
chmod +x install_full.sh
./install_full.sh


This will install:
- `python3-opencv`
- `i2c-tools`
- `v4l-utils`

---

✅ 3. Launch the Autofocus Script

Ensure your IMX219 camera is connected to **CAM1** (I2C bus 9), then run:

bash
python3 Autofocus_2025.py -i 9


> Replace `-i 9` with your actual I2C bus number if using CAM0 or other configuration.

---

🎛 Runtime Controls

- `ESC` → Exit the application
- `ENTER` → Manually re-run the autofocus process

---

📌 Notes

- Requires JetPack 6 or newer
- Ensure OpenCV was compiled with GStreamer support
- Run scripts with `sudo` if you encounter I2C permission issues