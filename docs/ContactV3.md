# ContactV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**id_type** | **str** |  | [optional] 
**handle** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**street** | **str** |  | [optional] 
**city** | **str** |  | [optional] 
**state** | **str** |  | [optional] 
**zip_code** | **str** |  | [optional] 
**country_name** | **str** |  | [optional] 
**country_code** | **str** |  | [optional] 
**email_address** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**fax** | **str** |  | [optional] 
**mailing_address** | **str** |  | [optional] 

## Example

```python
from whoisfreaks.models.contact_v3 import ContactV3

# TODO update the JSON string below
json = "{}"
# create an instance of ContactV3 from a JSON string
contact_v3_instance = ContactV3.from_json(json)
# print the JSON string representation of the object
print(ContactV3.to_json())

# convert the object into a dict
contact_v3_dict = contact_v3_instance.to_dict()
# create an instance of ContactV3 from a dict
contact_v3_from_dict = ContactV3.from_dict(contact_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


