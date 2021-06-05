# Threat intel

With S1EM, you have two tools to do Threat Intel which are MISP and OpenCTI.

## MISP

When you have change the default password in MISP, you have this interface:

![Misp2](https://user-images.githubusercontent.com/18678787/120899992-c9214f80-c632-11eb-9f2a-7d0ccf7a243c.PNG)

Now you need to enable feeds to get information from open sources, go to **Sync Actions** and **List feeds**:

![Misp3](https://user-images.githubusercontent.com/18678787/120900056-2c12e680-c633-11eb-887c-d288cb67cd0b.png)

Select all feeds **(1)** and click on **Enable Selected** **(2)**:

![Misp4](https://user-images.githubusercontent.com/18678787/120900373-bc9df680-c634-11eb-9652-e6b061fd5a00.png)

Click on **Yes** for **Enable Feed(s)** and click on **Fetch and store all feed data** **(3)**.

Go to **Administration** and **Jobs** for verify the synchronization:

![Misp5](https://user-images.githubusercontent.com/18678787/120900254-32ee2900-c634-11eb-9ae7-f8b664e070eb.png)

You must see the jobs starting:

![Misp_jobs](https://user-images.githubusercontent.com/18678787/120900288-5e711380-c634-11eb-8089-8698237a7968.PNG)

Now, you must have events in MISP:

![Misp_events](https://user-images.githubusercontent.com/18678787/120900430-0edf1780-c635-11eb-92da-464e536c7197.PNG)

With S1EM, you have already rules for matching your log with IOC from MISP:

![Detection Ioc](https://user-images.githubusercontent.com/18678787/119892429-69dc8480-bf3a-11eb-953c-d14a45456eca.PNG)

You can add your own feeds for having others Indicators of compromise.

Alienvault OTX is a good feeds of informations. You have only the basic with S1EM.

## OpenCTI

After you are logging on OpenCTI, you arrive to homepage:

![OpenCTI](https://user-images.githubusercontent.com/18678787/120900749-d2acb680-c636-11eb-95de-1805b45ef75f.PNG)

Just after the deploy of S1EM, OpenCTI pull informations from MITRE:

![OpenCTI_connector_mitre](https://user-images.githubusercontent.com/18678787/120900805-3fc04c00-c637-11eb-82c1-db3a31b607e5.PNG)

When OpenCTI finish with MITRE, OpenCTI will get informations from your MISP configured, with S1EM, MISP and OpenCTI are interconnected:

![OpenCTI_connector_misp](https://user-images.githubusercontent.com/18678787/120900830-726a4480-c637-11eb-9259-8f0565874b7e.PNG)

After Opencti get all informations, you can use **Cortex** for search observables into OpenCTI.

With S1EM, you have the basic of connector, you can add several connectors.<br />
For this, you go on https://github.com/OpenCTI-Platform/connectors