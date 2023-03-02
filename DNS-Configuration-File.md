# DNS Configuration File
This page explains how to set up the DNS configuration file for the application

# Configuration settings

### Variables
Variables can be set in the config file so data does not need to be duplicated. This may be useful for API keys for multiple zones. They must be set only once and must be set before they can be used. 

A variable name is designated by $[NAME]=[VALUE]. A variable may not contain whitespace.

## System configuration 

### ipv4enabled
Does the system and domain have IPv4 support. 

It can have the value of either "TRUE" or "FALSE". It defaults to TRUE.

### ipv6enabled
WARNING: THIS IS EXPERIMENTAL AND NOT TESTED. ENABLING IT MAY CAUSE DAMAGE OR ERRORS. Does the system and domain have IPv6 support. 

It can have the value of either "TRUE" or "FALSE". It defaults to FALSE.

### sendIP
Should the program send the IP address of the system in the email.

It can have the value of either "TRUE" or "FALSE". It defaults to FALSE.

## Zone Configuration
This program can handle multiple DNS zones with different settings for each of them. A DNS zone is started with "!BEGIN DNS ZONE" and ends with "!END DNS ZONE". These must surround the DNS Zone Settings.

### zoneName
What should the program refer to the zone as. This can be any string (no whitespace). It is user defined and used in logs and emails.

### zoneID
What is the Cloudflare DNS Zone ID for this zone. It can be found in the right column of the zones (Domain Name) overview tab.

### zoneKey
What is the Cloudflare API Key needed for this zone. YOU SHOULD NOT USE THE GLOBAL API KEY. Click on the "Get your API token" link below the zone ID. Then you will need to create a token. Use the "Edit Zone DNS" template. Select the zone(s) that you want the API key to cover and continue to summary. Create the token and use the value it gives you in this field.

### listType (OPTIONAL) 
If you would like to exclude some domains from update you may use a list. Please define the list type in this setting.

It can have the value of "ALLOW" or "DENY". It default to DENY.

### list (OPTIONAL)
If you would like to exclude some domains from update you may use a list. Please define the names of the domains you would like to exclude here. This is the www portion of www.example.com for example. 

This list should be comma separated. 

# Example config file
```
#This config file defines the settings for DNS operations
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


#Network Settings
ipv4enabled = [TRUE / FALSE]
#EXPERMENTAL - UNTESTED - MAY CAUSE DAMAGE
#SET TO FALSE TO DISABLE IPv6 SUPPORT
ipv6enabled = [TRUE / FALSE]

#Message settings
sendIP = [TRUE / FALSE]


#DNS Settings

#Zone end identifer
!BEGIN DNS ZONE
zoneName = [ZONE NAME (SET BY USER)]
zoneID = [CLOUDFLARE DNS ZONE ID]
zoneKey = [CLOUDFLARE API KEY]

#Optional (if not set will update all records)
listType = [ALLOW / DENY]
# home, portal for home.example.com, portal.example.com
list = DNS_RECORD_NAME, DNS_RECORD_NAME

#Zone end identifier
!END DNS ZONE

#Add more zones here (remove hashtags)

#!BEGIN DNS ZONE
#Details
#!END DNS ZONE
```