# Metasploitable3 Build Guide (VMware)

This guide is for users who do not use VirtualBox and want to build Metasploitable3 with VMware.

## 1. Requirements

Make sure the following components are installed:

- Packer (>= 1.6.0)
- Vagrant (>= 1.9.0)
- VMware Workstation or VMware Fusion
- Packer plugin `github.com/hashicorp/vmware`
- Packer plugin `github.com/hashicorp/vagrant`
- Vagrant plugin `vagrant-vmware-desktop`
- Vagrant plugin `vagrant-reload`

Quick checks:

```bash
packer -v
vagrant -v
vagrant plugin list | grep -E "vagrant-vmware|vagrant-reload"
packer plugins installed
```

If plugins are missing:

```bash
vagrant plugin install vagrant-vmware-desktop
vagrant plugin install vagrant-reload
packer plugins install github.com/hashicorp/vmware
packer plugins install github.com/hashicorp/vagrant
```

Notes:

- `vagrant-vmware-desktop` is a commercial plugin from HashiCorp.
- You may also need VMware Utility if Vagrant reports it as missing.
- `vagrant-vmware-utility` does not replace Packer plugins. They are separate plugin systems.

## 2. Option 1: Automatic Build via Script

Run the build script:

```bash
./build.sh windows2008
```

The script automatically detects the VMware provider when `vagrant-vmware-desktop` is available and builds using the `vmware` provider.

After the build completes, start the VM:

```bash
vagrant up win2k8 --provider=vmware_desktop
```

## 3. Option 2: Manual Build (Recommended for Debugging)

Build the image with the VMware provider:

```bash
packer build --only=vmware-iso ./packer/templates/windows_2008_r2.json
```

Add the box to Vagrant:

```bash
vagrant box add packer/builds/windows_2008_r2_vmware_0.1.0.box --name rapid7/metasploitable3-win2k8
```

Start the VM:

```bash
vagrant up win2k8 --provider=vmware_desktop
```

## 4. Common Issues

1. `No virtual machine providers found, aborting`

- Cause: Vagrant does not have a valid VMware provider plugin.
- Fix: install `vagrant-vmware-desktop`, then run `vagrant plugin list` again.

2. `VirtualBox is not installed` appears in logs

- This is only a warning when the script cannot find VirtualBox.
- If VMware is detected, the build can still proceed normally with VMware.

3. Vagrant reports VMware Utility errors

- Install VMware Utility as instructed by the `vagrant-vmware-desktop` documentation.
- Then retry `vagrant up win2k8 --provider=vmware_desktop`.

4. `The builder vmware-iso is unknown by Packer`

- Cause: VMware plugin is not installed for Packer.
- Fix: `packer plugins install github.com/hashicorp/vmware`.

5. `The post-processor vagrant is unknown by Packer`

- Cause: Vagrant post-processor plugin is not installed for Packer.
- Fix: `packer plugins install github.com/hashicorp/vagrant`.

6. `vmrun ... -T player snapshot ... Error: The operation is not supported`

- Common on VMware Workstation 25 when the Vagrant plugin uses `player` host type.
- Reliable workaround: disable linked clones for `vmware_desktop` in `Vagrantfile`.

```ruby
win2k8.vm.provider "vmware_desktop" do |v|
	v.linked_clone = false
	v.vmx["memsize"] = "4096"
	v.vmx["numvcpus"] = "2"
end
```

- Then run again:

```bash
vagrant destroy -f win2k8
vagrant up win2k8 --provider=vmware_desktop
```

7. Vagrant reports `timeout waiting to boot` but the VM window is already running

- In this case, you can still use the VM manually with VMware Workstation.
- List currently running VMs:

```bash
vmrun list
```

- Copy the `.vmx` path from `vmrun list` output.
- Open VMware Workstation -> Open a Virtual Machine -> select that `.vmx` file.

Example path:

```text
/home/andy/hcmus/anm/metasploitable3-workspace/metasploitable3/.vagrant/machines/win2k8/vmware_desktop/3fe140ae-c581-4666-a9e2-b4ecf0c77e30/metasploitable3-win2k8.vmx
```

## 5. Verify After Build

```bash
vagrant status
vagrant ssh win2k8
```

If the VM is stable and accessible, you can continue your Metasploitable3 testing workflow.
