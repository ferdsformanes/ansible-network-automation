# Simple Guide: NetBox Dynamic Inventory and CSV Export with Ansible

## What does this do?

Instead of manually listing your network devices in an Ansible inventory file, Ansible retrieves device information directly from NetBox using the NetBox Dynamic Inventory plugin.

In this guide, you will:

1. Configure Ansible to retrieve devices from NetBox using Dynamic Inventory.
2. Understand how the `compose` section creates Ansible host variables.
3. Test the NetBox Dynamic Inventory.
4. Create an Ansible playbook to read the dynamically discovered devices.
5. Understand how `hostvars` connects to the variables created by Dynamic Inventory.
6. Export the device inventory into a CSV file.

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

### Understanding the compose section

This is one of the most important parts of the configuration.

The `compose` section maps NetBox device attributes into custom Ansible host variables.

For example:

```yaml
compose:
  netbox_id: id
  netbox_status: status.label
  netbox_role: role.name
```

This means:

- `netbox_id` receives the device ID from NetBox.
- `netbox_status` receives the device status label.
- `netbox_role` receives the device role name.

The plugin creates these variables for each discovered device.

Here are all the variables used in this example:

| Variable | NetBox Attribute | Description |
|---|---|---|
| `netbox_id` | `id` | NetBox device ID |
| `netbox_status` | `status.label` | Device status |
| `netbox_role` | `role.name` | Device role |
| `netbox_site` | `site.name` | Device site |
| `netbox_manufacturer` | `device_type.manufacturer.name` | Device manufacturer |
| `netbox_device_type` | `device_type.model` | Device model |
| `netbox_platform` | `platform.name` | Device platform |
| `netbox_rack` | `rack.name` | Device rack |
| `netbox_tenant` | `tenant.name` | Device tenant |
| `netbox_serial` | `serial` | Device serial number |

These variables are associated with the inventory hosts retrieved from NetBox.

The device name is available through the Ansible inventory hostname.

## Step 3: Understand the connection between Dynamic Inventory and hostvars

Before creating the CSV export playbook, let's understand how the two YAML files work together.

The process looks like this:

```text
NetBox
   |
   | Retrieves device information
   |
   v
netbox_inventory.yml
   |
   | Dynamic Inventory plugin
   |
   | compose creates custom variables
   |
   v
Ansible Inventory
   |
   | Stores discovered devices and host variables
   |
   v
export_inventory.yml
   |
   | Uses hostvars to access device attributes
   |
   v
netbox_devices.csv
```

### How does hostvars get the information?

When Ansible executes the Dynamic Inventory plugin, it retrieves the devices from NetBox and creates inventory hosts.

For example, imagine NetBox returns these devices:

```text
Router-01
Switch-01
Firewall-01
```

The `compose` configuration creates variables associated with each device.

Conceptually, Ansible makes the information available like this:

```yaml
hostvars:
  Router-01:
    netbox_id: 1
    netbox_status: Active
    netbox_role: Router
    netbox_site: Manila

  Switch-01:
    netbox_id: 2
    netbox_status: Active
    netbox_role: Switch
    netbox_site: Makati
```

This is a simplified illustration of how the information can be accessed.

The important part is that each inventory hostname has its own associated variables.

For example:

```jinja2
{{ hostvars['Router-01'].netbox_id }}
{{ hostvars['Router-01'].netbox_status }}
{{ hostvars['Router-01'].netbox_role }}
```

You can use the same approach with a variable instead of hardcoding the hostname:

```jinja2
{{ hostvars[device].netbox_id }}
```

Here, `device` represents the current inventory hostname being processed by the loop.

**This is how the Dynamic Inventory variables are connected to your CSV export playbook.**

## Step 4: Test the Dynamic Inventory

Before exporting the device information, verify that Ansible can retrieve devices from NetBox.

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

## Step 5: Create the CSV Export Playbook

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

#### 1. Define the target hosts

```yaml
- name: Export NetBox inventory to CSV
  hosts: all
  gather_facts: false
```

- `hosts: all` – Targets all devices discovered by the NetBox Dynamic Inventory plugin.
- `gather_facts: false` – Prevents Ansible from gathering facts from the network devices.

Notice that `hosts: all` is important because it tells Ansible to use the dynamically discovered inventory.

#### 2. Create the CSV file

```yaml
- name: Export devices to CSV
  ansible.builtin.copy:
    dest: "{{ playbook_dir }}/netbox_devices.csv"
```

