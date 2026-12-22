# DomainAvailabilityResponseV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | [optional] 
**availability** | **str** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**lifecycle_stage** | **str** | UNAVAILABLE domains only: registered, expired, redemption, pending_delete or restricted. See DomainAvailabilityItemV3. | [optional] 
**expiry_date** | **str** | UNAVAILABLE domains only. The expiry date from the live WHOIS record. | [optional] 
**domain_status** | **List[str]** | UNAVAILABLE domains only. The record&#39;s status codes, in lower case. | [optional] 
**message** | **str** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 
**domain_available_response** | [**List[DomainAvailabilityItemV3]**](DomainAvailabilityItemV3.md) | Returned instead of domain and availability when sug&#x3D;true. | [optional] 

## Example

```python
from whoisfreaks.models.domain_availability_response_v3 import DomainAvailabilityResponseV3

# TODO update the JSON string below
json = "{}"
# create an instance of DomainAvailabilityResponseV3 from a JSON string
domain_availability_response_v3_instance = DomainAvailabilityResponseV3.from_json(json)
# print the JSON string representation of the object
print(DomainAvailabilityResponseV3.to_json())

# convert the object into a dict
domain_availability_response_v3_dict = domain_availability_response_v3_instance.to_dict()
# create an instance of DomainAvailabilityResponseV3 from a dict
domain_availability_response_v3_from_dict = DomainAvailabilityResponseV3.from_dict(domain_availability_response_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


