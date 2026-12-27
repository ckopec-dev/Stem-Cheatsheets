# Vagrant on Linux Cheatsheet

Quick reference for installing and running Vagrant

## Install

Vagrant uses VirtualBox to run VMs by default, so install VirtualBox as well.

```bash
# Ubuntu / Debian (HashiCorp repo)
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo $VERSION_CODENAME) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant

# Fedora (HashiCorp repo)
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf install vagrant

vagrant --version
```

On Fedora 40 and older, use `dnf config-manager --add-repo <url>` instead.

## Quick start

```bash
mkdir myvm && cd myvm
vagrant init bento/ubuntu-24.04   # create Vagrantfile
vagrant up                        # download box and boot
vagrant ssh                       # log in
exit                              # log out
vagrant destroy -f                # delete the VM
```

## VM lifecycle

| Command | What it does |
| --- | --- |
| `vagrant up` | Create or start the VM |
| `vagrant halt` | Shut down (`-f` to force) |
| `vagrant reload` | Restart and apply Vagrantfile changes |
| `vagrant reload --provision` | Restart and rerun provisioners |
| `vagrant suspend` / `resume` | Save state to disk / restore it |
| `vagrant destroy` | Delete the VM |
| `vagrant status` | State of VMs in this project |
| `vagrant global-status --prune` | All VMs on the host, clearing stale entries |

## Access and files

| Command | What it does |
| --- | --- |
| `vagrant ssh [name]` | Open a shell in the VM |
| `vagrant ssh -c "uptime"` | Run one command |
| `vagrant ssh-config` | Print SSH settings for `~/.ssh/config` |
| `vagrant port` | Show forwarded ports |
| `vagrant upload src dest` | Copy a file into the VM |
| `vagrant rsync` / `rsync-auto` | Sync rsync folders once / on change |

The project directory is usually shared into the VM at `/vagrant`.

## Boxes

```bash
vagrant box add bento/debian-12
vagrant box list
vagrant box outdated
vagrant box update
vagrant box prune                 # remove old versions
vagrant box remove bento/debian-12
```

## Snapshots

```bash
vagrant snapshot save clean
vagrant snapshot list
vagrant snapshot restore clean
vagrant snapshot delete clean
```

## Vagrantfile basics

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "devbox"

  config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"
  config.vm.network "private_network", ip: "192.168.56.10"

  config.vm.synced_folder "./app", "/srv/app"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y nginx
  SHELL
end
```

Run `vagrant validate` to check syntax and `vagrant provision` to rerun provisioners.

## Multiple machines

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"

  { "web" => "192.168.56.11", "db" => "192.168.56.12" }.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip
    end
  end
end
```

Then use `vagrant up web` or `vagrant ssh db`.

## Plugins

```bash
vagrant plugin list
vagrant plugin install <name>
vagrant plugin update
vagrant plugin repair
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Need more detail | `vagrant up --debug 2>&1 \| tee vagrant.log` |
| VirtualBox kernel driver not loaded | `sudo /sbin/vboxconfig`; Secure Boot may require signing the modules |
| Private network IP rejected (VirtualBox) | Use `192.168.56.0/21`, or allow other ranges in `/etc/vbox/networks.conf` |
| Port already in use | Change `host:` or add `auto_correct: true` |
| Virtualization unavailable | Enable VT-x / AMD-V in BIOS; check `egrep -c '(vmx\|svm)' /proc/cpuinfo` is above 0 |
