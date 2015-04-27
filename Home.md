# Splunk TA for Fortinet Technology
This is the Splunk Technology Add-On for Fortinet Technologies.  The goal of this technology add-on (TA) is to provide Splunk and Fortinet users with the capability to ingest machine-generated data from various Fortinet products into Splunk Enterprise and the Splunk App for Enterprise Security. TA-fortinet is intended to be compliant with the Splunk Common Information Model(CIM).

This is a TA, which means it is primarily designed to get machine data _into_ Splunk rather than getting it _out of_ Splunk.  Because of that, the TA contains no knowledge objects such as saved searches, reports, alerts, dashboards, etc. 

As this TA matures, we may consider publishing it to [Splunkbase](https://apps.splunk.com) 

## V0.01 - Initial version
This version provides a single source type fortinet:fortigate.  This sourcetype is intended to service FortiGate logs only.  This version is mapped to version 4.2.0 of the Splunk CIM, and is primarily limited to the [Network Traffic](http://docs.splunk.com/Documentation/CIM/latest/User/NetworkTraffic) model at this time.  This version was developed and tested on Splunk Enterprise version 6.2.1 Build 245427 running on 64 bit CentOS Linux version 6.6  using machine data generated from a FortiGate 60D running FortiOS v5.2.3.

## Useful Links
###Splunk
* http://www.splunk.com
* http://docs.splunk.com
* http://apps.splunk.com
* http://docs.splunk.com/Documentation/CIM/latest/User/NetworkTraffic

###Fortinet
* http://www.fortinet.com
* http://docs.fortinet.com
* http://docs.fortinet.com/d/fortios-log-message-reference