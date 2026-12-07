# ReverseDnsResponseV23


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_records** | **int** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] 
**total_records_capped** | **bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 only. | [optional] 
**total_pages** | **int** |  | [optional] 
**current_page** | **int** |  | [optional] 
**reverse_dns_records** | [**List[DnsEntryV22]**](DnsEntryV22.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.reverse_dns_response_v23 import ReverseDnsResponseV23

# TODO update the JSON string below
json = "{}"
# create an instance of ReverseDnsResponseV23 from a JSON string
reverse_dns_response_v23_instance = ReverseDnsResponseV23.from_json(json)
# print the JSON string representation of the object
print(ReverseDnsResponseV23.to_json())

# convert the object into a dict
reverse_dns_response_v23_dict = reverse_dns_response_v23_instance.to_dict()
# create an instance of ReverseDnsResponseV23 from a dict
reverse_dns_response_v23_from_dict = ReverseDnsResponseV23.from_dict(reverse_dns_response_v23_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


