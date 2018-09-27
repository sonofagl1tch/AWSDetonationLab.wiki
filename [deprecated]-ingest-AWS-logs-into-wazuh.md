# ingest AWS logs into wazuh
1. ssh wazuh
2. sudo yum install python-pip -y
3. Sudo pip install boto3
4. vim /var/ossec/etc/ossec.conf
```
<wodle name="aws-s3">
  <disabled>no</disabled>
  <interval>10m</interval>
  <run_on_start>no</run_on_start>
  <skip_on_error>no</skip_on_error>
  <bucket type="cloudtrail">
    <name>wazuh-cloudtrail</name>
    <access_key>insert_access_key</access_key>
    <secret_key>insert_secret_key</secret_key>
  </bucket>
</wodle>
```
alternative authentication options: https://documentation.wazuh.com/current/amazon/installation.html#authenticating-options

5. /var/ossec/bin/ossec-control restart
6. confirm logs are being ingested
  - grep -i aws /var/ossec/logs/ossec.log