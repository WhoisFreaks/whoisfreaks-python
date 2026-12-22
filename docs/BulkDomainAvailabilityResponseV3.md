# BulkDomainAvailabilityResponseV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bulk_domain_availability_response** | [**List[DomainAvailabilityItemV3]**](DomainAvailabilityItemV3.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.bulk_domain_availability_response_v3 import BulkDomainAvailabilityResponseV3

# TODO update the JSON string below
json = "{}"
# create an instance of BulkDomainAvailabilityResponseV3 from a JSON string
bulk_domain_availability_response_v3_instance = BulkDomainAvailabilityResponseV3.from_json(json)
# print the JSON string representation of the object
print(BulkDomainAvailabilityResponseV3.to_json())

# convert the object into a dict
bulk_domain_availability_response_v3_dict = bulk_domain_availability_response_v3_instance.to_dict()
# create an instance of BulkDomainAvailabilityResponseV3 from a dict
bulk_domain_availability_response_v3_from_dict = BulkDomainAvailabilityResponseV3.from_dict(bulk_domain_availability_response_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


