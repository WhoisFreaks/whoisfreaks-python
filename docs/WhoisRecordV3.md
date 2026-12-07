# WhoisRecordV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | [optional] 
**query_time** | **str** | yyyy-MM-dd HH:mm:ss | [optional] 
**secure_dns** | **bool** |  | [optional] 
**domain_handle** | **str** |  | [optional] 
**create_date** | **str** |  | [optional] 
**update_date** | **str** |  | [optional] 
**expiry_date** | **str** |  | [optional] 
**domain_registrar** | [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] 
**reseller_contact** | [**ResellerContactV3**](ResellerContactV3.md) |  | [optional] 
**registrant_contact** | [**ContactV3**](ContactV3.md) |  | [optional] 
**administrative_contact** | [**ContactV3**](ContactV3.md) |  | [optional] 
**technical_contact** | [**ContactV3**](ContactV3.md) |  | [optional] 
**billing_contact** | [**ContactV3**](ContactV3.md) |  | [optional] 
**eligibility_info** | [**EligibilityInfoV3**](EligibilityInfoV3.md) |  | [optional] 
**abuse_contact** | [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] 
**name_servers** | **List[str]** |  | [optional] 
**domain_status** | **List[str]** |  | [optional] 

## Example

```python
from whoisfreaks.models.whois_record_v3 import WhoisRecordV3

# TODO update the JSON string below
json = "{}"
# create an instance of WhoisRecordV3 from a JSON string
whois_record_v3_instance = WhoisRecordV3.from_json(json)
# print the JSON string representation of the object
print(WhoisRecordV3.to_json())

# convert the object into a dict
whois_record_v3_dict = whois_record_v3_instance.to_dict()
# create an instance of WhoisRecordV3 from a dict
whois_record_v3_from_dict = WhoisRecordV3.from_dict(whois_record_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


