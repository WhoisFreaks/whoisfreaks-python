# whoisfreaks.SignupFraudDetectionApi

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**signup_fraud_check**](SignupFraudDetectionApi.md#signup_fraud_check) | **POST** /v1.0/signup/fraud | Signup Fraud Check


# **signup_fraud_check**
> SignupFraudResponse signup_fraud_check(signup_fraud_request)

Signup Fraud Check

Send the email address from your signup form, and optionally the signup IP and the country the user gave, and get back one decision (allow, review or block), a risk score from 0 to 100 and the reasons behind it. The mailbox, the email's domain (WHOIS, DNS and Domain Reputation) and the IP (IP Reputation) are checked in parallel; the answer comes within 5 seconds, or 15 seconds with deep_search. If one check is slow or fails, the API still answers 200 with a verdict from the checks that completed. Emails and IPs are not stored or logged.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.signup_fraud_request import SignupFraudRequest
from whoisfreaks.models.signup_fraud_response import SignupFraudResponse
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.SignupFraudDetectionApi(api_client)
    signup_fraud_request = {"email":"john.doe+trial3@quickmail-hub.xyz","ip":"185.220.101.4","country":"DE","deep_search":false} # SignupFraudRequest | 

    try:
        # Signup Fraud Check
        api_response = api_instance.signup_fraud_check(signup_fraud_request)
        print("The response of SignupFraudDetectionApi->signup_fraud_check:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SignupFraudDetectionApi->signup_fraud_check: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **signup_fraud_request** | [**SignupFraudRequest**](SignupFraudRequest.md)|  | 

### Return type

[**SignupFraudResponse**](SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Bad request |  -  |
**401** | Invalid API key |  -  |
**408** | The checks did not finish in time |  -  |
**415** | The request body was not sent as application/json |  -  |
**429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

