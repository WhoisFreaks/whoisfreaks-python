# TyposquatSubdomain


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subdomain** | **str** | The matching hostname. | [optional] 
**domain** | **str** | The registrable domain the subdomain belongs to. | [optional] 
**status** | **str** | Whether the subdomain is still resolving. | [optional] 
**first_seen** | **str** | Date the subdomain was first seen, in YYYY-MM-DD format. | [optional] 
**last_seen** | **str** | Date the subdomain was last seen, in YYYY-MM-DD format. | [optional] 
**inactive_from** | **str** | Date the subdomain stopped resolving, absent while it is active. | [optional] 

## Example

```python
from whoisfreaks.models.typosquat_subdomain import TyposquatSubdomain

# TODO update the JSON string below
json = "{}"
# create an instance of TyposquatSubdomain from a JSON string
typosquat_subdomain_instance = TyposquatSubdomain.from_json(json)
# print the JSON string representation of the object
print(TyposquatSubdomain.to_json())

# convert the object into a dict
typosquat_subdomain_dict = typosquat_subdomain_instance.to_dict()
# create an instance of TyposquatSubdomain from a dict
typosquat_subdomain_from_dict = TyposquatSubdomain.from_dict(typosquat_subdomain_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


