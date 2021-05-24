# Configuration

## Configuration of MISP, TheHive, Cortex

### MISP

Go to the interface MISP <br />
Enter the login: "admin@admin.test" <br />
Enter the password: "admin" <br />

Enter a new password for MISP

After go to "Automation" and get the API Key.

### TheHive

Follow the official documentation for create an organization and a API key for TheHive: <br />
https://github.com/TheHive-Project/TheHiveDocs/blob/master/TheHive4/User/Quick-start.md <br />
get the API Key.

### Cortex

Follow the official documentation for create an organization and a API key for Cortex: <br />
https://github.com/TheHive-Project/CortexDocs/blob/master/admin/quick-start.md <br />
get the API Key.

### Use Deploy_api_key.sh

once you have the API Key, to simplify the deployment. Use the script and enter the different API Keys.

```
bash 02_deploy_api_key.sh
```
