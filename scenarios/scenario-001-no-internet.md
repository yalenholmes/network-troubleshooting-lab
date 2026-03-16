# Scenario 001: Testing Internet Connectivity

## Problem

Verify that the Ubuntu virtual machine has internet connectivity.

## Investigation Steps

1. Checked network interface configuration

Command used:

ip a

2. Tested connectivity to external host

Command used:

ping -c 4 google.com

3. Checked system routing table

Command used:

ip route

4. Tested DNS resolution

Command used:

nslookup google.com

## Result

The VM successfully resolved DNS and reached external hosts.

## What I Learned

- Network troubleshooting typically begins with verifying IP configuration
- Ping helps confirm connectivity
- DNS tools verify name resolution