For ubuntu

1. Install Postfix if not already there
sudo apt-get install postfix

2. Install mailutils
sudo apt-get install mailutils

  During installation there will be a prompt for configuration please skip the step

3. Edit the main.cf (create one if not present) under /etc/postfix and add below content

Replace relay host with amazon ses smtp host and port, for gmail this would be smtp.gmail.com:587

[main.cf](<script src="https://gist.github.com/bala1729/ccd81f8f43c06cea8aa6.js"></script>)

4. Create sasl_passwd file and add the smtp user details as below, for gmail this would be the gmail user name and password
email-smtp.us-east-1.amazonaws.com:25 <ses smtp username>:﻿<ses smtp password>

5. Encrypt the sasl_passwd as it contains the username and password by following below step
sudo postmap hash:/etc/postfix/sasl_passwd

If there is a permission denied error for the above command then change the owner of sasl_passwd to postfix by
chown postfix /etc/postfix/sasl_passwd

6. Change the owner of sasl files so postfix can access them
chown postfix /etc/postfix/sasl_passwd*

7. Restart postfix
sudo /etc/init.d/postfix restart

8. Test postfix mail works with the command
echo "body of your email" | mail -s "This is a Subject" -a "From: you@fromemail.com" recipient@toemail.com

# Example scenario for triggering mail

Lets say you want to restart server on OutOfMemory error and alert someone. You could do this with the below script and configuring cron to have this run may be every 5 mins

[autodetect_oom.sh](<script src="https://gist.github.com/bala1729/75811f4a951a70b0077f.js"></script>)