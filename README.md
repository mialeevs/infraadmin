# InfraAdmin Vagrant Setup

A modern, secure, and customizable Vagrant configuration optimized for **Parallels Desktop on macOS**.

## 🎯 Features

- **Parallels Desktop Support** - Primary (and only) provider
- **Environment-Based Configuration** - Customize via `vagrant.yml` or environment variables
- **Security Hardened** - SSH key-based auth, disabled password authentication
- **Modern Vagrant Practices** - Linked clones for faster startup, guest tools auto-update
- **Resource Flexible** - Easy CPU/memory configuration via `vagrant.yml`
- **Provisioning Ready** - Automated system setup and security hardening

## 📋 Prerequisites

### macOS with Parallels Desktop
```bash
# Install Vagrant
brew install vagrant

# Install Parallels plugin for Vagrant (required)
vagrant plugin install vagrant-parallels
```

## 🚀 Quick Start

### 1. Customize Configuration (Optional)
Edit `vagrant.yml` to adjust VM settings without touching the Vagrantfile:

```yaml
memory: 8192        # Increase RAM for heavy workloads
cpus: 4             # More CPU cores
hostname: my-admin  # Custom hostname
```

Or use environment variables:
```bash
export VM_MEMORY="8192"
export VM_CPUS="4"
vagrant up
```

### 2. Start the VM
```bash
# Bring up the VM
vagrant up

# Or explicitly specify provider
vagrant up --provider=parallels
```

## 📝 Configuration Methods

### Priority Order (highest to lowest):
1. **Environment Variables** - `export VM_MEMORY="8192"`
2. **vagrant.yml** - YAML configuration file
3. **Defaults** - Hardcoded in Vagrantfile

### Available Settings

| Setting | Env Variable | Default | Description |
|---|---|---|---|
| `hostname` | `VM_HOSTNAME` | `infraadmin` | VM hostname and SSH config host entry |
| `box` | `VM_BOX` | `manrala/ubuntu-26.04` | Vagrant base box |
| `box_version` | `VM_BOX_VERSION` | `1.0.0` | Box version |
| `memory` | `VM_MEMORY` | `4096` | RAM in MB |
| `cpus` | `VM_CPUS` | `2` | CPU cores |
| `use_dhcp` | `USE_DHCP` | `false` | Use DHCP instead of static IP |
| `ip` | `VM_IP` | `192.168.56.10` | Static IP address (when `use_dhcp: false`) |

### Example: vagrant.yml
```yaml
hostname: infraadmin
box: manrala/ubuntu-26.04
box_version: '1.0.0'
memory: 4096
cpus: 2
provider: parallels
use_dhcp: false
# ip: 192.168.56.10   # Uncomment to set a custom static IP
```

### Example: Environment Variables
```bash
export VM_HOSTNAME="infraadmin-dev"
export VM_MEMORY="8192"
export VM_CPUS="4"
export USE_DHCP="true"
vagrant up
```

## 🔐 Security Features

- ✅ **SSH Key-Based Authentication** - No password logins
- ✅ **Disabled Password Auth** - SSH configured with `PasswordAuthentication no`
- ✅ **Proper File Permissions** - SSH directory and authorized_keys hardened
- ✅ **SSH Agent Forwarding** - Enabled for seamless key use inside the VM
- ✅ **Automatic Updates** - Security patches applied during provisioning

## 💾 Network Configuration

### Static IP (Default)
The VM uses a private network with a static IP by default:
```bash
# Default static IP
192.168.56.10

# Customize via environment variable
export VM_IP="192.168.56.20"
vagrant up

# Or in vagrant.yml
# ip: 192.168.56.20
```

### DHCP
```bash
export USE_DHCP="true"
vagrant up
```

## 📁 Synced Folders

The host project directory is shared to `/vagrant` inside the VM using **rsync**. This is enabled by default.

```
Host: ./  →  VM: /vagrant
```

Rsync excludes: `.git/`, `.vagrant/`, `.DS_Store`

To re-sync files after making changes on the host:
```bash
vagrant rsync
```

Or enable auto-sync with:
```bash
vagrant rsync-auto
```

## 📦 Provisioning

The VM automatically:
- Updates all system packages (`apt-get update && upgrade`)
- Installs essential tools: `curl`, `wget`, `git`, `build-essential`, `openssh-server`, `python3-pip`
- Configures SSH (key-based auth only, password auth disabled)
- Sets proper permissions on `/home/vagrant/.ssh`

To re-run provisioning:
```bash
vagrant provision
```

## 🛠️ Common Commands

```bash
# Start the VM
vagrant up

# SSH into the VM
vagrant ssh

# Reload VM (apply Vagrantfile changes)
vagrant reload

# Provision the VM (run setup scripts)
vagrant provision

# Sync files to VM
vagrant rsync

# Stop the VM
vagrant halt

# Destroy and recreate
vagrant destroy
vagrant up

# Check VM status
vagrant status

# View SSH config
vagrant ssh-config
```

## ⚙️ Hardware Configuration

The defaults are set in `vagrant.yml` and can be overridden per-machine:

### Default
```yaml
memory: 4096    # 4GB RAM
cpus: 2         # 2 cores
```

### For Heavy Workloads
```yaml
memory: 8192    # 8GB RAM
cpus: 4         # 4 cores
```

## 🐛 Troubleshooting

### Plugin Not Found
```bash
# Install the required Parallels plugin
vagrant plugin install vagrant-parallels
```

### DHCP Issues
```bash
# Switch to static IP
export USE_DHCP="false"
vagrant reload
```

### SSH Connection Issues
```bash
# View full SSH config
vagrant ssh-config

# Add the VM's host key manually
ssh-keyscan -H 192.168.56.10 >> ~/.ssh/known_hosts
```

### Performance Issues
- Increase allocated resources in `vagrant.yml`
- Linked clones are enabled by default for faster startup

### Synced Folder Out of Date
```bash
vagrant rsync
```

## 📚 Additional Resources

- [Vagrant Documentation](https://www.vagrantup.com/docs)
- [Parallels Vagrant Plugin](https://github.com/Parallels/vagrant-parallels)
- [manrala/ubuntu-26.04 Box](https://app.vagrantup.com/manrala/boxes/ubuntu-26.04)

## 📄 File Structure

```
InfraAdmin/
├── Vagrantfile              # Main Vagrant configuration
├── vagrant.yml              # Custom VM configuration (override defaults here)
├── README.md                # This file
└── configs/
    └── hello.txt
```

---

**Happy Infrastructure Administration! 🚀**
