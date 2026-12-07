# SignupFraudIp

What the signup IP shows (IP Reputation). Absent when no ip was sent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The IP as sent. | [optional] 
**is_public** | **bool** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional] 
**country_code** | **str** | ISO 3166-1 alpha-2 country of the IP. | [optional] 
**country_name** | **str** | Country name. | [optional] 
**asn** | **str** | Autonomous system number. | [optional] 
**as_organization** | **str** | Organization that owns the AS. | [optional] 
**as_type** | **str** | Type of network, as reported by the IP Reputation API. | [optional] 
**threat_score** | **int** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional] 
**is_vpn** | **bool** | VPN service. | [optional] 
**is_proxy** | **bool** | Proxy. | [optional] 
**is_residential_proxy** | **bool** | Residential proxy network. | [optional] 
**is_tor** | **bool** | Tor exit node. | [optional] 
**is_relay** | **bool** | Privacy relay egress, such as iCloud Private Relay. | [optional] 
**is_anonymous** | **bool** | Any anonymizer (VPN, proxy, Tor or relay). | [optional] 
**is_known_attacker** | **bool** | Known source of attacks. | [optional] 
**is_bot** | **bool** | Bot activity seen from this IP. | [optional] 
**is_known_good_bot** | **bool** | A known good bot, such as a search engine crawler. | [optional] 
**is_spam** | **bool** | Associated with spam. | [optional] 
**is_cloud_provider** | **bool** | Cloud or hosting provider. | [optional] 
**cloud_provider** | **str** | Name of the cloud provider, when known. | [optional] 
**is_corporate_gateway** | **bool** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_ip import SignupFraudIp

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudIp from a JSON string
signup_fraud_ip_instance = SignupFraudIp.from_json(json)
# print the JSON string representation of the object
print(SignupFraudIp.to_json())

# convert the object into a dict
signup_fraud_ip_dict = signup_fraud_ip_instance.to_dict()
# create an instance of SignupFraudIp from a dict
signup_fraud_ip_from_dict = SignupFraudIp.from_dict(signup_fraud_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


