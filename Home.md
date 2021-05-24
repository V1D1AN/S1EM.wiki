Welcome to the S1EM wiki!


![20210518_v1d1an_bg1--white](https://user-images.githubusercontent.com/18678787/119020235-49428680-b99e-11eb-8621-935a62b966e1.png)



This project is a SIEM with SIRP and Threat Intel,all in one.

Solution work with CentOS 7 and kernel 5 ( For Auditbeat ), and docker.

Inside the solution:

* Elasticsearch
* Kibana
* Filebeat
* Logstash
* Metricbeat
* Auditbeat
* Elastalert
* TheHive
* Cortex
* MISP
* OpenCTI
* Suricata 5
* Zeek 3
* FleetDm
* StoQ
* Heimdall
* Traefik

Note: Cortex v3.1 use ELK connector and the OpenCTI v4 connector

# Prerequisites

## Physical

### For testing:

You must have: 
* 12 Go Ram
* 75 Go DD
* 8 cpu
* 1 network for monitoring

### For production:

You must have: 
* 32 Go Ram
* More than 75 Go DD
* 8 cpu
* 1 network for monitoring

# Guides
- [Installation Guide](installation/install-guide.md)
- [Upgrade guide](upgrade/upgrade-guide.md)
- [Configuration Guide](configuration/configuration-guide.md)
- [Access Guide](Access/access-guide.md)
- [Detection Guide](detection/detection-guide.md)
- [Architecture Guide](architecture/architecture-guide.md)
- [Troubleshooting Guide](trobleshooting/troubleshooting-guide.md)
