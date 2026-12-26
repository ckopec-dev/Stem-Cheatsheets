# Vagrant on Hyper-V Cheatsheet

## Host setup (elevated PowerShell)

Hyper-V needs Windows Pro, Enterprise, Education or Server.

```powershell
# Enable Hyper-V, then reboot (on Server: Install-WindowsFeature Hyper-V -IncludeManagementTools -Restart)
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

winget install Hashicorp.Vagrant

# Make Hyper-V the default provider (open a new shell afterwards)
[Environment]::SetEnvironmentVariable("VAGRANT_DEFAULT_PROVIDER","hyperv","User")
```

Run Vagrant from an elevated shell, or as a member of the **Hyper-V Administrators** group.

## Driving it from Linux

The Hyper-V provider manages the local machine only, so Vagrant has to run on the Windows host. From Linux, SSH into the host and run it there.

```powershell
# On Windows (elevated)
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd
```

```bash
# On Linux
ssh user@winhost
ssh -t user@winhost "cd /d C:\vms\dev && vagrant up"   # default cmd.exe shell
```

VS Code Remote-SSH works well for editing the Vagrantfile on the host.

## Starter Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"   # box must support hyperv
  config.vm.hostname = "dev01"
  config.vm.network "public_network", bridge: "Default Switch"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider "hyperv" do |h|
    h.vmname = "dev01"
    h.cpus = 2
    h.memory = 2048
    h.maxmemory = 4096          # enables dynamic memory
    h.linked_clone = true       # faster, less disk
    # h.enable_virtualization_extensions = true   # nested virtualization
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update && apt-get install -y git curl
  SHELL
end
```

## Daily commands

| Command | Does |
| --- | --- |
| `vagrant init <box>` | Create a Vagrantfile |
| `vagrant up --provider=hyperv` | Create or start the VM |
| `vagrant ssh` | Shell into the guest |
| `vagrant status` | State of this project's VMs |
| `vagrant global-status --prune` | All VMs on the host |
| `vagrant reload --provision` | Restart, apply config, provision |
| `vagrant provision` | Rerun provisioners |
| `vagrant halt` | Shut down |
| `vagrant suspend` / `resume` | Save and restore running state |
| `vagrant destroy -f` | Delete the VM |
| `vagrant ssh-config` | Show IP, port and key |
| `vagrant snapshot save <name>` | Take a snapshot |
| `vagrant snapshot restore <name>` | Roll back |
| `vagrant box list` / `update` / `prune` | Manage boxes |

## Networking

The Hyper-V provider ignores forwarded ports and static private IPs. The `bridge` option only picks which virtual switch to use.

- **Default Switch:** NAT with DHCP. The host can reach guests, other LAN machines can't directly, and addresses can change after a host reboot.
- **External switch:** guests get LAN addresses, so your Linux machine can reach them directly.

```powershell
Get-NetAdapter
New-VMSwitch -Name "External" -NetAdapterName "Ethernet" -AllowManagementOS $true
```

Then use `bridge: "External"`. Creating the switch briefly drops the host's network, including your SSH session.

## Synced folders

The starter file disables syncing to avoid credential prompts. To share files over SMB:

```ruby
config.vm.synced_folder ".", "/vagrant", type: "smb",
  smb_username: ENV["SMB_USER"], smb_password: ENV["SMB_PASS"]
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Permission error on any command | Use an elevated shell or join Hyper-V Administrators |
| Box has no hyperv provider | Choose a box that lists hyperv |
| Hangs waiting for an IP | Check the switch and DHCP; guest needs Hyper-V integration daemons |
| SMB mount fails | Check credentials (`DOMAIN\user` or email for Microsoft accounts) and port 445 |
| Need more detail | `vagrant up --debug` |
| Inspect outside Vagrant | `Get-VM`, `Get-VMNetworkAdapter -VMName dev01` |
