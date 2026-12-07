# SslResponseV2


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | [optional] 
**query_time** | **str** | yyyy-MM-dd HH:mm:ss | [optional] 
**ip_address** | **str** | IP address the non-SNI certificates were fetched from | [optional] 
**sni_ssl_certificates** | [**List[SslCertificate]**](SslCertificate.md) |  | [optional] 
**non_sni_ssl_certificates** | [**List[SslCertificate]**](SslCertificate.md) |  | [optional] 
**sni_ssl_raw** | **str** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional] 
**non_sni_ssl_raw** | **str** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional] 

## Example

```python
from whoisfreaks.models.ssl_response_v2 import SslResponseV2

# TODO update the JSON string below
json = "{}"
# create an instance of SslResponseV2 from a JSON string
ssl_response_v2_instance = SslResponseV2.from_json(json)
# print the JSON string representation of the object
print(SslResponseV2.to_json())

# convert the object into a dict
ssl_response_v2_dict = ssl_response_v2_instance.to_dict()
# create an instance of SslResponseV2 from a dict
ssl_response_v2_from_dict = SslResponseV2.from_dict(ssl_response_v2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


