# Troubleshooting

Problems found while building the lab, newest first. Each entry: symptom, cause, fix.

## Ansible deprecation warning: `INJECT_FACTS_AS_VARS`

- **Symptom:** `ansible-playbook` prints *INJECT_FACTS_AS_VARS default to `True` is deprecated ... will be removed from ansible-core version 2.24*, pointing at a task that uses `ansible_swaptotal_mb`.
- **Cause:** facts read as top-level variables (`ansible_<fact>`) will stop being injected in ansible-core 2.24.
- **Fix:** read facts through the `ansible_facts` dictionary, without the `ansible_` prefix: `ansible_facts['swaptotal_mb']`. A similar warning about `to_native` comes from inside the `ansible.posix` collection, not from this code; it goes away when the collection is updated (`ansible-galaxy collection install ansible.posix --upgrade`).

## Re-running `tofu apply` fails: "domain 'k3s-...' already exists"

- **Symptom:** after a failed apply (for example the AppArmor error below), the next `tofu apply` fails with `operation failed: domain 'k3s-cp-1' already exists with uuid ...`.
- **Cause:** libvirt defined the VMs but they failed to start, so the provider returned an error before saving them in the OpenTofu state. The VMs exist in libvirt (shut off) but OpenTofu does not know about them.
- **Fix:** remove the half-created definitions (disks are managed by OpenTofu and are not touched) and apply again:

  ```bash
  for vm in k3s-cp-1 k3s-w-1 k3s-w-2; do virsh undefine "$vm"; done
  tofu apply
  ```

## `tofu apply` fails: "Could not open '...-base.qcow2': Permission denied"

- **Symptom:** OpenTofu creates the pool, network and volumes, but every `libvirt_domain` fails with `qemu-system-x86_64: ... Could not open '/var/lib/libvirt/images/justalab/ubuntu-noble-base.qcow2': Permission denied`.
- **Cause:** AppArmor confines each QEMU process to the files libvirt lists for that VM. Node disks are qcow2 overlays on a shared base image, and the backing file is not added to the VM's AppArmor profile, so QEMU is denied access to it.
- **Fix:** allow QEMU to use the libvirt images directory in the local AppArmor abstraction, keeping AppArmor enabled. The `local/abstractions` directory may not exist yet:

  ```bash
  sudo mkdir -p /etc/apparmor.d/local/abstractions
  echo '/var/lib/libvirt/images/** rwk,' | sudo tee -a /etc/apparmor.d/local/abstractions/libvirt-qemu
  sudo systemctl daemon-reload
  sudo systemctl reload apparmor
  sudo systemctl restart libvirtd
  tofu apply
  ```

- **Last resort (not recommended):** set `security_driver = "none"` in `/etc/libvirt/qemu.conf` and restart `libvirtd`. This disables AppArmor confinement for all VMs.

## `ssh -T git@github.com` fails with "Host key verification failed"

- **Symptom:** after answering `y` to *Are you sure you want to continue connecting*, SSH asks again and then fails.
- **Cause:** OpenSSH only accepts the full word `yes`.
- **Fix:** run it again and type `yes`. Before accepting, compare the fingerprint with [GitHub's published SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

## "Authorize" button disabled when logging in with `gh auth login`

- **Symptom:** the green *Authorize* button on GitHub stays greyed out.
- **Cause:** GitHub disables it for a few seconds and while the window is not focused, as protection against clickjacking.
- **Fix:** wait a few seconds, click on the page and scroll so the button is fully visible. If the device code expired, run `gh auth login` again.

## `virsh` fails with a permission error on the libvirt socket

- **Symptom:** `virsh list` returns *Permission denied* on `/var/run/libvirt/libvirt-sock` right after installing libvirt.
- **Cause:** the user was added to the `libvirt` and `kvm` groups, but group membership only applies to new login sessions.
- **Fix:** log out and back in, or reboot. Check with `groups` that `libvirt` is listed.

## `apt install qemu-kvm` finds no installation candidate

- **Symptom:** *Package 'qemu-kvm' has no installation candidate* on a recent Ubuntu release.
- **Cause:** `qemu-kvm` was a transitional package and is no longer shipped.
- **Fix:** install `qemu-system-x86` instead (KVM support is built in).
