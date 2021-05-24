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
