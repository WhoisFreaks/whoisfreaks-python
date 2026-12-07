# DnsEntryV22

DNS entry as returned from v2.2 onwards. The single queryTime of earlier versions is replaced by the firstSeen and lastSeen pair.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | [optional] 
**ip_address** | **str** |  | [optional] 
**first_seen** | **str** | Date the record was first observed (yyyy-MM-dd) | [optional] 
**last_seen** | **str** | Date the record was last observed (yyyy-MM-dd) | [optional] 
**status** | **bool** |  | [optional] 
**domain_registered** | **bool** |  | [optional] 
**dns_types** | **object** |  | [optional] 
**dns_records** | [**List[DnsRecord]**](DnsRecord.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.dns_entry_v22 import DnsEntryV22

# TODO update the JSON string below
json = "{}"
# create an instance of DnsEntryV22 from a JSON string
dns_entry_v22_instance = DnsEntryV22.from_json(json)
# print the JSON string representation of the object
print(DnsEntryV22.to_json())

# convert the object into a dict
dns_entry_v22_dict = dns_entry_v22_instance.to_dict()
# create an instance of DnsEntryV22 from a dict
dns_entry_v22_from_dict = DnsEntryV22.from_dict(dns_entry_v22_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


