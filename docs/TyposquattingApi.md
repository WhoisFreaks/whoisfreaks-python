# whoisfreaks.TyposquattingApi

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**subdomain_typosquatting**](TyposquattingApi.md#subdomain_typosquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup
[**typosquatting**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup


# **subdomain_typosquatting**
> TyposquatSubdomainsResponse subdomain_typosquatting(keyword=keyword, pattern=pattern, page_token=page_token, fetch_size=fetch_size)

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.typosquat_subdomains_response import TyposquatSubdomainsResponse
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
    api_instance = whoisfreaks.TyposquattingApi(api_client)
    keyword = 'paypal' # str | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. (optional)
    pattern = 'paypa*' # str | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. (optional)
    page_token = 'page_token_example' # str | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. (optional)
    fetch_size = 100 # int | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. (optional) (default to 100)

    try:
        # Subdomain Typosquatting Lookup
        api_response = api_instance.subdomain_typosquatting(keyword=keyword, pattern=pattern, page_token=page_token, fetch_size=fetch_size)
        print("The response of TyposquattingApi->subdomain_typosquatting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TyposquattingApi->subdomain_typosquatting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **str**| Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional] 
 **pattern** | **str**| Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional] 
 **page_token** | **str**| Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional] 
 **fetch_size** | **int**| Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional] [default to 100]

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Bad request |  -  |
**401** | Invalid API key |  -  |
**404** | Not found |  -  |
**429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **typosquatting**
> TyposquattingResponse typosquatting(keyword=keyword, pattern=pattern, page_token=page_token)

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.typosquatting_response import TyposquattingResponse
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
    api_instance = whoisfreaks.TyposquattingApi(api_client)
    keyword = 'whoisfreaks' # str |  (optional)
    pattern = 'whois*' # str |  (optional)
    page_token = 'page_token_example' # str |  (optional)

    try:
        # Typosquatting Lookup
        api_response = api_instance.typosquatting(keyword=keyword, pattern=pattern, page_token=page_token)
        print("The response of TyposquattingApi->typosquatting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TyposquattingApi->typosquatting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **str**|  | [optional] 
 **pattern** | **str**|  | [optional] 
 **page_token** | **str**|  | [optional] 

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Bad request |  -  |
**401** | Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

