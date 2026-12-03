# AppleDeviceID
# AppleDeviceID

**AppleDeviceID** is a lightweight, fast, always-on-top desktop utility built for mobile repair technicians and iOS software specialists. It instantly identifies connected iPhone and iPad devices across all connection states—without the bloat of heavy third-party suites.

---

## ✨ Key Features

- **Instant Multi-Mode Detection:** Automatically recognizes devices in **Normal Mode**, **Recovery Mode**, and **DFU Mode**.
- **Exact IPSW Target Mapping:** Maps hardware identifiers (`ProductType` and `CPID/BDID`) to marketing names and exact **IPSW firmware target strings** (covering iPhone 6 through the iPhone 18 series, as well as iPad, iPad Air, iPad mini, and iPad Pro models).
- **Essential Technician Readouts (Normal Mode):**
  - **Serial Number (SN):** Displays the device serial number with **one-click copy to clipboard** (also reads `SRNM` in Recovery/DFU when exposed by the device).
  - **iOS / iPadOS Version:** Displays the installed firmware version.
  - **Storage Capacity:** Shows total device capacity in GB.
  - **Activation Status Indicator:** Visual status dot indicating whether the device is `Activated` or `Unactivated`.
- **One-Click Recovery Exit:** Kick stuck devices out of Recovery Mode back to normal boot with a single click (`Exit`).
- **Quick iCloud / FMI Check Shortcuts:** Dedicated toolbar buttons (`Check1` & `Check2`) for instant browser lookup on **iUnlocker** and **iFreeiCloud**.
- **Always-On-Top Floating Window:** Compact dark-mode interface designed to stay visible above your workspace during flashing and diagnostics.
- **Native Launch at Login (macOS):** Built-in `AutoStart ON/OFF` toggle powered by `SMAppService`.

---

## 📥 Download

Download the latest release for your operating system from the **[Releases](../../releases)** page:

- **macOS:** `AppleDeviceID-macOS.zip`
- **Windows:** `AppleDeviceID-Windows.zip` (or `.exe`)

---

## 🚀 Installation & First Run

### macOS
1. Download and extract `AppleDeviceID-macOS.zip`.
2. Move **`AppleDeviceID.app`** to your **Applications** folder.
3. **First-time launch:** Because the app is distributed outside the Mac App Store, **Right-Click** (or `Control + Click`) on `AppleDeviceID.app` and select **Open** → **Open**. After the first launch, it will open normally with a double-click.

### Windows
1. Download and extract the Windows archive.
2. Ensure **Apple Mobile Device Support** (iTunes or Apple Devices drivers) is installed on your PC so Windows can communicate with iOS devices in Normal, Recovery, and DFU modes.
3. Run the executable directly.

---

## 👨‍💻 Author

Developed by **Dhyaalden H. Ali**  
- [Google Scholar](https://scholar.google.com/citations?user=dVEFP9AAAAAJ&hl=en)  
- [Files & Resources](https://tiny.cc/dyid2)
