## Logs from DRIP

Calls to DRIP are blocking. Some of these calls may take a long time to complete therefore it is useful to have some feedback on the progress of the call. 
This endpoint acts as a LIFO queue. Log events are send from the DRIP components and each time a user makes a call she receives one log event at the time. If no event is on the queue there is no response. 
To get a log event:

```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/logs | jq .
```

## Logs from Applications
Get log aggregation:
```
  