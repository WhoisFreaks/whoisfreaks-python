# ContactDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | What the value is. | [optional] 
**value** | **str** | The email address in lowercase, or the phone or fax number in E.164 form. | [optional] 
**source_page** | **str** | A page of the site the value was found on. | [optional] 
**first_seen** | **date** | Date of the first crawl the value was seen in. | [optional] 
**last_seen** | **date** | Date of the latest crawl the value was seen in. An old date means the site may no longer show it. | [optional] 

## Example

```python
from whoisfreaks.models.contact_detail import ContactDetail

# TODO update the JSON string below
json = "{}"
# create an instance of ContactDetail from a JSON string
contact_detail_instance = ContactDetail.from_json(json)
# print the JSON string representation of the object
print(ContactDetail.to_json())

# convert the object into a dict
contact_detail_dict = contact_detail_instance.to_dict()
# create an instance of ContactDetail from a dict
contact_detail_from_dict = ContactDetail.from_dict(contact_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


