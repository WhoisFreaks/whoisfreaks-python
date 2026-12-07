# ResellerContactV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**email_address** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 

## Example

```python
from whoisfreaks.models.reseller_contact_v3 import ResellerContactV3

# TODO update the JSON string below
json = "{}"
# create an instance of ResellerContactV3 from a JSON string
reseller_contact_v3_instance = ResellerContactV3.from_json(json)
# print the JSON string representation of the object
print(ResellerContactV3.to_json())

# convert the object into a dict
reseller_contact_v3_dict = reseller_contact_v3_instance.to_dict()
# create an instance of ResellerContactV3 from a dict
reseller_contact_v3_from_dict = ResellerContactV3.from_dict(reseller_contact_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


