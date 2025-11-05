# Rapid7 — macOS Installer

Install with a single click using our signed `.pkg` installer.

---

## 📥 Installation

### Option 1: Download from GitHub Releases (Recommended)

1. Go to the [**[Latest Release] [https://github.com/humansciencesit-cpu/packages/releases/tag/rapid7**]
2. Download the file:  
    
3. Double-click the `.pkg` file to launch the installer  
4. Follow the on-screen instructions  
5. Launch from Applications or Spotlight (`Cmd + Space`)

---

### Option 2: Install via Terminal (Advanced)

```bash
# Step 1: Download the .pkg file
curl -L -o rapid7-insight-agent-4.0.19.57-1.arm64.pkg \
  "https://github.com/humansciencesit-cpu/packages/releases/download/rapid7/rapid7-insight-agent-4.0.19.57-1.arm64.pkg"

# Step 2: Install it silently
sudo installer -pkg rapid7-insight-agent-4.0.19.57-1.arm64.pkg -target /
