# Mail Configuration File
This page explains how to set up the mail configuration file.

# Configuration Settings

### Variables
Variables can be set in the config file so data does not need to be duplicated. This may be useful for API keys for multiple zones. They must be set only once and must be set before they can be used. 
 
## Mail Server Settings

### server
What is the SMTP mail server the program should connect to. This should be provided by your mail service provider.

### port 
What port should the program use when connecting the the mail server. This is typically 25 for unencrypted SMTP (NOT RECOMMENDED), 587 for TLS and 465 for SSL.

### TLS
Should the program use TLS when connecting to the mail server. Using either TLS or SSL is recommend. 

It can have the value of either "TRUE" or "FALSE". SSL takes precedence over TLS

### SSL
Should the program use SSL when connecting to the mail server. Using either TLS or SSL is recommend. 

It can have the value of either "TRUE" or "FALSE". SSL takes precedence over TLS

## Message Settings

### fromAddress 
The email address that the email should report to originate from.

This must be an address that you control and is registered with you mail provider, otherwise your email is likely to be treated as spam and blocked.

This setting must contain an @ symbol. 

### toAddress
The email address that the email should be sent to. This should be your own email.

This setting must contain an @ symbol. 

## Mail Server Authentication

### key
What is the key or username that the program should logon to the mail server with. Note: This is very unlikely to be the logon you use to access your mail provider.

### secret
What is the secret or password that the program should logon to the mail server with. Note: This is very unlikely to be the logon you use to access your mail provider.



# Example Mail Configuration File
```
#This config file defines the settings for Mail operations
#This config file is designed for DDNSUpdaterService.py and
#associated modules as created by Jacob Gray

#Please enter all settings
#The program will assume defaults if some items are not entered
#But will be forced to exit if some are missing
#Whitespace in any value is not supported and will be removed

#Variables are supported in this config file if they are defined 
#before first use, otherwise they are treated as a literal string
#Variables are defined as shown below
#$[VariableName] = [VariableValue]
#$MultiZoneAPIKey = 123abc

#The program will function without this file but will leave warnings
#in the logs and will not send emails

#I recommend you signup for a service like sendgrid or mailjet for 
#use in this program. The free tier should be more then enough for
#this program


#Mail Server Settings
server = [SERVER ADDRESS]
port = [PORT NUMBER]
#NOTE: if both TLS and SSL are True then SSL will be used
#For security using at least one is recommened if supported
TLS = [TRUE / FALSE]
SSL = [TRUE / FALSE]

#Mail Message Settings
fromAddress = [SEND EMAIL ADDRESS]
toAddress = [RECIPENT EMAIL ADDRESS]

#Mail Auth Settings
key = [STMP KEY / USERNAME]
secret = [STMP SECRET / PASSWORD]

```