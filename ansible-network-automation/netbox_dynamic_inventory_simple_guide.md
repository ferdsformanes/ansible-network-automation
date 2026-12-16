# Simple Guide: NetBox Dynamic Inventory and CSV Export with Ansible

## What does this do?

Instead of manually listing your network devices in an Ansible inventory file, Ansible retrieves device information directly from NetBox using the NetBox Dynamic Inventory plugin.

In this guide, you will:

1. Configure Ansible to retrieve devices from NetBox using Dynamic Inventory.
2. Test the NetBox Dynamic Inventory.
3. Create an Ansible playbook to read the dynamically discovered devices.
4. Extract device attributes using Ansible `hostvars`.
5. Export the device inventory into a CSV file.

You will create two files:

```text
project/
├── netbox_inventory.yml
└── export_inventory.yml
```

## Step 1: Install the requirements

Run these commands on your Ansible control node.

Install the NetBox Ansible collection:

```bash
ansible-galaxy collection install netbox.netbox
```

Install the required Python library:

```bash
python -m pip install pynetbox
```

These dependencies allow Ansible to communicate with NetBox using its Dynamic Inventory plugin.

## Step 2: Create the NetBox Dynamic Inventory file

Create a file named `netbox_inventory.yml`:

```yaml
---
plugin: netbox.netbox.nb_inventory

api_endpoint: "https://demo.netbox.dev"
token: "YOUR_NETBOX_API_TOKEN"
validate_certs: false

compose:
  netbox_id: id
  netbox_status: status.label
  netbox_role: role.name
  netbox_site: site.name
  netbox_manufacturer: device_type.manufacturer.name
  netbox_device_type: device_type.model
  netbox_platform: platform.name
  netbox_rack: rack.name
  netbox_tenant: tenant.name
  netbox_serial: serial
```

**Important:** Replace `YOUR_NETBOX_API_TOKEN` with your actual NetBox API token.

In this example, we are hardcoding the API token directly into the YAML file for demonstration purposes.

### Understanding the configuration

| Parameter | Description |
|---|---|
| `plugin` | Specifies the NetBox Dynamic Inventory plugin. |
| `api_endpoint` | Defines the NetBox server URL. |
| `token` | Authenticates Ansible with NetBox. |
| `validate_certs` | Disables SSL certificate validation for this demonstration. |
| `compose` | Creates additional Ansible host variables from NetBox device attributes. |

The `compose` section creates ten additional variables for each discovered device:

| Variable | Description |
|---|---|
| `netbox_id` | NetBox device ID. |
| `netbox_status` | Device status. |
| `netbox_role` | Device role. |
| `netbox_site` | Device site. |
| `netbox_manufacturer` | Device manufacturer. |
| `netbox_device_type` | Device model. |
| `netbox_platform` | Device platform. |
| `netbox_rack` | Device rack. |
| `netbox_tenant` | Device tenant. |
| `netbox_serial` | Device serial number. |

These variables are associated with the inventory hosts retrieved from NetBox.

The device name is available through the Ansible inventory hostname.

## Step 3: Test the Dynamic Inventory

Before exporting the device information, let's verify that Ansible can retrieve devices from NetBox.

Run:

```bash
ansible-inventory -i netbox_inventory.yml --list
```

This command displays the inventory retrieved from NetBox in JSON format.

You can also display the inventory groups:

```bash
ansible-inventory -i netbox_inventory.yml --graph
```

If the command fails, check the following:

- NetBox API URL.
- API token.
- Installed NetBox Ansible collection.
- Required Python dependencies.
- Network connectivity to the NetBox server.
- YAML syntax and indentation.

## Step 4: Create the CSV Export Playbook

Now, create another file named `export_inventory.yml`.

This playbook uses the inventory retrieved by the NetBox Dynamic Inventory plugin.

Instead of making another API request, it reads the device information using Ansible's `hostvars` variable.

```yaml
---
- name: Export NetBox inventory to CSV
  hosts: all
  gather_facts: false

  tasks:
    - name: Export devices to CSV
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/netbox_devices.csv"
        content: |
          ID,Device Name,Status,Role,Site,Manufacturer,Device Type,Platform,Rack,Tenant,Serial
          {% for device in ansible_play_hosts_all %}
          "{{ hostvars[device].netbox_id | default('') }}","{{ device }}","{{ hostvars[device].netbox_status | default('') }}","{{ hostvars[device].netbox_role | default('') }}","{{ hostvars[device].netbox_site | default('') }}","{{ hostvars[device].netbox_manufacturer | default('') }}","{{ hostvars[device].netbox_device_type | default('') }}","{{ hostvars[device].netbox_platform | default('') }}","{{ hostvars[device].netbox_rack | default('') }}","{{ hostvars[device].netbox_tenant | default('') }}","{{ hostvars[device].netbox_serial | default('') }}"
          {% endfor %}
      delegate_to: localhost
      run_once: true
```

### How does this playbook work?

**1. Define the target hosts**

```yaml
- name: Export NetBox inventory to CSV
  hosts: all
  gather_facts: false
```

