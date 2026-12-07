# SignupFraudReason


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Stable identifier your systems can key off, e.g. tor_network or disposable_domain. | [optional] 
**severity** | **str** | critical for hard blocks; otherwise from the weight: high (30 or more), medium (15 to 29), low (1 to 14), info (0 or negative). | [optional] 
**weight** | **int** | Points this reason adds to risk_score. Negative for trust signals; 100 for hard blocks. | [optional] 
**description** | **str** | Plain-English explanation of the code. | [optional] 
**evidence** | **str** | The data behind the reason, such as the domain&#39;s creation date or the IP. Omitted when there is nothing to show. | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_reason import SignupFraudReason

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudReason from a JSON string
signup_fraud_reason_instance = SignupFraudReason.from_json(json)
# print the JSON string representation of the object
print(SignupFraudReason.to_json())

# convert the object into a dict
signup_fraud_reason_dict = signup_fraud_reason_instance.to_dict()
# create an instance of SignupFraudReason from a dict
signup_fraud_reason_from_dict = SignupFraudReason.from_dict(signup_fraud_reason_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


