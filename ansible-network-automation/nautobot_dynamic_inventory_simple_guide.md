# Simple Guide: Nautobot Dynamic Inventory with Ansible

## What does this do?

Instead of manually listing your network devices in an Ansible inventory file, Ansible gets the device list directly from Nautobot.

You will create two files:

```text
project/
├── nautobot_inventory.yml
└── export_inventory.yml
```

## Step 1: Install the requirements

Run these commands on your Ansible control node:

```bash
ansible-galaxy collection install networktocode.nautobot
python -m pip install pynautobot
```

## Step 2: Set your Nautobot API token

Linux/macOS:

```bash
export NAUTOBOT_TOKEN="your-nautobot-api-token"
```

Windows PowerShell:

```powershell
$env:NAUTOBOT_TOKEN = "your-nautobot-api-token"
```

Keep your real token private.

## Step 3: Create the dynamic inventory file

Create a file named `nautobot_inventory.yml`:

```yaml
---
plugin: networktocode.nautobot.inventory

api_endpoint: "https://demo.nautobot.com"
token: "{{ lookup('env', 'NAUTOBOT_TOKEN') }}"
validate_certs: false

compose:
  nautobot_status: status.display
  nautobot_role: role.display
  nautobot_location: location.display
```

This file tells Ansible how to connect to Nautobot and retrieve devices.

The `compose` section creates three variables for each device:

- `nautobot_status`
- `nautobot_role`
- `nautobot_location`

## Step 4: Test the inventory

Run:

```bash
ansible-inventory -i nautobot_inventory.yml --list
```

Ansible should display the devices retrieved from Nautobot.

If it fails, check your API token, Nautobot URL, and installed collection.

## Step 5: Create the CSV export playbook

Create a file named `export_inventory.yml`:

```yaml
---
- name: Export Nautobot inventory to CSV
  hosts: all
  gather_facts: false

  tasks:
    - name: Create CSV file
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/nautobot_device_inventory.csv"
        content: |
          Device,Status,Role,Location
          {% for device in ansible_play_hosts_all %}
          {{ device }},{{ hostvars[device].nautobot_status | default('') }},{{ hostvars[device].nautobot_role | default('') }},{{ hostvars[device].nautobot_location | default('') }}
          {% endfor %}
      delegate_to: localhost
      run_once: true
```

This playbook:

- Uses `hosts: all` to include devices found by Nautobot.
- Uses `hostvars` to read each device's information.
- Creates the CSV file on your Ansible control node.

## Step 6: Run the playbook

Run:

```bash
ansible-playbook -i nautobot_inventory.yml export_inventory.yml
```

Ansible creates:

```text
nautobot_device_inventory.csv
```

Example CSV output:

```csv
Device,Status,Role,Location
Router-01,Active,Router,Manila
Switch-01,Active,Switch,Makati
Firewall-01,Active,Firewall,Cebu
```

The values above are examples only.

## How it works

1. Ansible connects to Nautobot using the inventory plugin.
2. Nautobot returns the device inventory.
3. Ansible creates inventory hosts and their variables.
4. The playbook reads those variables.
5. Ansible exports the information to CSV.

## Useful commands

```bash
# Display devices from Nautobot
ansible-inventory -i nautobot_inventory.yml --list

# Display inventory groups
ansible-inventory -i nautobot_inventory.yml --graph

# Export devices to CSV
ansible-playbook -i nautobot_inventory.yml export_inventory.yml
```

**Remember:** `nautobot_inventory.yml` retrieves the devices. `export_inventory.yml` uses those devices to create the CSV file.

For production, set `validate_certs: true` and make sure your Nautobot certificate is trusted. The exact plugin options and field paths can depend on your installed collection and Nautobot version.
