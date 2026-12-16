# Simple Guide: NetBox Dynamic Inventory and CSV Export with Ansible

## What does this do?

Instead of manually listing your network devices in an Ansible inventory file, Ansible retrieves device information directly from NetBox using its API.

In this guide, you will:

1. Configure Ansible to retrieve devices from NetBox using Dynamic Inventory.
2. Test the NetBox Dynamic Inventory.
3. Connect to the NetBox API using Ansible.
4. Retrieve device information from the `/api/dcim/devices/` endpoint.
5. Export the retrieved device information into a CSV file.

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
  netbox_status: status
  netbox_role: role
  netbox_location: location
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

The `compose` section defines three additional variables:

- `netbox_status` – Device status.
- `netbox_role` – Device role.
- `netbox_location` – Device location.

These variables are associated with the inventory hosts retrieved from NetBox.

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

## Step 4: Create the CSV Export Playbook

Now, create another file named `export_inventory.yml`.

This playbook uses Ansible's `uri` module to communicate directly with the NetBox REST API.

```yaml
---
- name: Export NetBox devices to CSV
  hosts: localhost
  gather_facts: false

  vars:
    api_endpoint: "https://demo.netbox.dev"
    netbox_token: "YOUR_NETBOX_API_TOKEN"

  tasks:
    - name: Get NetBox devices
      ansible.builtin.uri:
        url: "{{ api_endpoint }}/api/dcim/devices/"
        method: GET
        headers:
          Authorization: "Bearer {{ netbox_token }}"
          Accept: "application/json"
        validate_certs: false
        return_content: true
      register: devices

    - name: Export devices to CSV
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/netbox_devices.csv"
        content: |
          ID,Device Name,Status,Role,Site,Manufacturer,Device Type,Platform,Rack,Tenant,Serial
          {% for device in devices.json.results %}
          "{{ device.id | default('', true) }}","{{ device.name | default('', true) }}","{{ device.status.label | default('', true) }}","{{ device.role.name | default('', true) }}","{{ device.site.name | default('', true) }}","{{ device.device_type.manufacturer.name | default('', true) }}","{{ device.device_type.model | default('', true) }}","{{ device.platform.name | default('', true) }}","{{ device.rack.name | default('', true) }}","{{ device.tenant.name | default('', true) }}","{{ device.serial | default('', true) }}"
          {% endfor %}
```

Replace `YOUR_NETBOX_API_TOKEN` with the same API token used in `netbox_inventory.yml`.

### How does this playbook work?

**1. Define the API connection**

```yaml
vars:
  api_endpoint: "https://demo.netbox.dev"
  netbox_token: "YOUR_NETBOX_API_TOKEN"
```

These variables define the NetBox API endpoint and authentication token.

**2. Retrieve devices from NetBox**

```yaml
- name: Get NetBox devices
  ansible.builtin.uri:
    url: "{{ api_endpoint }}/api/dcim/devices/"
    method: GET
    headers:
      Authorization: "Bearer {{ netbox_token }}"
      Accept: "application/json"
    validate_certs: false
    return_content: true
  register: devices
```

The `uri` module sends an HTTP GET request to:

```text
https://demo.netbox.dev/api/dcim/devices/
```

This endpoint retrieves device information from NetBox.

Here is what each parameter does:

- `url` – Specifies the NetBox API endpoint.
- `method: GET` – Retrieves device information.
- `headers` – Sends the API token for authentication and requests JSON data.
- `validate_certs: false` – Disables SSL certificate validation.
- `return_content: true` – Returns the API response content.
- `register: devices` – Stores the API response in an Ansible variable named `devices`.

**3. Export the device information to CSV**

```yaml
- name: Export devices to CSV
  ansible.builtin.copy:
    dest: "{{ playbook_dir }}/netbox_devices.csv"
    content: |
```

The `copy` module creates a CSV file containing the retrieved device information.

The `playbook_dir` variable ensures that the file is saved in the same directory as the playbook.

**4. Extract information from the API response**

```jinja2
{% for device in devices.json.results %}
```

This Jinja2 loop processes each device returned by the NetBox API.

For every device, the playbook extracts the following information:

| CSV Column | NetBox API Attribute |
|---|---|
| ID | `device.id` |
| Device Name | `device.name` |
| Status | `device.status.label` |
| Role | `device.role.name` |
| Site | `device.site.name` |
| Manufacturer | `device.device_type.manufacturer.name` |
| Device Type | `device.device_type.model` |
| Platform | `device.platform.name` |
| Rack | `device.rack.name` |
| Tenant | `device.tenant.name` |
| Serial | `device.serial` |

The `default('', true)` filter ensures that missing or empty values are exported as blank fields instead of displaying `None`.

## Step 5: Run the CSV Export Playbook

Execute the following command:

```bash
ansible-playbook -i netbox_inventory.yml export_inventory.yml
```

Ansible will execute the playbook and retrieve device information from NetBox.

The generated CSV file will be:

```text
netbox_devices.csv
```

**Note:** The playbook runs against `localhost` because the API request and CSV file creation are performed on your Ansible control node. The Dynamic Inventory file is supplied using `-i`, but the CSV export task independently retrieves the device information through the REST API.

## Step 6: Check the CSV Output

Open the generated `netbox_devices.csv` file.

Example output:

```csv
ID,Device Name,Status,Role,Site,Manufacturer,Device Type,Platform,Rack,Tenant,Serial
1,Router-01,Active,Router,Manila,Cisco,ISR 4331,IOS, Rack-01,IT,ABC123
2,Switch-01,Active,Switch,Makati,Cisco,Catalyst 9300,IOS-XE,Rack-02,IT,DEF456
3,Firewall-01,Active,Firewall,Cebu,Fortinet,FortiGate,FortiOS,Rack-03,Security,GHI789
```

*The device names and values above are examples only.*

You can open the generated CSV file using Microsoft Excel or any spreadsheet application.

## How Everything Works

There are two separate processes in this project.

**Process 1: NetBox Dynamic Inventory**

1. Ansible reads `netbox_inventory.yml`.
2. The NetBox Dynamic Inventory plugin connects to NetBox.
3. NetBox returns the available device inventory.
4. Ansible creates inventory hosts and their associated variables.
5. You can inspect the inventory using `ansible-inventory`.

**Process 2: NetBox API and CSV Export**

1. Ansible executes `export_inventory.yml`.
2. The `uri` module sends a GET request to the NetBox API.
3. NetBox returns device information in JSON format.
4. Ansible stores the response in the `devices` variable.
5. Jinja2 processes the returned device records.
6. The `copy` module creates `netbox_devices.csv`.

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

- `netbox_inventory.yml` configures the NetBox Dynamic Inventory plugin.
- `export_inventory.yml` retrieves device information directly from the NetBox REST API and exports it to CSV.
- The Dynamic Inventory plugin and the API export playbook are separate processes.
- The API token is hardcoded for demonstration purposes.
- Avoid uploading your real API token to GitHub or sharing it publicly.
- For production environments, consider using Ansible Vault to protect credentials.
- For production, set `validate_certs: true` and ensure the NetBox certificate is trusted.
- The current API request processes the `results` returned in a single response. If your NetBox instance has more devices than the API page size, implement pagination to retrieve all devices.

**That's it!** You now have an Ansible project that connects to NetBox, retrieves network device information using its REST API, and automatically exports the results into a CSV file.
