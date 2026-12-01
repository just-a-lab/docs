# Runbook: KVM host setup

Prepare a desktop PC as the Just-a-Lab virtualization host, keeping Windows in dual boot.

**Host used:** 16 threads, 32 GB RAM, ~300 GB partition for Linux.

## 1. Make room for Linux

1. In Windows, check BitLocker is off or have the recovery key at hand.
2. *Disk Management* → *Shrink Volume* → free ~300 GB. Keep at least 15-20 % free on the Windows partition.

## 2. Install Ubuntu Desktop LTS

1. Write the ISO to a USB drive (e.g. Rufus).
2. Boot from USB (motherboard boot menu key) and choose **Install alongside Windows**, or a single `ext4` partition mounted on `/`.
3. Do **not** format the existing EFI partition: Windows and Ubuntu share it.
4. Check GRUB lists both systems and set the boot order in the BIOS.

## 3. Enable hardware virtualization

In the BIOS/UEFI, enable **Intel Virtualization Technology (VT-x)** or **SVM Mode** (AMD). The menu location depends on the motherboard, usually under *Advanced* / *CPU Features*.

## 4. Install KVM and libvirt

```bash
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virt-manager cpu-checker
sudo usermod -aG libvirt,kvm $USER
# log out and back in (or reboot) so the new groups apply
kvm-ok
virsh list --all
```

`kvm-ok` must report *KVM acceleration can be used*, and `virsh` must work without `sudo`.

Allow QEMU to read the lab disks under AppArmor. Without this, VMs whose disks are overlays on a shared base image fail to start with *Permission denied* (see [troubleshooting](../troubleshooting.md)):

```bash
sudo mkdir -p /etc/apparmor.d/local/abstractions
echo '/var/lib/libvirt/images/** rwk,' | sudo tee -a /etc/apparmor.d/local/abstractions/libvirt-qemu
sudo systemctl reload apparmor
sudo systemctl restart libvirtd
```

## 5. Git and GitHub

```bash
sudo apt install -y git gh
git config --global user.name "YOUR_NAME"
git config --global user.email "ID+USERNAME@users.noreply.github.com"
git config --global init.defaultBranch main
gh auth login          # GitHub.com -> SSH -> generate key -> browser login
ssh -T git@github.com  # answer "yes" in full the first time
```

Use the GitHub **noreply** email and enable *Keep my email addresses private* and *Block command line pushes that expose my email* in GitHub settings.

## 6. Editor

Install VS Code from Microsoft's apt repository (or `sudo snap install code --classic`) and the recommended extensions listed in each repo's `.vscode/extensions.json`. To use it for commits and merge conflicts:

```bash
git config --global core.editor "code --wait"
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
```

## 7. Remote access with Tailscale

The home connection is behind CGNAT, so ports cannot be forwarded. Tailscale gives every personal device a private address on the same network.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up      # opens a login link
tailscale status
```

## 8. Tooling for the infra repo

```bash
sudo snap install --classic opentofu
sudo apt install -y genisoimage                         # mkisofs, for cloud-init disks
sudo apt install -y ansible                             # node configuration
ssh-keygen -t ed25519 -f ~/.ssh/justalab_ed25519 -N ""  # key used only for lab VMs
```

Next: provision and configure the VMs following the [infra README](https://github.com/just-a-lab/infra#usage):

```bash
cd infra/tofu && tofu init && tofu apply
cd ../ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/ping.yml
ansible-playbook playbooks/site.yml
```
