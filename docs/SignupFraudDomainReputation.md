# SignupFraudDomainReputation

Summary of the Domain Reputation API for this domain. Absent when the lookup was skipped or did not answer in time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | **str** | Domain Reputation verdict. | [optional] 
**severity** | **str** | Severity of the main threat. | [optional] 
**confidence** | **float** | Confidence of the verdict, 0 to 1. | [optional] 
**trust_score** | **int** | 0 to 100; higher is more trustworthy. | [optional] 
**trust_band** | **str** | Band of trust_score. | [optional] 
**is_dga** | **bool** | The name looks algorithmically generated. | [optional] 
**dga_score** | **float** | 0 to 1 DGA likelihood. | [optional] 
**threat_types** | **List[str]** | Threat categories matched, such as phishing or spam. | [optional] 
**pivot_matches** | [**List[SignupFraudDomainReputationPivotMatchesInner]**](SignupFraudDomainReputationPivotMatchesInner.md) | Infrastructure shared with known malicious domains. | [optional] 
**recommended_action** | **str** | Domain Reputation&#39;s own recommendation. | [optional] 
**deliverability_score** | **int** | Email setup score, 0 to 100. | [optional] 
**deliverability_grade** | **str** | Grade of deliverability_score. | [optional] 
**dkim_found** | **bool** | A DKIM selector was found. | [optional] 
**why_flagged** | **List[str]** | Human-readable reasons from Domain Reputation. | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_domain_reputation import SignupFraudDomainReputation

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudDomainReputation from a JSON string
signup_fraud_domain_reputation_instance = SignupFraudDomainReputation.from_json(json)
# print the JSON string representation of the object
print(SignupFraudDomainReputation.to_json())

# convert the object into a dict
signup_fraud_domain_reputation_dict = signup_fraud_domain_reputation_instance.to_dict()
# create an instance of SignupFraudDomainReputation from a dict
signup_fraud_domain_reputation_from_dict = SignupFraudDomainReputation.from_dict(signup_fraud_domain_reputation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


