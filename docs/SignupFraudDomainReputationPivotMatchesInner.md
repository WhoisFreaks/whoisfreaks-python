# SignupFraudDomainReputationPivotMatchesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pivot** | **str** |  | [optional] 
**pivot_type** | **str** |  | [optional] 
**total_related_threats** | **int** |  | [optional] 
**confidence** | **float** |  | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_domain_reputation_pivot_matches_inner import SignupFraudDomainReputationPivotMatchesInner

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudDomainReputationPivotMatchesInner from a JSON string
signup_fraud_domain_reputation_pivot_matches_inner_instance = SignupFraudDomainReputationPivotMatchesInner.from_json(json)
# print the JSON string representation of the object
print(SignupFraudDomainReputationPivotMatchesInner.to_json())

# convert the object into a dict
signup_fraud_domain_reputation_pivot_matches_inner_dict = signup_fraud_domain_reputation_pivot_matches_inner_instance.to_dict()
# create an instance of SignupFraudDomainReputationPivotMatchesInner from a dict
signup_fraud_domain_reputation_pivot_matches_inner_from_dict = SignupFraudDomainReputationPivotMatchesInner.from_dict(signup_fraud_domain_reputation_pivot_matches_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


