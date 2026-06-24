# ansible-italc

Ansible playbook to install and configure [iTalc](https://github.com/iTALC/italc) (a classroom management tool for teachers).

iTalc capabilities:
- Remote desktop (VNC, RDP)
- Share teacher's desktop (demos)
- Lock student computers
- Send text messages
- Power on/off remote computers

## Quickstart

1. Generate SSH keys:
```bash
ssh-keygen -t dsa -f files/dsa_keys/italc_dsa_key
```

2. Configure inventory:
```bash
cp inventory.ini.example inventory.ini
# Edit inventory.ini with your master and client IP addresses
```

3. Run the playbook:
```bash
ansible-playbook -i inventory.ini site.yml
```

## Usage

Target specific host groups:
```bash
ansible-playbook -i inventory.ini site.yml -l master
ansible-playbook -i inventory.ini site.yml -l clients
```

Filter by tags:
```bash
# Setup user SSH keys and passwordless sudo
ansible-playbook -i inventory.ini site.yml --tags setup

# Install packages only
ansible-playbook -i inventory.ini site.yml --tags package

# Update SSH keys only
ansible-playbook -i inventory.ini site.yml --tags ssh

# Run service-related tasks
ansible-playbook -i inventory.ini site.yml --tags service
```

## Testing

Use `uv` for Python dependencies and `molecule` for testing:

```bash
uv sync
source .venv/bin/activate
yamllint .
ansible-lint
molecule test
```

### Vagrant Lab

Build a master and client VM to test the playbook locally:

```bash
vagrant up
```

To re-provision after making changes:
```bash
vagrant reload --provision
```

To SSH into the VMs:
```bash
eval $(ssh-agent)
ssh-add

ssh master-vm.dev
ssh client-vm.dev
```

Run ansible against Vagrant:
```bash
ansible-playbook -i vagrant.ini site.yml
```
