# ReverseWhoisV3Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **bool** |  | [optional] 
**total_records** | **int** | Approximate number of distinct matching domains | [optional] 
**current_page** | **int** |  | [optional] 
**total_pages** | **int** |  | [optional] 
**has_next_page** | **bool** | True when nextPageToken is set. The page after the last full page can come back empty. | [optional] 
**next_page_token** | **str** | Pass as pageToken to get the next page | [optional] 
**data** | [**List[WhoisRecordV3]**](WhoisRecordV3.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.reverse_whois_v3_response import ReverseWhoisV3Response

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseWhoisV3Response from a JSON string
reverse_whois_v3_response_instance = ReverseWhoisV3Response.from_json(json)
# print the JSON string representation of the object
print(ReverseWhoisV3Response.to_json())

# convert the object into a dict
reverse_whois_v3_response_dict = reverse_whois_v3_response_instance.to_dict()
# create an instance of ReverseWhoisV3Response from a dict
reverse_whois_v3_response_from_dict = ReverseWhoisV3Response.from_dict(reverse_whois_v3_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


