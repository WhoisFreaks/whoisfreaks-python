# EligibilityInfoV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**type** | **str** |  | [optional] 

## Example

```python
from whoisfreaks.models.eligibility_info_v3 import EligibilityInfoV3

# TODO update the JSON string below
json = "{}"
# create an instance of EligibilityInfoV3 from a JSON string
eligibility_info_v3_instance = EligibilityInfoV3.from_json(json)
# print the JSON string representation of the object
print(EligibilityInfoV3.to_json())

# convert the object into a dict
eligibility_info_v3_dict = eligibility_info_v3_instance.to_dict()
# create an instance of EligibilityInfoV3 from a dict
eligibility_info_v3_from_dict = EligibilityInfoV3.from_dict(eligibility_info_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


