# Configuration

## Configuration of MISP, TheHive, Cortex, FleetDM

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

#### Activation of S1EM's preconfigured analyzers

Go to Cortex **Homepage**:

![Cortex](https://user-images.githubusercontent.com/18678787/120109800-45b3ba00-c16b-11eb-9c1b-df35ac25f39f.PNG)

Go to **Organization**:

![Cortex2](https://user-images.githubusercontent.com/18678787/120109862-88759200-c16b-11eb-8cf6-3c35ce89e982.PNG)

Go to **Analyzers** :

![Cortex3](https://user-images.githubusercontent.com/18678787/120109895-b5c24000-c16b-11eb-8380-ef49889aa82e.PNG)

Enter **Yara** and click on **Enable**:

![Cortex4](https://user-images.githubusercontent.com/18678787/120110042-57e22800-c16c-11eb-8204-fe5520fd2edc.PNG)

Verify the path rules (it's preconfigured), and click on **Save**:

![Cortex5](https://user-images.githubusercontent.com/18678787/120110091-8233e580-c16c-11eb-96c5-a308a02e0092.PNG)

Enter **Misp_2_1** and click on **Enable**:

![Cortex6](https://user-images.githubusercontent.com/18678787/120110142-aabbdf80-c16c-11eb-8566-34834cab302f.PNG)

Verify the API Key (it's preconfigured), and click on **Save**:

![Cortex7](https://user-images.githubusercontent.com/18678787/120110213-dd65d800-c16c-11eb-9e19-42deca34b8c7.PNG)

Enter **OpenCTI_SearchObservables_2_0** and click on **Enable**:

![Cortex8](https://user-images.githubusercontent.com/18678787/120110253-0be3b300-c16d-11eb-986b-b5f156736979.PNG)

Verify the API Key (it's preconfigured), and click on **Save**:

![Cortex9](https://user-images.githubusercontent.com/18678787/120110271-1a31cf00-c16d-11eb-91d9-4dfdfb7c00ec.PNG)

Go to **Analyzers** and verify analyzers actived:

![Cortex10](https://user-images.githubusercontent.com/18678787/120110366-71d03a80-c16d-11eb-8c63-9d95af4fb5db.PNG)

#### Activation of other analyzers:

You can activate the analyzer VirusTotal, go to the **Url** : https://www.virustotal.com/gui/join-us

You can activate the analyzer OTX, go to the **Url** : https://otx.alienvault.com/

### FleetDM

Go to the interface FleetDM.<br />

For the first connection, you must configure FleetDM. <br />
Enter **Username** , **Password**, and **Email**, and click on **Next**:

![FleetDM](https://user-images.githubusercontent.com/18678787/120110607-7517f600-c16e-11eb-8868-6bba0b1abee5.PNG)

Enter **Organization name** , and click on **Next**:

![FleetDM2](https://user-images.githubusercontent.com/18678787/120110643-98db3c00-c16e-11eb-9434-4df14e63a208.PNG)

Set **Fleet Url** and click on **Submit**:

![FleetDM3](https://user-images.githubusercontent.com/18678787/120110679-be684580-c16e-11eb-8f09-7180eb1534f6.PNG)

Verify and click on **Finish**:

![FleetDM4](https://user-images.githubusercontent.com/18678787/120110709-e061c800-c16e-11eb-8b79-f7e42f00db5a.PNG)

FleetDM is now configured:

![FleetDM5](https://user-images.githubusercontent.com/18678787/120110731-06876800-c16f-11eb-8728-9b382660012f.PNG)

# Use Deploy_api_key.sh

once you have the API Key, to simplify the deployment. Use the script and enter the different API Keys.

```
bash 02_deploy_api_key.sh
```
