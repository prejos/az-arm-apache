# Version 3 Deployment Specification

## Functional Specifications

### 1. Virtual Machine Deployment
- Deploy an Ubuntu VM in a private subnet.
- The VM size, OS version, admin username/password, and network settings are parameterized.
- VM has an additional managed data disk attached.

### 2. Apache Web Server
- Apache installed via Cloud-Init.
- Data disk is mounted at `/var/www/html` and used as DocumentRoot.
- HTTP (80) and HTTPS (443) ports are open through Azure Firewall rules.
- Apache SSL configuration uses certificate and private key retrieved from Azure Key Vault.
- TLS 1.2 is enforced with Mozilla Intermediate Cipher Suites.

### 3. Key Vault Integration
- HTTPS certificate and private key stored in Azure Key Vault.
- VM retrieves certificate using a Python script with only built-in modules.
- Authentication is done via Microsoft Entra ID Service Principal.

### 4. Networking
- VNet with subnets: VM subnet, Azure Firewall subnet, Bastion subnet.
- VM subnet traffic routed through Azure Firewall.
- NSG denies all inbound except via Firewall; all outbound allowed.
- Bastion host deployed for secure SSH access.

## Non-Functional Specifications

### 1. Security
- VM does not have direct Internet access.
- Azure Firewall allows controlled HTTP/HTTPS ingress and unrestricted egress.
- TLS 1.2 enforced for all HTTPS connections.
- Key Vault certificate access secured via Service Principal.

### 2. Maintainability & Flexibility
- All resource names, sizes, storage types, and network ranges are parameterized.
- ARM template modular for easy addition of resources or features.
- Cloud-Init script modular and can be updated independently.
- NOTE: You need to set the Vault placeholders info in the cloud-init script
- NOTE: Once completed, you need to recalculate the base64 of cloud-init
- NOTE: You need to revise the parameters of azuredeploy.parameters.json

### 3. Performance & Reliability
- VM deployed with standard disks and optional managed data disk.
- Apache uses mounted data disk for DocumentRoot.
- TLS operations handled efficiently using native OpenSSL.

## Deployment Instructions

1. **Prepare Parameters File**
   - Update admin password and Service Principal credentials.
   - Set Key Vault name and certificate name.

2. **Deploy ARM Template**
   ```bash
   az deployment group create \
     --resource-group <ResourceGroup> \
     --template-file azuredeploy.json \
     --parameters azuredeploy.parameters.json

3. **Verify Deployment**
   - SSH into VM via Bastion.
   - Check Apache service is running:
     ```bash
     systemctl status apache2
     ```
   - Check HTTPS certificate is retrieved and used:
     ```bash
     ls -l /etc/ssl/certs/apache.crt
     ```
   - Validate that `/var/www/html` is mounted to data disk.
   - Test HTTP/HTTPS access via public IP through Firewall.

4. **Security Validation**
   - Confirm only ports 80/443 are open.
   - Verify outbound traffic passes through Azure Firewall.
   - Ensure TLS 1.2 enforced with appropriate cipher suite.

## References
- [Mozilla TLS Intermediate Configuration](https://mozilla.github.io/server-side-tls/ssl-config-generator/)
- [Azure Key Vault REST API](https://learn.microsoft.com/en-us/rest/api/keyvault/)
- [Microsoft Entra ID Authentication](https://learn.microsoft.com/en-us/azure/active-directory/develop/)
- [Cloud-Init Documentation](https://cloudinit.readthedocs.io/)
- [Sample Apache Webserver from MS Dev Tools](https://github.com/Azure/azure-quickstart-templates/blob/master/application-workloads/apache/apache2-on-ubuntu-vm/)
