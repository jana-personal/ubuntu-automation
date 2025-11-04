# Ubuntu Automation

An Ansible-based automation tool for setting up a complete Ubuntu development environment with a single command.

## Overview

This project automates the installation and configuration of essential development tools, applications, and utilities on Ubuntu systems. It's designed to help developers quickly set up a consistent development environment across multiple machines.

## What Gets Installed

### Development Tools
- **Apache2** - Web server
- **MySQL Server** - Database server
- **PHP** - Server-side scripting language
- **Python3** - Programming language
- **Git** - Version control system
- **Vim** - Text editor
- **VS Code** - Code editor
- **PyCharm Community Edition** - Python IDE

### System Utilities
- **Zsh** - Advanced shell
- **Oh-My-Zsh** - Zsh configuration framework
- **Terminator** - Terminal emulator
- **Unzip** - Archive utility
- **curl** - Data transfer tool
- **ca-certificates** - SSL certificates
- **apt-transport-https** - HTTPS support for APT
- **gnupg-agent** - GPG agent
- **software-properties-common** - Software repository management

### Containerization
- **Docker CE** - Container platform
- **Docker CE CLI** - Docker command-line interface
- **containerd.io** - Container runtime

### Cloud Tools
- **AWS Vault** (v7.2.0) - Secure AWS credentials storage

### Web Browsers
- **Brave Browser** - Privacy-focused web browser

## Prerequisites

- Ubuntu system (configured for ARM64 architecture in current setup)
- Sudo privileges
- Internet connection

## Installation

### 1. Install Ansible

First, install Ansible on your Ubuntu system:

```bash
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
```

### 2. Clone the Repository

```bash
git clone <repository-url>
cd ubuntu-automation
```

### 3. Run the Playbook

Execute the main playbook to install all packages:

```bash
ansible-playbook ansible.yaml
```

For local installation, you can use:

```bash
ansible-playbook -i "localhost," -c local ansible.yaml
```

## Project Structure

```
ubuntu-automation/
├── ansible.yaml      # Main playbook that orchestrates all installations
├── packages.yaml     # Core development packages and tools
├── brave.yaml        # Brave browser installation
└── README.md         # This file
```

## Configuration

### Customizing Packages

To add or remove packages, edit the `packages.yaml` file:

```yaml
vars:
  packages:
    - package-name
    # Add more packages here
```

### Architecture Support

The current configuration is set up for ARM64 architecture. To use on x86_64 systems, update the Docker repository and AWS Vault download URLs in `packages.yaml`:

- Change `arch=arm64` to `arch=amd64` in the Docker repository
- Change `aws-vault-linux-arm64` to `aws-vault-linux-amd64` in the AWS Vault download URL

## Usage

### Run All Installations
```bash
ansible-playbook ansible.yaml
```

### Run Specific Playbook
```bash
# Install only packages
ansible-playbook packages.yaml

# Install only Brave browser
ansible-playbook brave.yaml
```

### Check Mode (Dry Run)
```bash
ansible-playbook ansible.yaml --check
```

### Verbose Output
```bash
ansible-playbook ansible.yaml -v
```

## Post-Installation

After running the playbook:

1. **Docker**: Add your user to the docker group to run Docker without sudo:
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and back in for changes to take effect.

2. **Zsh**: Change your default shell to Zsh:
   ```bash
   chsh -s $(which zsh)
   ```

3. **AWS Vault**: Configure your AWS credentials:
   ```bash
   aws-vault add <profile-name>
   ```

## Troubleshooting

### Ansible Connection Issues
If you encounter connection issues, ensure you're running with the correct inventory:
```bash
ansible-playbook -i "localhost," -c local ansible.yaml
```

### Package Installation Failures
- Ensure your system is up to date: `sudo apt update && sudo apt upgrade`
- Check your internet connection
- Verify you have sudo privileges

### Docker Installation Issues
- Ensure you're using the correct architecture (ARM64 vs AMD64)
- Check Docker installation: `docker --version`

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Built with [Ansible](https://www.ansible.com/)
- Uses [Oh-My-Zsh](https://ohmyz.sh/) for shell configuration
- Includes [AWS Vault](https://github.com/99designs/aws-vault) for secure credential management

## Support

For issues, questions, or contributions, please open an issue in the repository.
