# **pfSense truncates suricata messages.**

## Reference RFC5424 and RFC3164

# Step 1


In the Suricata configuration, change the EVE output from Syslog to File. This will start writing logs to a local file on your pfSense system, which we can then use Syslog-NG to read and forward on.


![](https://raw.githubusercontent.com/vlsoft/pfelk/master/Images/wiki/pfSense-Suricata%232.png)