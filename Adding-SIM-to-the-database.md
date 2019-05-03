Once logged in to your EPC core you'll need to add the SIM cards information to the SQL database.

## Connecting to the database

The database username is **hss** and password **hss**

`$ mysql -u hss -p`

The database you need to edit is hss_lte_db

`mysql> use hss_lte_db;`

## Adding SIM information

The following commands input the SIM data to the database. 

**mnc** is your assigned network code

**msin** is 0x followed by the last 10 digits of your IMSI15 code. So for example if your IMSI15 is 244510000000005, your msin is 0x0000000005

1. Change the ’mnc’ to your network code and ‘msin’ value based on the SIM card information.

```
INSERT INTO 'subscriber_profile' VALUES 
(244/*mcc*/,
51/*mnc*/,
0x0000000005/*msin*/,
000000000000/*msisdn*/,
0x000102030405060708090A0B0C0D0E0F/*k*/,
0xBC2BCE2A23BE2FAE32E4F1B4546004F7/*opc*/,
0x000000000000/*sqn*/,0x0000000000000000,
NULL,NULL,NULL,100000,100000,NULL,NULL);
```

2. Change the ’mnc’ to your network code and ‘msin’ value based on the SIM card information.

```
INSERT INTO 'pdn_subscription_ctx' VALUES 
(244/*mcc*/,
51/*mnc*/,
0x0000000005/*msin*/,
0,'iot'/*APN*/,0x00,0x00,0x0000,0x00,0x000000000000000000000000,
100000,100000,9,15,0x00,0x00,NULL/*served party ip address*/);
```

3. Change the ‘imsi’ value based on SIM card information. Change ‘server_addr’ to the public IP address of the VM you have been provided with.

```
INSERT INTO 'mtc_data' VALUES 
(244510000000005/*imsi*/,
"iot_server","195.148.126.XX"/*server_addr*/,
1883/* server_port*/);
```