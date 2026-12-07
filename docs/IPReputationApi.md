# whoisfreaks.IPReputationApi

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_ip_reputation**](IPReputationApi.md#bulk_ip_reputation) | **POST** /v1.0/security | Bulk IP Reputation
[**bulk_ip_reputation_v2**](IPReputationApi.md#bulk_ip_reputation_v2) | **POST** /v2.0/security | Bulk IP Reputation (v2.0)
[**ip_reputation**](IPReputationApi.md#ip_reputation) | **GET** /v1.0/security | IP Reputation Lookup
[**ip_reputation_v2**](IPReputationApi.md#ip_reputation_v2) | **GET** /v2.0/security | IP Reputation Lookup (v2.0)


# **bulk_ip_reputation**
> List[IpReputationResponse] bulk_ip_reputation(bulk_geolocation_request)

Bulk IP Reputation

Up to 100 IPs.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.bulk_geolocation_request import BulkGeolocationRequest
from whoisfreaks.models.ip_reputation_response import IpReputationResponse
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
    api_instance = whoisfreaks.IPReputationApi(api_client)
    bulk_geolocation_request = whoisfreaks.BulkGeolocationRequest() # BulkGeolocationRequest | 

    try:
        # Bulk IP Reputation
        api_response = api_instance.bulk_ip_reputation(bulk_geolocation_request)
        print("The response of IPReputationApi->bulk_ip_reputation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IPReputationApi->bulk_ip_reputation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_geolocation_request** | [**BulkGeolocationRequest**](BulkGeolocationRequest.md)|  | 

### Return type

[**List[IpReputationResponse]**](IpReputationResponse.md)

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

# **bulk_ip_reputation_v2**
> List[IpReputationResponse] bulk_ip_reputation_v2(bulk_ip_reputation_v2_request)

Bulk IP Reputation (v2.0)

Up to 100 IPs, returning the same entry as GET /v2.0/security for each one. An invalid IP returns an error object for that entry only; the rest are still returned. 1 credit per IP.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.bulk_ip_reputation_v2_request import BulkIpReputationV2Request
from whoisfreaks.models.ip_reputation_response import IpReputationResponse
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
    api_instance = whoisfreaks.IPReputationApi(api_client)
    bulk_ip_reputation_v2_request = {"ips":["1.1.1.1","2.2.2.2","8.8.8.8"]} # BulkIpReputationV2Request | 

    try:
        # Bulk IP Reputation (v2.0)
        api_response = api_instance.bulk_ip_reputation_v2(bulk_ip_reputation_v2_request)
        print("The response of IPReputationApi->bulk_ip_reputation_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IPReputationApi->bulk_ip_reputation_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_ip_reputation_v2_request** | [**BulkIpReputationV2Request**](BulkIpReputationV2Request.md)|  | 

### Return type

[**List[IpReputationResponse]**](IpReputationResponse.md)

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

# **ip_reputation**
> IpReputationResponse ip_reputation(ip)

IP Reputation Lookup

Threat intel for IP: VPN, proxy, Tor, bots. 1 credit.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.ip_reputation_response import IpReputationResponse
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
    api_instance = whoisfreaks.IPReputationApi(api_client)
    ip = '8.8.8.8' # str | 

    try:
        # IP Reputation Lookup
        api_response = api_instance.ip_reputation(ip)
        print("The response of IPReputationApi->ip_reputation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IPReputationApi->ip_reputation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip** | **str**|  | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ip_reputation_v2**
> IpReputationResponse ip_reputation_v2(ip)

IP Reputation Lookup (v2.0)

Same lookup as /v1.0/security on a restructured response. The ASN block moves to the top level as asn, network gains the announced route prefix with the anycast and CDN flags, and the security block uses the newer field names with the added VPN, relay, residential proxy, bot and corporate gateway signals. Note that asn_name, allocation_status, num_of_ipv4_routes, num_of_ipv6_routes and network.company are only in v1.0. 1 credit.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
from whoisfreaks.models.ip_reputation_response import IpReputationResponse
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
    api_instance = whoisfreaks.IPReputationApi(api_client)
    ip = '8.8.8.8' # str | IP address to look up.

    try:
        # IP Reputation Lookup (v2.0)
        api_response = api_instance.ip_reputation_v2(ip)
        print("The response of IPReputationApi->ip_reputation_v2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IPReputationApi->ip_reputation_v2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip** | **str**| IP address to look up. | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

