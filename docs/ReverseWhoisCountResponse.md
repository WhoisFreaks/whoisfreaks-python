# ReverseWhoisCountResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of matching domains. An estimate above 500,000. | [optional] 

## Example

```python
from whoisfreaks.models.reverse_whois_count_response import ReverseWhoisCountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseWhoisCountResponse from a JSON string
reverse_whois_count_response_instance = ReverseWhoisCountResponse.from_json(json)
# print the JSON string representation of the object
print(ReverseWhoisCountResponse.to_json())

# convert the object into a dict
reverse_whois_count_response_dict = reverse_whois_count_response_instance.to_dict()
# create an instance of ReverseWhoisCountResponse from a dict
reverse_whois_count_response_from_dict = ReverseWhoisCountResponse.from_dict(reverse_whois_count_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


