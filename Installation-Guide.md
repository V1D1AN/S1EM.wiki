# Prerequisites

Solution works with Linux and docker. <br />
For CentOS 7, you must use kernel 5 ( For Auditbeat )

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

# Installation

```
git clone https://github.com/V1D1AN/S1EM.git
cd S1EM
```

Edit the file "env.sample" and change the password for "elastic". <br />
Change the account and the password of "OpenCTI".

After, run the command:
```
bash 01_deploy.sh
```

On Linux, add this entry in your /etc/hosts file to access to this solution.
```
# vi /etc/hosts
XXX.XXX.XXX.XXX    s1em.cyber.local
```

On Windows, add this entry in your hosts file to access to this solution.
```
# notepad C:\Windows\System32\drivers\etc\hosts
XXX.XXX.XXX.XXX    s1em.cyber.local
```