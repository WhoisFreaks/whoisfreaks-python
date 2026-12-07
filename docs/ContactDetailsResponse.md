# ContactDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** | The hostname that was looked up, lowercased, with a leading www. removed and an internationalized name in its xn-- form. | [optional] 
**page** | **int** | The page returned, starting at 1. | [optional] 
**total_pages** | **int** | Number of pages for the contacts you asked for (all types, or only the type you passed), at up to 100 contacts per page. | [optional] 
**total_emails** | **int** | Number of emails the site has. Left out when type is phone or fax. | [optional] 
**total_phones** | **int** | Number of phone numbers the site has. Left out when type is email or fax. | [optional] 
**total_faxes** | **int** | Number of fax numbers the site has. Left out when type is email or phone. | [optional] 
**contacts** | [**List[ContactDetail]**](ContactDetail.md) | The site&#39;s contacts on this page. Without type, all three types are mixed in a fixed order, so paging never repeats or skips a contact. With type, they are ranked best first. | [optional] 

## Example

```python
from whoisfreaks.models.contact_details_response import ContactDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ContactDetailsResponse from a JSON string
contact_details_response_instance = ContactDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(ContactDetailsResponse.to_json())

# convert the object into a dict
contact_details_response_dict = contact_details_response_instance.to_dict()
# create an instance of ContactDetailsResponse from a dict
contact_details_response_from_dict = ContactDetailsResponse.from_dict(contact_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


