# Setting Up Wazuh SIEM on Ubuntu Server 24.04 LTS

## Prerequisites & Notes
* Replace lab-specific values (hostnames, MAC addresses, IPs, FQDNs, and DNs) with your environment's values.
* Screenshot placeholders (`> [Screenshot: ...]`) are kept where your original notes expected visual references.
* **Security note:** Replace the example bind password (`V#ry$ecureP@ssW0rd`) before deploying outside an isolated lab.

---

## Part 1: Install Wazuh SIEM

### Step 1: Set the Hostname
Assign a descriptive hostname using your lab's naming convention:

```bash
sudo hostnamectl set-hostname wazuh-siem
```

> Replace `wazuh-siem` with the hostname appropriate for your lab.

### Step 2: Configure a Static IP Address (Netplan)
Verify your network interface name and MAC address first (`ip addr`), then update your Netplan YAML configuration:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: true
      match:
        macaddress: 00:0c:29:18:ec:6c # Must match your virtual network adapter
      set-name: ens33              # Verify interface name with `ip addr`
      addresses:
        - 192.168.130.11/24        # Adjust for your lab subnet
      routes:
        - to: default
          via: 192.168.130.1         # Adjust gateway for your lab
      nameservers:
        addresses:
          - 192.168.20.11          # Adjust DNS server(s) for your lab
          - 192.168.130.1
```

> [Screenshot: Netplan](Images/Wazuh-SIEM/Screenshot-1.png)

Apply the changes with `sudo netplan apply` (or test first with `sudo netplan try`).

### Step 3: Run the Wazuh Installation Script
Download and execute the Wazuh 5.x all-in-one installation assistant:

```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

### Step 4: Retrieve Credentials
When installation finishes, credentials are printed to the terminal. Scroll up in your terminal output to locate the generated username and password (and store them securely).

### Step 5: Verify Dashboard Access
Log in to the Wazuh web UI with your credentials and confirm you reach the main dashboard.

> [Screenshot: Wazuh SIEM dashboard](Images\Wazuh-SIEM\Screenshot-2.png)

---

## Part 2: Enroll Endpoints into Wazuh SIEM

### Step 6: Open Agent Management
From the hamburger/sandwich menu, navigate to **Agent management** → **Summary**.

> [Screenshot: Navigate to Summary](Images\Wazuh-SIEM\Screenshot-3.png)

### Step 7: Select the Agent Package
Click **Deploy new agent** and choose the installation package matching your target OS/lab setup.

> [Screenshot: Deploying Agent](Images\Wazuh-SIEM\Screenshot-4.png)

### Step 8: Configure Agent Parameters
* **Server address:** `192.168.130.11` (use the IP configured in Step 2)
* Click **Generate a new token**
* **Agent name:** *(Optional)* Assign a hostname/identifier
* **Groups:** *(Optional)* Assign to an existing group or create one in the field

### Step 9: Install and Start the Agent
Copy the generated install command for your selected package, run it on the endpoint, and run the service-start command listed directly beneath it in the UI.

### Step 10: Confirm Connection
Return to the **Agent list** and wait for the endpoint to report as connected/active.

---

## Part 3: Integrate Wazuh SIEM with Active Directory (LDAPS)

### Step 11: Create an AD LDAPS Certificate
On the Active Directory server, generate a self-signed certificate and copy it to **Trusted Root Certification Authorities** (in a lab; use an enterprise PKI CA in production):

```powershell
New-SelfSignedCertificate -DnsName <FQDN_LDAP_SERVER>, <HOSTNAME> -CertStoreLocation cert:\LocalMachine\My
```

> Replace `<FQDN_LDAP_SERVER>` and `<HOSTNAME>` with your AD server's values.

### Step 12: Test LDAPS with `ldp.exe`
1. Open `ldp.exe`.
2. Go to **Connection** → **Connect**.
3. Enter the AD **FQDN**, port **636**, and enable **SSL**.
4. Confirm the connection succeeds.

