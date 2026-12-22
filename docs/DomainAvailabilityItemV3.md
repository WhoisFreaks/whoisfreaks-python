# DomainAvailabilityItemV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | [optional] 
**availability** | **str** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**status** | **bool** | Bulk checks only. Whether this domain&#39;s result was fetched. | [optional] 
**lifecycle_stage** | **str** | UNAVAILABLE domains only. Where the domain is in its lifecycle, read from its live WHOIS record: registered (within its registration period), expired (past its expiry date, in the registrar&#39;s grace period), redemption (deleted by the registrar, still restorable for a fee), pending_delete (no longer restorable, deleted by the registry within about 5 days) or restricted (reserved, blocked or not open for registration). | [optional] 
**expiry_date** | **str** | UNAVAILABLE domains only. The expiry date from the live WHOIS record (the registry&#39;s when the registrar gives none). Left out when the record has none. | [optional] 
**domain_status** | **List[str]** | UNAVAILABLE domains only. The record&#39;s status codes, registrar and registry together, in lower case (clienttransferprohibited, redemptionperiod, pendingdelete). | [optional] 
**message** | **str** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 

## Example

```python
from whoisfreaks.models.domain_availability_item_v3 import DomainAvailabilityItemV3

# TODO update the JSON string below
json = "{}"
# create an instance of DomainAvailabilityItemV3 from a JSON string
domain_availability_item_v3_instance = DomainAvailabilityItemV3.from_json(json)
# print the JSON string representation of the object
print(DomainAvailabilityItemV3.to_json())

# convert the object into a dict
domain_availability_item_v3_dict = domain_availability_item_v3_instance.to_dict()
# create an instance of DomainAvailabilityItemV3 from a dict
domain_availability_item_v3_from_dict = DomainAvailabilityItemV3.from_dict(domain_availability_item_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


