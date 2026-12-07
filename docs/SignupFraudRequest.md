# SignupFraudRequest

Request body for POST /v1.0/signup/fraud.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | The email address typed into your signup form. An invalid address returns 400 and nothing is checked. | 
**ip** | **str** | The IP address the signup request came from, IPv4 or IPv6. Leave it out to skip the IP checks. Private and reserved IPs are not looked up (private_ip). | [optional] 
**country** | **str** | The country the user gave at signup, as a two-letter ISO 3166-1 code (case-insensitive; XK is accepted and UK is read as GB). When ip is also sent and the IP is in a different country, country_mismatch is added. Any other value returns 400. | [optional] 
**deep_search** | **bool** | true also validates the mailbox itself for every domain (exists, catch-all, full). Takes up to 15 seconds instead of 5. Well-established providers such as Gmail and Outlook always get the mailbox check. | [optional] [default to False]

## Example

```python
from whoisfreaks.models.signup_fraud_request import SignupFraudRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudRequest from a JSON string
signup_fraud_request_instance = SignupFraudRequest.from_json(json)
# print the JSON string representation of the object
print(SignupFraudRequest.to_json())

# convert the object into a dict
signup_fraud_request_dict = signup_fraud_request_instance.to_dict()
# create an instance of SignupFraudRequest from a dict
signup_fraud_request_from_dict = SignupFraudRequest.from_dict(signup_fraud_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


