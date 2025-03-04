# Definition:
https://testdrive.polarion.com/polarion/sdk/doc/rest/index.html

# User Guide:
https://docs.sw.siemens.com/en-US/doc/230235217/PL20240424963191224.polarion_help_sc.xid2134849/xid2134871

# REST Principles
* get: to retrieve info
* post: to create info
* patch: to update info

# Example
curl -X GET "https://mms.mithuntraining.com/polarion/rest/v1/projects/henk.broeze/workitems/HB-8426"  -H  "Authorization: Bearer <token>" -H  "Accept: application/json"


curl -X POST "https://mms.mithuntraining.com/polarion/rest/v1/projects/henkdummy/workitems" -H  "Authorization: Bearer {personal_access_token}" -H  "Accept: application/json" -H  "Content-Type: application/json"
