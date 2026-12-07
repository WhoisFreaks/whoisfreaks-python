# TyposquatSubdomainsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **bool** |  | [optional] 
**total_records** | **int** |  | [optional] 
**current_page** | **int** |  | [optional] 
**total_pages** | **int** |  | [optional] 
**has_next_page** | **bool** |  | [optional] 
**next_page_token** | **str** |  | [optional] 
**subdomains** | [**List[TyposquatSubdomain]**](TyposquatSubdomain.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.typosquat_subdomains_response import TyposquatSubdomainsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TyposquatSubdomainsResponse from a JSON string
typosquat_subdomains_response_instance = TyposquatSubdomainsResponse.from_json(json)
# print the JSON string representation of the object
print(TyposquatSubdomainsResponse.to_json())

# convert the object into a dict
typosquat_subdomains_response_dict = typosquat_subdomains_response_instance.to_dict()
# create an instance of TyposquatSubdomainsResponse from a dict
typosquat_subdomains_response_from_dict = TyposquatSubdomainsResponse.from_dict(typosquat_subdomains_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