> [Screenshot: LDAPS connection Test](Images\Wazuh-SIEM\Screenshot-5.png)

### Step 13: Prepare OUs, Bind Account, and Groups in Active Directory
1. Create or choose the OUs that will hold your users and groups.
2. Create a **bind user** (service account) that Wazuh will use to query users and group memberships.
3. Create two security groups: `wazuh-admins` and `wazuh-readonly`.
4. Look up the Distinguished Names / attributes using either method:
   * **PowerShell:**
     ```powershell
     Get-ADOrganizationalUnit -Filter * | Format-Table Name, DistinguishedName -AutoSize
     ```
    > [Screenshot: Poweshell showing OU/group attributes](Images\Wazuh-SIEM\Screenshot-7.png)

   * **ADUC (`dsa.msc`):** Enable **View** → **Advanced Features**, open **Properties** on the target OU, and check the **Attribute Editor** tab.
    > [Screenshot: ADUC Attribute Editor showing OU/group attributes](Images\Wazuh-SIEM\Screenshot-6.png)

### Step 14: Update `/etc/hosts` (If Needed)
On the Wazuh server, add the AD server's IP and FQDN to `/etc/hosts`. If internal DNS already resolves the AD FQDN reliably, you can skip this step.

> [Screenshot: Host configuration](Images\Wazuh-SIEM\Screenshot-8.png)

### Step 15: Fetch and Permission the AD CA Certificate
Export the certificate chain from LDAPS and set ownership/permissions for `wazuh-indexer`:

```bash
echo -n | openssl s_client -connect <FQDN_LDAP_SERVER>:636 \
  | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' \
  > /etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem

chown root:wazuh-indexer /etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem
chmod 640 /etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem
```

*(Note: Writing directly to `/etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem` avoids a missing-file error when setting ownership and permissions.)*

### Step 16: Back Up Security Configuration
Before editing `config.yml` or `role_mapping.yml`, create backups:

```bash
cp -a /etc/wazuh-indexer/wazuh-indexer-security /root/wazuh-indexer-security-backup-$(date +%Y%m%d%H%M%S)
/usr/share/wazuh-indexer/bin/indexer-security-init.sh --options "-backup /etc/wazuh-indexer/wazuh-indexer-security -icl -nhnv"
```

### Step 17: Configure LDAP Authentication & Authorization (`config.yml`)
Edit `/etc/wazuh-indexer/wazuh-indexer-security/config.yml` and configure `authc.ldap` and `authz.roles_from_myldap` (verify exact YAML indentation against your file):

```yaml
      ldap:
        description: "Authenticate via LDAP or Active Directory"
        http_enabled: true
        transport_enabled: false
        order: 1
        http_authenticator:
          type: basic
          challenge: false
        authentication_backend:
          type: ldap
          config:
            enable_ssl: true
            pemtrustedcas_filepath: /etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem
            enable_start_tls: false
            enable_ssl_client_auth: false
            verify_hostnames: true
            hosts:
              - ad-srv.rudrait.arc:636 # Replace with your AD server FQDN
            bind_dn: CN=Wazuh LDAP,OU=ServiceAccounts,OU=IT_Operations,DC=rudrait,DC=arc
            password: V#ry$ecureP@ssW0rd # Replace with bind account password
            userbase: OU=Users,OU=IT_Operations,DC=rudrait,DC=arc
            usersearch: (sAMAccountName={0})
            username_attribute: cn
    authz:
      roles_from_myldap:
        description: "Authorize via LDAP or Active Directory"
        http_enabled: true
        transport_enabled: false
        authorization_backend:
          type: ldap
          config:
            enable_ssl: true
            pemtrustedcas_filepath: /etc/wazuh-indexer/wazuh-indexer-security/ldapcacert.pem
            enable_start_tls: false
            enable_ssl_client_auth: false
            verify_hostnames: true
            hosts:
              - ad-srv.rudrait.arc:636 # Replace with your AD server FQDN
            bind_dn: CN=Wazuh LDAP,OU=ServiceAccounts,OU=IT_Operations,DC=rudrait,DC=arc
            password: V#ry$ecureP@ssW0rd # Replace with bind account password
            rolebase: OU=Groups,OU=IT_Operations,DC=rudrait,DC=arc
            rolesearch: (member={0})
            userroleattribute: null
            userrolename: "disabled"
            rolename: cn
            resolve_nested_roles: true
            userbase: OU=Users,OU=IT_Operations,DC=rudrait,DC=arc
            usersearch: (sAMAccountName={0})
            skip_users:
              - admin
              - kibanaserver
              - wazuh-manager
```

