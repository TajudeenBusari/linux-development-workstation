# Ubuntu Configuration and Essential Development Tools

This guide describes the initial configuration of Ubuntu after a successful Windows 11 dual-boot installation. The setup was performed on Ubuntu 26.04.1 LTS.

## 1. Update the operating system

Open the terminal with `Ctrl + Alt + T`.

```bash
sudo apt update
sudo apt upgrade -y
```

Restart after updates if required:

```bash
sudo reboot
```

## 2. Verify the system

```bash
lsb_release -a
uname -r
free -h
df -h /
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
```

These commands display the Ubuntu version, kernel, memory, available storage and disk partitions respectively.

## 3. Install essential development tools

```bash
sudo apt install -y \
  git curl wget unzip zip build-essential \
  ca-certificates gnupg lsb-release software-properties-common \
  apt-transport-https jq htop tree vim nano openssh-client \
  net-tools dnsutils python3 python3-pip python3-venv
```

If a package is unavailable on your Ubuntu release, check its availability with `apt search <package-name>` before retrying.

| Tools | Purpose |
| --- | --- |
| Git, OpenSSH | Version control and SSH authentication |
| curl, wget, jq | HTTP requests, downloads and JSON processing |
| build-essential | Compilers and build utilities |
| zip, unzip | Archive management |
| ca-certificates, gnupg | Certificates and cryptographic verification |
| htop, tree | Resource monitoring and directory visualization |
| vim, nano | Terminal text editing |
| net-tools, dnsutils | Network troubleshooting |
| python3, python3-pip, python3-venv | Python development and virtual environments |

Verify the installed tools:

```bash
git --version
curl --version
wget --version
gcc --version
python3 --version
pip3 --version
jq --version
```

Use Python virtual environments for project dependencies rather than installing packages into the system Python environment.

## 4. Configure terminal font size

Use `Ctrl + Shift + +` to increase the font size, `Ctrl + -` to decrease it, and `Ctrl + 0` to reset it, where supported by your terminal application.

For a permanent change, open the terminal preferences and locate the font settings. A monospace font at 16–18 pt is a useful starting point. Menu names and shortcuts may vary by terminal application.

## 5. Create a development workspace

```bash
mkdir -p ~/development/{java,dotnet,python,devops,microservices}
tree ~/development
```

This directory layout is optional and can be adapted to your projects.

## 6. Next steps

Continue with [Git and GitHub configuration](../03-git-and-github/README.md).

The system update was confirmed complete during the setup. The commands above also provide verification steps for the installed tools and system configuration; individual command outputs were not recorded.
