
# Dev-Setup Notes

## 1. Environment Setup Notes-Tech42
1. Installed WSL2 with Ubuntu 24.04 on Windows.
2. Created the project folder inside the Linux filesystem:
   ```bash
   mkdir -p ~/dev-setup-alaar && cd ~/dev-setup-alaar
   '''
   ### Step 1:WSL With Ubuntu 24.04
   Installed a clean, isolated Ubuntu 24.04 instance for the program and set it as default:

```powershell
# Install Ubuntu 24.04 distribution on WSL
wsl --install -d Ubuntu-24.04

# Set Ubuntu 24.04 as the default Linux distribution
wsl --set-default Ubuntu-24.04
# Update package lists and upgrade all installed system packages
sudo apt update && sudo apt upgrade -y

# Verify the Linux kernel version and WSL2 architecture
uname -a

# Confirm the exact Ubuntu OS version installed
cat /etc/os-release
'''
### Step 2: Git (Windows & WSL)
bash'''
# Check the installed Git version
git --version
'''
### Step 3: Python 3.11 & Virtual Environment
bash'''
# Add the deadsnakes repository to access Python 3.11
sudo add-apt-repository ppa:deadsnakes/ppa -y

# Refresh package lists after adding the new repository
sudo apt update

# Install Python 3.11 along with venv and pip tools
sudo apt install python3.11 python3.11-venv python3.11-pip -y

# Verify Python 3.11 and pip versions
python3.11 --version
pip3 --version

# Navigate to the project folder and create an isolated virtual environment
cd ~/dev-setup-alaar
python3.11 -m venv venv

# Activate the virtual environment (use 'deactivate' to exit later)
source venv/bin/activate
'''
### Step 4: GitHub SSH Authentication
bash'''
# Generate a new Ed25519 SSH key linked to GitHub email
ssh-keygen -t ed25519 -C "aragi4905@gmail.com"

# Display the public key to copy and paste into GitHub SSH settings
cat ~/.ssh/id_ed25519.pub
'''

