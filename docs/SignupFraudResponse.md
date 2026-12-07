# SignupFraudResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**request_id** | **str** | ID of this check. Quote it when you contact support about a result. | [optional] 
**verdict** | **str** | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. | [optional] 
**risk_score** | **int** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. | [optional] 
**risk_level** | **str** | low (0 to 39), medium (40 to 69) or high (70 to 100). | [optional] 
**reasons** | [**List[SignupFraudReason]**](SignupFraudReason.md) | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. | [optional] 
**email** | [**SignupFraudEmail**](SignupFraudEmail.md) |  | [optional] 
**domain** | [**SignupFraudDomain**](SignupFraudDomain.md) |  | [optional] 
**ip** | [**SignupFraudIp**](SignupFraudIp.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_response import SignupFraudResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudResponse from a JSON string
signup_fraud_response_instance = SignupFraudResponse.from_json(json)
# print the JSON string representation of the object
print(SignupFraudResponse.to_json())

# convert the object into a dict
signup_fraud_response_dict = signup_fraud_response_instance.to_dict()
# create an instance of SignupFraudResponse from a dict
signup_fraud_response_from_dict = SignupFraudResponse.from_dict(signup_fraud_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


