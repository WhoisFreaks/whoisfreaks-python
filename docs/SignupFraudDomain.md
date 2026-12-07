# SignupFraudDomain

What the email's domain shows (WHOIS, DNS and Domain Reputation). For well-established providers only name, is_trusted_provider, is_known_abusive and is_risky_tld are returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The email&#39;s domain. | [optional] 
**is_trusted_provider** | **bool** | Well-established email provider. | [optional] 
**is_known_abusive** | **bool** | Known disposable or abusive email provider (a hard block). | [optional] 
**registered** | **bool** | The domain is registered. | [optional] 
**created_date** | **date** | Registration date. | [optional] 
**updated_date** | **date** | Last update of the registration. | [optional] 
**expiry_date** | **date** | Expiry date. | [optional] 
**age_days** | **int** | Days since registration. | [optional] 
**registrar** | **str** | Registrar name. | [optional] 
**privacy_whois** | **bool** | The registrant is hidden or redacted. | [optional] 
**mx_records** | **List[str]** | The domain&#39;s mail servers. | [optional] 
**mx_provider** | **str** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional] 
**has_null_mx** | **bool** | The domain publishes a null MX and accepts no email (a hard block). | [optional] 
**disposable_mx_host** | **str** | The mail server shared with known disposable services, when one is found. | [optional] 
**has_spf** | **bool** | The domain publishes an SPF record. | [optional] 
**has_dmarc** | **bool** | The domain publishes a DMARC record. | [optional] 
**dmarc_policy** | **str** | The DMARC policy, when DMARC exists. | [optional] 
**is_risky_tld** | **bool** | The TLD is frequently abused. | [optional] 
**is_spam_listed** | **bool** | The domain is listed in spam databases. | [optional] 
**reputation** | [**SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_domain import SignupFraudDomain

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudDomain from a JSON string
signup_fraud_domain_instance = SignupFraudDomain.from_json(json)
# print the JSON string representation of the object
print(SignupFraudDomain.to_json())

# convert the object into a dict
signup_fraud_domain_dict = signup_fraud_domain_instance.to_dict()
# create an instance of SignupFraudDomain from a dict
signup_fraud_domain_from_dict = SignupFraudDomain.from_dict(signup_fraud_domain_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


