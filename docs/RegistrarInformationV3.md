# RegistrarInformationV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**id_type** | **str** |  | [optional] 
**iana_id** | **str** |  | [optional] 
**registry_id** | **str** |  | [optional] 
**handle** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**registrar_name** | **str** |  | [optional] 
**normalized_name** | **str** |  | [optional] 
**whois_server** | **str** |  | [optional] 
**rdap_server** | **str** |  | [optional] 
**website_url** | **str** |  | [optional] 
**email_address** | **str** |  | [optional] 
**phone_number** | **str** |  | [optional] 
**authoritative_registry_name** | **str** |  | [optional] 
**organization_number** | **str** |  | [optional] 
**is_sponsor** | **bool** |  | [optional] 

## Example

```python
from whoisfreaks.models.registrar_information_v3 import RegistrarInformationV3

# TODO update the JSON string below
json = "{}"
# create an instance of RegistrarInformationV3 from a JSON string
registrar_information_v3_instance = RegistrarInformationV3.from_json(json)
# print the JSON string representation of the object
print(RegistrarInformationV3.to_json())

# convert the object into a dict
registrar_information_v3_dict = registrar_information_v3_instance.to_dict()
# create an instance of RegistrarInformationV3 from a dict
registrar_information_v3_from_dict = RegistrarInformationV3.from_dict(registrar_information_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


