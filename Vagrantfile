# -*- mode: ruby -*-
# vi: set ft=ruby :

# Load environment-specific configuration
require 'yaml'
require 'erb'

# Configuration defaults
CONFIG = {
  hostname:     ENV['VM_HOSTNAME'] || 'infraadmin',
  box:          ENV['VM_BOX'] || 'manrala/ubuntu-26.04',
  box_version:  ENV['VM_BOX_VERSION'] || '1.0.0',
  memory:       ENV['VM_MEMORY'] || 4096,
  cpus:         ENV['VM_CPUS'] || 2,
  use_dhcp:     ENV['USE_DHCP'] || false,
}

# Load custom config from vagrant.yml if it exists
vagrant_yml = File.join(File.dirname(__FILE__), 'vagrant.yml')
if File.exist?(vagrant_yml)
  custom_config = YAML.load(ERB.new(File.read(vagrant_yml)).result)
  if custom_config.is_a?(Hash)
    # Normalize keys to symbols so YAML string keys merge correctly
    CONFIG.merge!(custom_config.transform_keys(&:to_sym))
  end
end

# The machine name drives the SSH config "Host <name>" entry,
# so we derive it from the hostname setting.
VM_NAME = CONFIG[:hostname].to_s

Vagrant.configure("2") do |config|
  config.vm.define VM_NAME do |vm|

  # ============================================================================
  # VM CONFIGURATION
  # ============================================================================
  
  vm.vm.box = CONFIG[:box]
  vm.vm.box_version = CONFIG[:box_version]
  vm.vm.hostname = CONFIG[:hostname]

  # ============================================================================
  # PROVIDER: Parallels (macOS) - Primary
  # ============================================================================
  
  vm.vm.provider "parallels" do |prl|
    prl.memory = CONFIG[:memory]
    prl.cpus = CONFIG[:cpus]
    
    # Performance and compatibility options
    prl.linked_clone = true  # Faster startup using linked clones
    prl.update_guest_tools = true
  end


  # ============================================================================
  # NETWORK CONFIGURATION
  # ============================================================================
  
  # Private network with DHCP or static IP
  if CONFIG[:use_dhcp]
    vm.vm.network "private_network", type: "dhcp"
  else
    vm.vm.network "private_network", ip: ENV['VM_IP'] || CONFIG[:ip] || "192.168.56.10"
  end

  # ============================================================================
  # SSH & SECURITY CONFIGURATION
  # ============================================================================
  
  # Use SSH with key-based authentication
  vm.ssh.forward_agent = true
  vm.ssh.insert_key = true
  
  # Keep alive for long-running operations
  vm.ssh.keep_alive = true
  
  # ============================================================================
  # SYNCED FOLDERS CONFIGURATION
  # ============================================================================
  
  # Share the host project folder to /vagrant inside the VM
  # Uses rsync to avoid FUSE permission issues with prl_fs on newer kernels
  vm.vm.synced_folder ".", "/vagrant",
    type: "rsync",
    rsync__exclude: [".git/", ".vagrant/", ".DS_Store"],
    rsync__auto: true,
    disabled: false

  # ============================================================================
  # PROVISIONING
  # ============================================================================
  
  # Shell provisioning - Update system packages
  vm.vm.provision "shell", inline: <<-SHELL
    set -e
    
    # Update package manager
    apt-get update
    apt-get upgrade -y
    
    # Install essential packages
    apt-get install -y \
      curl \
      wget \
      git \
      build-essential \
      openssh-server \
      python3-pip
    
    # Security: Configure SSH
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
    systemctl restart ssh || service ssh restart
    
    # Set proper permissions on home directory
    chmod 700 /home/vagrant/.ssh
    chmod 600 /home/vagrant/.ssh/authorized_keys
    
    echo "✓ Provisioning complete"
  SHELL

  # ============================================================================
  # VM BOOT OPTIONS
  # ============================================================================
  
  vm.vm.boot_timeout = 300
  vm.vm.graceful_halt_timeout = 60

  end # vm.define

  # ============================================================================
  # VAGRANT CONFIGURATION
  # ============================================================================
  
  config.vagrant.plugins = ["vagrant-parallels"]

end
