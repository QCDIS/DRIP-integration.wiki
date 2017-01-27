# Planner REST API
Operation: Execute planning for specified components description files.
```
URL: http://$REST_SERVER:8080/REST_Provisioner/switch/plan/planning
```
Input parameter (XML String):

```XML
<plan>
 	<user>test</user>
 	<pwd>1234</pwd>
 	<file>sdffds\nsdf\n</file>
 </plan>
```
Output parameter (XML String):
1. 
```XML
<result>
 	<status>Fail</status>
 	<info>$REASON</info>
 </result>
```
2. 
```XML
<result>
 	<status>Success</status>
 	<info>$INFO</info>
<file name=”” level=”1”>$Planned_tosca_file_a</file>
<file name=”” level=”0”>$Planned_tosca_file_all</file>
 </result>
```


