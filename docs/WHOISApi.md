# whoisfreaks.WHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_whois**](WHOISApi.md#bulk_whois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup
[**whois_history**](WHOISApi.md#whois_history) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain
[**whois_live**](WHOISApi.md#whois_live) | **GET** /v2.0/whois/live | Live WHOIS Lookup
[**whois_reverse**](WHOISApi.md#whois_reverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company
[**whois_reverse_count**](WHOISApi.md#whois_reverse_count) | **GET** /v2.0/whois/reverse/count | Count reverse WHOIS matches
[**whois_reverse_v3**](WHOISApi.md#whois_reverse_v3) | **GET** /v3.0/whois/reverse | Reverse WHOIS lookup by email (v3.0)


# **bulk_whois**
> BulkWhoisResponse bulk_whois(bulk_whois_request, format=format)

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.bulk_whois_request import BulkWhoisRequest
from whoisfreaks.models.bulk_whois_response import BulkWhoisResponse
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    bulk_whois_request = whoisfreaks.BulkWhoisRequest() # BulkWhoisRequest | 
    format = json # str |  (optional) (default to json)

    try:
        # Bulk WHOIS Lookup
        api_response = api_instance.bulk_whois(bulk_whois_request, format=format)
        print("The response of WHOISApi->bulk_whois:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->bulk_whois: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_whois_request** | [**BulkWhoisRequest**](BulkWhoisRequest.md)|  | 
 **format** | **str**|  | [optional] [default to json]

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whois_history**
> WhoisHistoricalResponse whois_history(domain_name, format=format)

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.whois_historical_response import WhoisHistoricalResponse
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    domain_name = 'whoisfreaks.com' # str | Domain to fetch historical WHOIS records for
    format = 'format_example' # str |  (optional)

    try:
        # Historical WHOIS records for a domain
        api_response = api_instance.whois_history(domain_name, format=format)
        print("The response of WHOISApi->whois_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->whois_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_name** | **str**| Domain to fetch historical WHOIS records for | 
 **format** | **str**|  | [optional] 

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Historical WHOIS records |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whois_live**
> WhoisResponse whois_live(domain_name, format=format)

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.whois_response import WhoisResponse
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    domain_name = 'whoisfreaks.com' # str | 
    format = json # str |  (optional) (default to json)

    try:
        # Live WHOIS Lookup
        api_response = api_instance.whois_live(domain_name, format=format)
        print("The response of WHOISApi->whois_live:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->whois_live: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_name** | **str**|  | 
 **format** | **str**|  | [optional] [default to json]

### Return type

[**WhoisResponse**](WhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**401** | Invalid API key |  -  |
**404** | Not found |  -  |
**429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whois_reverse**
> ReverseWhoisResponse whois_reverse(keyword=keyword, page=page, format=format, email=email, owner=owner, company=company, mode=mode, exact=exact)

Reverse WHOIS lookup by keyword, email, owner or company

Find every domain whose WHOIS record carries a keyword, email, owner name or company. Pass exactly one of keyword, email, owner or company. Results are paginated 100 domains per page.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.reverse_whois_response import ReverseWhoisResponse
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    keyword = 'whoisfreaks' # str | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional)
    page = 1 # int | Page number (optional)
    format = 'format_example' # str |  (optional)
    email = 'email_example' # str | Email address in the WHOIS record, matched exactly or as a regex. (optional)
    owner = 'owner_example' # str | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
    company = 'company_example' # str | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
    mode = default # str | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name. (optional) (default to default)
    exact = False # bool | Set true to match keyword, owner or company exactly. Defaults to false. (optional) (default to False)

    try:
        # Reverse WHOIS lookup by keyword, email, owner or company
        api_response = api_instance.whois_reverse(keyword=keyword, page=page, format=format, email=email, owner=owner, company=company, mode=mode, exact=exact)
        print("The response of WHOISApi->whois_reverse:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->whois_reverse: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **str**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] 
 **page** | **int**| Page number | [optional] 
 **format** | **str**|  | [optional] 
 **email** | **str**| Email address in the WHOIS record, matched exactly or as a regex. | [optional] 
 **owner** | **str**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **company** | **str**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **mode** | **str**| default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [optional] [default to default]
 **exact** | **bool**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to False]

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Reverse WHOIS results (paginated) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whois_reverse_count**
> ReverseWhoisCountResponse whois_reverse_count(keyword=keyword, email=email, owner=owner, company=company, mode=mode, exact=exact, includes=includes, format=format)

Count reverse WHOIS matches

Count the domains a reverse WHOIS search by keyword, email, owner or company would return, without fetching them. Pass exactly one of keyword, email, owner or company. Above 500,000 matches the count is an estimate. 5 credits per call.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.reverse_whois_count_response import ReverseWhoisCountResponse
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    keyword = 'whoisfreaks' # str | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional)
    email = 'email_example' # str | Email address in the WHOIS record, matched exactly or with * as a wildcard. (optional)
    owner = 'owner_example' # str | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
    company = 'company_example' # str | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
    mode = default # str | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. (optional) (default to default)
    exact = False # bool | Set true to match keyword, owner or company exactly. Defaults to false. (optional) (default to False)
    includes = 'registrant' # str | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode=mini. (optional) (default to 'registrant')
    format = json # str |  (optional) (default to json)

    try:
        # Count reverse WHOIS matches
        api_response = api_instance.whois_reverse_count(keyword=keyword, email=email, owner=owner, company=company, mode=mode, exact=exact, includes=includes, format=format)
        print("The response of WHOISApi->whois_reverse_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->whois_reverse_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **str**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] 
 **email** | **str**| Email address in the WHOIS record, matched exactly or with * as a wildcard. | [optional] 
 **owner** | **str**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **company** | **str**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **mode** | **str**| Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. | [optional] [default to default]
 **exact** | **bool**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to False]
 **includes** | **str**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode&#x3D;mini. | [optional] [default to &#39;registrant&#39;]
 **format** | **str**|  | [optional] [default to json]

### Return type

[**ReverseWhoisCountResponse**](ReverseWhoisCountResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Number of matching domains |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whois_reverse_v3**
> ReverseWhoisV3Response whois_reverse_v3(email, includes=includes, page_token=page_token, format=format)

Reverse WHOIS lookup by email (v3.0)

Find every domain whose WHOIS contacts carry an email address, from the search index. Results come 50 domains per page; pass nextPageToken from one response as pageToken to get the next page. totalRecords is approximate. 5 credits per page.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.reverse_whois_v3_response import ReverseWhoisV3Response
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
    api_instance = whoisfreaks.WHOISApi(api_client)
    email = 'admin@example.com' # str | Email address to search for, matched exactly or with * as a wildcard.
    includes = 'registrant' # str | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. (optional) (default to 'registrant')
    page_token = 'page_token_example' # str | nextPageToken from the previous response. Leave out for the first page. (optional)
    format = json # str |  (optional) (default to json)

    try:
        # Reverse WHOIS lookup by email (v3.0)
        api_response = api_instance.whois_reverse_v3(email, includes=includes, page_token=page_token, format=format)
        print("The response of WHOISApi->whois_reverse_v3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WHOISApi->whois_reverse_v3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email** | **str**| Email address to search for, matched exactly or with * as a wildcard. | 
 **includes** | **str**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. | [optional] [default to &#39;registrant&#39;]
 **page_token** | **str**| nextPageToken from the previous response. Leave out for the first page. | [optional] 
 **format** | **str**|  | [optional] [default to json]

### Return type

[**ReverseWhoisV3Response**](ReverseWhoisV3Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Reverse WHOIS results (cursor paginated) |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