### Step 18: Apply `config.yml` Changes
Push the updated security configuration using `securityadmin.sh`:

```bash
export JAVA_HOME=/usr/share/wazuh-indexer/jdk/ && \
bash /usr/share/wazuh-indexer/plugins/wazuh-indexer-security/tools/securityadmin.sh \
  -f /etc/wazuh-indexer/wazuh-indexer-security/config.yml \
  -icl \
  -key /etc/wazuh-indexer/certs/admin-key.pem \
  -cert /etc/wazuh-indexer/certs/admin.pem \
  -cacert /etc/wazuh-indexer/certs/root-ca.pem \
  -h localhost \
  -nhnv
```

---

## Part 4: Map Admin and Read-Only Roles

### Admin Role Mapping

#### Step 19: Map `wazuh-admins` in Role Mapping
Edit your role-mapping file in `/etc/wazuh-indexer/wazuh-indexer-security/` (check whether your build uses `roles_mapping.yml`) and add `wazuh-admins` under `backend_roles`:

```yaml
        all_access:
          hosts: []
          users: []
          reserved: false
          hidden: false
          backend_roles:
            - "wazuh-admins"
            - "admin"
          and_backend_roles: []
          description: "Maps admin to all_access"
```
> [Screenshot: Role Mapping](Images\Wazuh-SIEM\Screenshot-9.png)

#### Step 20: Apply Role Mapping Changes
Re-run the `securityadmin.sh` command from **Step 18** (pointing `-f` to your role-mapping file if pushing that file directly, or re-syncing as required by your Wazuh 5.x security plugin).

#### Step 21: Set `run_as` to `True` in Wazuh Dashboard
Verify that `run_as` is enabled in `/etc/wazuh-dashboard/opensearch_dashboards.yml`.

> [Screenshot: Run As](Images\Wazuh-SIEM\Screenshot-10.png)

#### Step 22: Map API Access Control for Admins
Log in as `admin` and go to **Server management** → **API access control** → **Roles mapping** → **Create Role mapping**:
* **Role mapping name:** Enter a descriptive name
* **Roles:** `administrator`
* **Custom rules** → **Add new rule:**
  * **Auth context field:** `backend_roles`
  * **Search operation:** `FIND`
  * **Value:** `wazuh-admins`

### Read-Only Role Mapping

#### Step 23: Create the Read-Only Indexer Role
Log in as `admin` and go to **Indexer management** → **Users and data access** → **Roles** → **Create role**:
* **Name:** Enter a descriptive name
* **Cluster permissions:** `cluster_composite_ops_ro`
* **Index:** `*`
* **Index permissions:** `read`
* Click **Create**, then open the role → **Mapped users** → **Manage mapping** to associate it with your read-only group/mapping as needed.

#### Step 24: Map API Access Control for Read-Only Users
Go to **Server management** → **API access control** → **Roles mapping** → **Create Role mapping**:
* **Role mapping name:** Enter a descriptive name
* **Roles:** `readonly`
* **Custom rules** → **Add new rule:**
  * **Auth context field:** `backend_roles`
  * **Search operation:** `FIND`
  * **Value:** `wazuh-readonly`

### Verification

#### Step 25: Restart Wazuh Dashboard
```bash
sudo systemctl restart wazuh-dashboard
```

#### Step 26: Test AD Authentication
Sign out of the local `admin` account and test logging in with an Active Directory user belonging to `wazuh-admins` or `wazuh-readonly`.