- `hosts: all` – Targets all devices discovered by the NetBox Dynamic Inventory plugin.
- `gather_facts: false` – Prevents Ansible from gathering facts from the network devices.

**2. Create the CSV file**

```yaml
- name: Export devices to CSV
  ansible.builtin.copy:
    dest: "{{ playbook_dir }}/netbox_devices.csv"
```

The `copy` module creates the CSV file.

The `playbook_dir` variable ensures that the file is saved in the same directory as the playbook.

**3. Extract device information using hostvars**

```jinja2
{% for device in ansible_play_hosts_all %}
```

This Jinja2 loop iterates through all hosts included in the current play.

For each device, the playbook uses `hostvars` to access its associated variables.

For example:

```jinja2
{{ hostvars[device].netbox_status | default('') }}
```

This retrieves the device status from the inventory variables.

The `hostvars` variable allows Ansible to access information associated with other inventory hosts.

**4. Understand the CSV fields**

The playbook extracts the following information:

| CSV Column | Ansible Variable |
|---|---|
| ID | `netbox_id` |
| Device Name | Inventory hostname |
| Status | `netbox_status` |
| Role | `netbox_role` |
| Site | `netbox_site` |
| Manufacturer | `netbox_manufacturer` |
| Device Type | `netbox_device_type` |
| Platform | `netbox_platform` |
| Rack | `netbox_rack` |
| Tenant | `netbox_tenant` |
| Serial | `netbox_serial` |

The `default('')` filter ensures that missing values are exported as blank fields.

**5. Understand delegate_to and run_once**

```yaml
delegate_to: localhost
run_once: true
```

- `delegate_to: localhost` – Creates the CSV file on your Ansible control node instead of on the network devices.
- `run_once: true` – Ensures that the CSV export task runs only once, even though the play targets multiple inventory hosts.

## Step 5: Run the CSV Export Playbook

Execute the following command:

```bash
ansible-playbook -i netbox_inventory.yml export_inventory.yml
```

Here's what happens when you execute the command:

1. Ansible loads `netbox_inventory.yml`.
2. The NetBox Dynamic Inventory plugin connects to NetBox.
3. Ansible retrieves the devices and their associated variables.
4. The export playbook processes the discovered inventory.
5. Ansible uses `hostvars` to extract the device attributes.
6. The CSV file is generated on your Ansible control node.

The generated file will be:

```text
netbox_devices.csv
```

## Step 6: Check the CSV Output

Open the generated `netbox_devices.csv` file.

Example output:

```csv
ID,Device Name,Status,Role,Site,Manufacturer,Device Type,Platform,Rack,Tenant,Serial
1,Router-01,Active,Router,Manila,Cisco,ISR 4331,IOS,Rack-01,IT,ABC123
2,Switch-01,Active,Switch,Makati,Cisco,Catalyst 9300,IOS-XE,Rack-02,IT,DEF456
3,Firewall-01,Active,Firewall,Cebu,Fortinet,FortiGate,FortiOS,Rack-03,Security,GHI789
```

*The device names and values above are examples only.*

You can open this CSV file using Microsoft Excel or any spreadsheet application.

## How Everything Works

The entire process uses NetBox Dynamic Inventory.

1. Ansible reads `netbox_inventory.yml`.
2. The NetBox Dynamic Inventory plugin connects to NetBox.
3. NetBox returns the device inventory.
4. Ansible dynamically creates inventory hosts and their associated variables.
5. Ansible executes `export_inventory.yml`.
6. The playbook uses `hostvars` to retrieve the device attributes.
7. Jinja2 processes the inventory information.
8. The `copy` module generates the CSV file.

There is no separate REST API request using the `uri` module. The playbook reuses the inventory information retrieved by the Dynamic Inventory plugin.

## Useful Commands

**Display devices from NetBox Dynamic Inventory:**

```bash
ansible-inventory -i netbox_inventory.yml --list
```

**Display inventory groups:**

```bash
ansible-inventory -i netbox_inventory.yml --graph
```

**Export devices to CSV:**

```bash
ansible-playbook -i netbox_inventory.yml export_inventory.yml
```

## Final Project Structure

After running the playbook, your project directory should look like this:

```text
project/
├── netbox_inventory.yml
├── export_inventory.yml
└── netbox_devices.csv
```

## Important Reminders

- `netbox_inventory.yml` configures the NetBox Dynamic Inventory plugin and retrieves device information.
- `export_inventory.yml` reads the dynamically discovered devices using `hostvars` and exports their information to CSV.
- The API token is hardcoded for demonstration purposes.
- Avoid uploading your real API token to GitHub or sharing it publicly.
- For production environments, consider using Ansible Vault to protect credentials.
- For production, set `validate_certs: true` and ensure the NetBox certificate is trusted.
- The Dynamic Inventory plugin retrieves the inventory before the playbook runs. If your NetBox instance has many devices, check that the plugin's inventory filters and pagination settings include the devices you intend to export.

**That's it!** You now have an Ansible Dynamic Inventory that retrieves network devices directly from NetBox and automatically exports their information into a CSV file.
