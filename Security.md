Access to [EGI Federated Cloud](https://wiki.egi.eu/wiki/EGI_Federated_Cloud) is 
managed by _virtual organizations_ and controled with X509 certificates. 

## Required software

VOMS client is the only additional package required. 

The package comes from EPEL repository (which should have been already enabled by [Cloudify CLI step](Cloudify-CLI) )

```
yum install voms-clients-cpp fetch-crl
```

## Setup EGI trustanchors

Follow the procedure described at [EGI IGTF wiki](https://wiki.egi.eu/wiki/EGI_IGTF_Release)

In a nutshell, _EGI trust anchors_ repository has to be enabled, an "all in one" package installed, and revocation lists refreshed:

```
cd /etc/yum.repos.d/
wget http://repository.egi.eu/sw/production/cas/1/current/repo-files/EGI-trustanchors.repo
yum install ca-policy-egi-core
fetch-crl
```
The last step takes some time and it may complain about some of the CAs. 
Unless the errors refer to CA you will use, they are harmless at this point.

## Obtain X509 certificate and join existing VO

Follow the procedure at [FedCloud Getting started](https://wiki.egi.eu/wiki/Federated_Cloud_user_support#Getting_started).

West-life uses the 
[enmr.eu VO](https://operations-portal.egi.eu/vo/view/voname/enmr.eu) in general, registration should follow the procedure described at [WeNMR website](wenmr.eu).


## Setup VO at the client machine

Appropriate records should be added to /etc/vomses and /etc/grid-security/vomsdir/VONAME/VOMSSERVERNAME.lsc

The specific information is retrieved from
https://VOMSSERVERNAME:8443/voms/VONAME/configuration/configuration.action

In case of enmr.eu VO /etc/vomses should contain:

```
"enmr.eu" "voms2.cnaf.infn.it" "15014" "/C=IT/O=INFN/OU=Host/L=CNAF/CN=voms2.cnaf.infn.it" "enmr.eu"
```

and the matching /etc/grid-security/vomsdir/enmr.eu/voms2.cnaf.infn.it.lsc:

```
/C=IT/O=INFN/OU=Host/L=CNAF/CN=voms2.cnaf.infn.it
/C=IT/O=INFN/CN=INFN Certification Authority
```

## Check the setup

Create a VOMS proxy of the chosen VO, using the key and certificate obtained previously:

```
voms-proxy-init -rfc -voms enmr.eu -key /path/to/userkey.pem -cert /path/to/usercert.pem
```