The `copy` module creates the CSV file.

The `playbook_dir` variable ensures that the file is saved in the same directory as the playbook.

#### 3. Iterate through the discovered devices

```jinja2
{% for device in ansible_play_hosts_all %}
```

This Jinja2 loop iterates through all hosts included in the current play.

For example, if Dynamic Inventory discovers:

```text
Router-01
Switch-01
Firewall-01
```

The loop processes each hostname individually.

The variable `device` represents the current inventory hostname.

#### 4. Retrieve device attributes using hostvars

Consider this line:

```jinja2
{{ hostvars[device].netbox_status | default('') }}
```

Let's break it down:

| Expression | Meaning |
|---|---|
| `hostvars` | Accesses variables associated with inventory hosts. |
| `[device]` | Selects the current inventory hostname. |
| `.netbox_status` | Retrieves the status variable created by Dynamic Inventory. |
| `default('')` | Returns an empty value if the variable is missing or undefined. |

The important connection is:

In `netbox_inventory.yml`:

```yaml
compose:
  netbox_status: status.label
```

In `export_inventory.yml`:

```jinja2
{{ hostvars[device].netbox_status }}
```

The first configuration creates the variable, while the second retrieves it.

The same approach is used for the other device attributes.

#### 5. Understand the CSV fields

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

Notice that the Device Name column uses:

```jinja2
{{ device }}
```

This is because the device name is already available as the inventory hostname.

The remaining columns use `hostvars` to retrieve the additional variables created by the Dynamic Inventory plugin.

The `default('')` filter ensures that missing values are exported as blank fields.

#### 6. Understand delegate_to and run_once

```yaml
delegate_to: localhost
run_once: true
```

- `delegate_to: localhost` – Creates the CSV file on your Ansible control node instead of on the network devices.
- `run_once: true` – Ensures that the CSV export task runs only once, even though the play targets multiple inventory hosts.

## Step 6: Run the CSV Export Playbook

Execute the following command:

```bash
ansible-playbook -i netbox_inventory.yml export_inventory.yml
```

Pay attention to this part:

```bash
-i netbox_inventory.yml
```

This tells Ansible to load the NetBox Dynamic Inventory configuration.

Here's what happens when you execute the command:

1. Ansible reads `netbox_inventory.yml` through the inventory option `-i`.
2. The NetBox Dynamic Inventory plugin connects to NetBox.
3. Ansible retrieves the devices and their associated variables.
4. Ansible creates the inventory hosts.
5. Ansible executes `export_inventory.yml`.
6. The playbook loops through the discovered inventory hosts.
7. `hostvars` retrieves the device attributes created by the `compose` section.
8. Jinja2 processes the inventory information.
9. The `copy` module generates the CSV file on your Ansible control node.

The generated file will be:

```text
netbox_devices.csv
```

## Step 7: Check the CSV Output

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
5. The `compose` section maps NetBox attributes to custom Ansible host variables.
6. Ansible executes `export_inventory.yml`.
7. The playbook uses `ansible_play_hosts_all` to iterate through the discovered devices.
8. `hostvars` retrieves the variables associated with each device.
9. Jinja2 processes the inventory information.
10. The `copy` module generates the CSV file.

There is no separate REST API request using the `uri` module. The playbook reuses the inventory information retrieved by the Dynamic Inventory plugin.

## Useful Commands

**Display devices from NetBox Dynamic Inventory:**

```bash
ansible-inventory -i netbox_inventory.yml --list
```

**Save NetBox Dynamic Inventory to a JSON file:**

```bash
ansible-inventory -i netbox_inventory.yml --list > netbox_inventory.json
```

This creates `netbox_inventory.json` in your current working directory, containing all discovered devices and their associated host variables.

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
- The `compose` section creates custom Ansible host variables from NetBox attributes.
- `export_inventory.yml` reads the dynamically discovered devices using `hostvars` and exports their information to CSV.
- The API token is hardcoded for demonstration purposes.
- Avoid uploading your real API token to GitHub or sharing it publicly.
- For production environments, consider using Ansible Vault to protect credentials.
- For production, set `validate_certs: true` and ensure the NetBox certificate is trusted.
- The Dynamic Inventory plugin retrieves the inventory before the playbook runs. If your NetBox instance has many devices, check that the plugin's inventory filters and pagination settings include the devices you intend to export.

**That's it!** You now have an Ansible Dynamic Inventory that retrieves network devices directly from NetBox and automatically exports their information into a CSV file.
