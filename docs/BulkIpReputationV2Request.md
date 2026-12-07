# BulkIpReputationV2Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ips** | **List[str]** |  | 

## Example

```python
from whoisfreaks.models.bulk_ip_reputation_v2_request import BulkIpReputationV2Request

# TODO update the JSON string below
json = "{}"
# create an instance of BulkIpReputationV2Request from a JSON string
bulk_ip_reputation_v2_request_instance = BulkIpReputationV2Request.from_json(json)
# print the JSON string representation of the object
print(BulkIpReputationV2Request.to_json())

# convert the object into a dict
bulk_ip_reputation_v2_request_dict = bulk_ip_reputation_v2_request_instance.to_dict()
# create an instance of BulkIpReputationV2Request from a dict
bulk_ip_reputation_v2_request_from_dict = BulkIpReputationV2Request.from_dict(bulk_ip_reputation_v2_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


