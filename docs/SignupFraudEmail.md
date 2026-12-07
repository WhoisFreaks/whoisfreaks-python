# SignupFraudEmail

What the address itself shows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The address as sent. | [optional] 
**normalized** | **str** | The address with +tags removed (and dots removed for Gmail). | [optional] 
**is_free_provider** | **bool** | The domain is a free mail provider such as Gmail or Outlook. | [optional] 
**is_disposable** | **bool** | The domain is a disposable or temporary email service. | [optional] 
**is_role** | **bool** | Role or shared address (admin@, info@, support@...). | [optional] 
**is_subaddressed** | **bool** | The address uses a +tag. | [optional] 
**is_relay** | **bool** | Privacy relay or alias, such as Apple Hide My Email. | [optional] 
**username_random_score** | **float** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional] 
**did_you_mean** | **str** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional] 
**deliverability** | **str** | Result of the mailbox check. Present only when the mailbox was checked. | [optional] 
**is_catch_all** | **bool** | The domain accepts mail for any address. Mailbox check only. | [optional] 
**is_mailbox_full** | **bool** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional] 

## Example

```python
from whoisfreaks.models.signup_fraud_email import SignupFraudEmail

# TODO update the JSON string below
json = "{}"
# create an instance of SignupFraudEmail from a JSON string
signup_fraud_email_instance = SignupFraudEmail.from_json(json)
# print the JSON string representation of the object
print(SignupFraudEmail.to_json())

# convert the object into a dict
signup_fraud_email_dict = signup_fraud_email_instance.to_dict()
# create an instance of SignupFraudEmail from a dict
signup_fraud_email_from_dict = SignupFraudEmail.from_dict(signup_fraud_email_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


