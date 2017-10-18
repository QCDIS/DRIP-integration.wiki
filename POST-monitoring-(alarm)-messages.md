
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"date\": \"$DATE\",\"time\": \"$TIME\",\"metric_name\":\"$METRIC_NAME\",\"subid\":\"$SUBID\",\"value\":\"$VALUE\"},\"message_type\":\"$MESSAGE_TYPE\"}" $HOST/drip-api//user/v1.0/monitorring_message/
```