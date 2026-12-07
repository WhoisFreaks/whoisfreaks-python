# HistoricalDnsResponseV22


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_records** | **int** |  | [optional] 
**total_pages** | **int** |  | [optional] 
**current_page** | **int** |  | [optional] 
**historical_dns_records** | [**List[DnsEntryV22]**](DnsEntryV22.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.historical_dns_response_v22 import HistoricalDnsResponseV22

# TODO update the JSON string below
json = "{}"
# create an instance of HistoricalDnsResponseV22 from a JSON string
historical_dns_response_v22_instance = HistoricalDnsResponseV22.from_json(json)
# print the JSON string representation of the object
print(HistoricalDnsResponseV22.to_json())

# convert the object into a dict
historical_dns_response_v22_dict = historical_dns_response_v22_instance.to_dict()
# create an instance of HistoricalDnsResponseV22 from a dict
historical_dns_response_v22_from_dict = HistoricalDnsResponseV22.from_dict(historical_dns_response_v22_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


