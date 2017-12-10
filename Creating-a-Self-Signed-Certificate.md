**Caution - the certificates generated here are not suitable for Production use**

### Intro
I needed to create a SSL certificate for testing a Groovy script against Jira's REST API via a secured connection. It was not a straightforward as I thought it should be and I have documented the steps (an a bit of my method) as an _aid memoire_

Most of the steps are taken from an [IBM Knowledge Base article](https://www.ibm.com/support/knowledgecenter/en/SSWHYP_4.0.0/com.ibm.apimgmt.cmc.doc/task_apionprem_gernerate_self_signed_openSSL.html) as these mostly worked and just needed a final tweak to work with JIRA (or other Tomcat based applications

These instructions create a PKSC12 certificate

1. Create a .certs directory in the application user's home directory

2. Check the ownership of .rnd - if its owned by a user other than the application user then execute 'sudo chown $USER:$USER ~/.rnd'. On the Vagrant image of Ubuntu 16.04, the ownership of the .rnd directory was incorrectly set to root, and the openssl certificate generation failed with "unable to write 'random state'" error

3. Generate the key
    openssl req -newkey rsa:2048 -nodes -keyout jirakey.pem -x509 -days 3650 -out jiracert.pem

4. Check the certificate
    openssl x509 -text -noout -in jiracert.pem

5. 