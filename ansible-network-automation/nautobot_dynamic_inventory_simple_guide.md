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

## Step 2: Create the dynamic inventory file

Create a file named `nautobot_inventory.yml`:

```yaml
---
plugin: networktocode.nautobot.inventory

api_endpoint: "https://demo.nautobot.com"
token: "YOUR_NAUTOBOT_API_TOKEN"
validate_certs: false

compose:
  nautobot_status: status.display
  nautobot_role: role.display
  nautobot_location: location.display
```

**Important:** Replace `YOUR_NAUTOBOT_API_TOKEN` with your actual Nautobot API token.

In this example, we are hardcoding the API token directly into the YAML file instead of using an environment variable.

The `compose` section creates three variables for each device:

- `nautobot_status` – Device status.
- `nautobot_role` – Device role.
- `nautobot_location` – Device location.

## Step 3: Test the dynamic inventory

Run the following command:

```bash
ansible-inventory -i nautobot_inventory.yml --list
```

Ansible should display the devices retrieved directly from Nautobot.

If it fails, check the following:

- Nautobot API URL.
- API token.
- Installed Ansible collection.
- Python dependencies.

You can also display the inventory groups:

```bash
ansible-inventory -i nautobot_inventory.yml --graph
```

## Step 4: Create the CSV export playbook

Create another file named `export_inventory.yml`:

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

### How does this playbook work?

- `hosts: all` – Includes all devices retrieved from Nautobot.
- `gather_facts: false` – Prevents Ansible from gathering facts from network devices.
- `ansible.builtin.copy` – Creates the CSV file.
- `playbook_dir` – Saves the CSV file in the same directory as the playbook.
- `hostvars` – Retrieves the variables associated with each device.
- `delegate_to: localhost` – Creates the CSV file on your Ansible control node.
- `run_once: true` – Ensures the CSV file is created only once.

## Step 5: Run the CSV export playbook

Execute the following command:

```bash
ansible-playbook -i nautobot_inventory.yml export_inventory.yml
```

Ansible will retrieve the devices from Nautobot and export their information into a CSV file.

The generated file will be:

```text
nautobot_device_inventory.csv
```

## Step 6: Check the CSV output

Open the generated CSV file.

Example output:

```csv
Device,Status,Role,Location
Router-01,Active,Router,Manila
Switch-01,Active,Switch,Makati
Firewall-01,Active,Firewall,Cebu
```

*The device names and values above are examples only.*

You can open this CSV file using Microsoft Excel or any spreadsheet application.

## How everything works

1. Ansible connects to Nautobot using the API token.
2. Nautobot returns the device inventory.
3. Ansible creates inventory hosts and their associated variables.
4. The playbook reads the device information using `hostvars`.
5. Ansible generates a CSV file containing the device information.

## Useful commands

**Display devices from Nautobot:**

```bash
ansible-inventory -i nautobot_inventory.yml --list
```

**Display inventory groups:**

```bash
ansible-inventory -i nautobot_inventory.yml --graph
```

**Export devices to CSV:**

```bash
ansible-playbook -i nautobot_inventory.yml export_inventory.yml
```

## Final project structure

After running the playbook, your project directory should look like this:

```text
project/
├── nautobot_inventory.yml
├── export_inventory.yml
└── nautobot_device_inventory.csv
```

## Important reminders

- `nautobot_inventory.yml` connects to Nautobot and retrieves the devices.
- `export_inventory.yml` processes the retrieved devices and exports their information to CSV.
- The API token is hardcoded for demonstration purposes.
- Avoid uploading your real API token to GitHub or sharing it publicly.
- For production environments, consider using Ansible Vault to protect credentials.
- For production, set `validate_certs: true` and ensure the Nautobot certificate is trusted.

**That's it!** You now have an Ansible dynamic inventory that retrieves network devices from Nautobot and automatically exports their information into a CSV file.
