# The architecture of detection:

![20210518_s1em_archi--detection](https://user-images.githubusercontent.com/18678787/119367964-c75ea000-bcb2-11eb-8826-0f954b5e46f1.png)

<br />


# Detection with Sigma:

In the solution of S1EM, the sigma rules are automatically injected into Kibana.

<br />

![Rules Sigma](https://user-images.githubusercontent.com/18678787/119377260-33de9c80-bcbd-11eb-9320-29386931af9a.PNG)

With the work of Frack113 for Sigma, we have informations for the supervisors like the url of rule of sigma, or additional tags

<br />

![Rules Sigma Example](https://user-images.githubusercontent.com/18678787/119379386-b4060180-bcbf-11eb-8d0f-2b63e76fa649.PNG)

For the example, i do a "Whoami":

![Whoami exemple](https://user-images.githubusercontent.com/18678787/119382446-50310800-bcc2-11eb-8791-5d7661657ab8.PNG)

I have the detection of my Whoami in the interface of Kibana:

![Whoami detection](https://user-images.githubusercontent.com/18678787/119382584-82426a00-bcc2-11eb-8d16-14a33a5b27b8.PNG)

If you click on the analyzed icon of Kibana:

![Whoami detection_analyzed](https://user-images.githubusercontent.com/18678787/119382742-c03f8e00-bcc2-11eb-9517-4c528a1ec9a9.PNG)

You have the full way of the "Whoami":

![Whoami analyzed](https://user-images.githubusercontent.com/18678787/119383248-62f80c80-bcc3-11eb-9b87-435a8cb43f66.PNG)

Now, if you want to send the alert to TheHive, you must select the alerts and click on "Take action", select "Mark In progress":

![Alert_mark_in_progress](https://user-images.githubusercontent.com/18678787/119391057-2aa9fb80-bcce-11eb-97a9-5475ab22cc74.PNG)

Your alert arrives in TheHive:

![Alert_send_to_thehive](https://user-images.githubusercontent.com/18678787/119391415-9be9ae80-bcce-11eb-9332-e723f8f64613.PNG)

You can click on "Preview import" for see the alert:

![Alert_thehive](https://user-images.githubusercontent.com/18678787/119391513-b459c900-bcce-11eb-89df-c3bba86a4930.PNG)


# Detection with Elastic Rules:

If you want to use the rule of elasticsearch, go to Kibana Interface.

```
Security >> Detections >> Manage Detection Rules >> Load Elastic prebuilt rules
```

# Detection with Suricata:

With S1EM, the "suricata-rules.ndjson" in the folder sigma is imported into Elastic SIEM and you can have the detection of suricata:

![Detection Suricata](https://user-images.githubusercontent.com/18678787/119467136-8bc0e600-bd45-11eb-9963-232b32d33133.PNG)

If you click on the "Detection suricata", you have the detail of the rule:

![Detection Suricata Details](https://user-images.githubusercontent.com/18678787/119468057-65e81100-bd46-11eb-9b0e-a87084b8df8b.PNG)

Now, you have in Elastic SIEM, the alerts of "Suricata":

![Detection Suricata Elastic SIEM](https://user-images.githubusercontent.com/18678787/119469105-5917ed00-bd47-11eb-9f53-1104604633bd.PNG)

# Detection with Indicator of compromise:


With S1EM, the "ioc-rules.ndjson" in the folder elastic is imported into Elastic SIEM and you can have the detection with the indicator of compromise from Misp:


![Detection Ioc](https://user-images.githubusercontent.com/18678787/119892429-69dc8480-bf3a-11eb-953c-d14a45456eca.PNG)


# Detection with Yara:

With S1EM, the "yara-rules.ndjson" in the folder elastic is imported into Elastic SIEM and you can have the detection with yara rules from Yara-rules (https://github.com/Yara-Rules/rules):

![Detection Yara](https://user-images.githubusercontent.com/18678787/119892226-37328c00-bf3a-11eb-93e8-a63ea4979b72.PNG)
