# whoisfreaks.DatabasesStreamingApi

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**stream_domainer_cctld**](DatabasesStreamingApi.md#stream_domainer_cctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV)
[**stream_domainer_cctld_cleaned**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV)
[**stream_domainer_cctld_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_email) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV)
[**stream_domainer_cctld_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_phone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV)
[**stream_domainer_cctld_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV)
[**stream_domainer_cctld_sample**](DatabasesStreamingApi.md#stream_domainer_cctld_sample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV)
[**stream_domainer_dropped**](DatabasesStreamingApi.md#stream_domainer_dropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV)
[**stream_domainer_dropped_backlinks**](DatabasesStreamingApi.md#stream_domainer_dropped_backlinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV)
[**stream_domainer_dropped_backlinks_sample**](DatabasesStreamingApi.md#stream_domainer_dropped_backlinks_sample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV)
[**stream_domainer_dropped_sample**](DatabasesStreamingApi.md#stream_domainer_dropped_sample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV)
[**stream_domainer_expired**](DatabasesStreamingApi.md#stream_domainer_expired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV)
[**stream_domainer_expired_cleaned**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV)
[**stream_domainer_expired_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_email) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV)
[**stream_domainer_expired_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_phone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV)
[**stream_domainer_expired_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV)
[**stream_domainer_expired_sample**](DatabasesStreamingApi.md#stream_domainer_expired_sample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV)
[**stream_domainer_gtld**](DatabasesStreamingApi.md#stream_domainer_gtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV)
[**stream_domainer_gtld_cleaned**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV)
[**stream_domainer_gtld_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_email) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV)
[**stream_domainer_gtld_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_phone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV)
[**stream_domainer_gtld_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV)
[**stream_domainer_gtld_sample**](DatabasesStreamingApi.md#stream_domainer_gtld_sample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV)
[**stream_threat_feed_malware**](DatabasesStreamingApi.md#stream_threat_feed_malware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV)
[**stream_threat_feed_malware_sample**](DatabasesStreamingApi.md#stream_threat_feed_malware_sample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV)
[**stream_threat_feed_phishing**](DatabasesStreamingApi.md#stream_threat_feed_phishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV)
[**stream_threat_feed_phishing_sample**](DatabasesStreamingApi.md#stream_threat_feed_phishing_sample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV)
[**stream_threat_feed_spam**](DatabasesStreamingApi.md#stream_threat_feed_spam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV)
[**stream_threat_feed_spam_sample**](DatabasesStreamingApi.md#stream_threat_feed_spam_sample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV)


# **stream_domainer_cctld**
> str stream_domainer_cctld(var_date, whois=whois, offset=offset, limit=limit)

Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream newly registered ccTLD domains (CSV)
        api_response = api_instance.stream_domainer_cctld(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_cctld_cleaned**
> str stream_domainer_cctld_cleaned(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered ccTLD domains (CSV)
        api_response = api_instance.stream_domainer_cctld_cleaned(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld_cleaned:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_cctld_cleaned_email**
> str stream_domainer_cctld_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered ccTLD domains with an email (CSV)
        api_response = api_instance.stream_domainer_cctld_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld_cleaned_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_cctld_cleaned_phone**
> str stream_domainer_cctld_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered ccTLD domains with a phone (CSV)
        api_response = api_instance.stream_domainer_cctld_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld_cleaned_phone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_phone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_cctld_cleaned_sample**
> str stream_domainer_cctld_cleaned_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of cleaned newly registered ccTLD domains (CSV)
        api_response = api_instance.stream_domainer_cctld_cleaned_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld_cleaned_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_cctld_sample**
> str stream_domainer_cctld_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of newly registered ccTLD domains (CSV)
        api_response = api_instance.stream_domainer_cctld_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_cctld_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_cctld_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_dropped**
> str stream_domainer_dropped(var_date, whois=whois, offset=offset, limit=limit)

Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream dropped domains (CSV)
        api_response = api_instance.stream_domainer_dropped(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_dropped:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_dropped: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_dropped_backlinks**
> str stream_domainer_dropped_backlinks(var_date, whois=whois, offset=offset, limit=limit)

Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream dropped domains with backlinks (CSV)
        api_response = api_instance.stream_domainer_dropped_backlinks(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_dropped_backlinks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_dropped_backlinks_sample**
> str stream_domainer_dropped_backlinks_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of dropped domains with backlinks (CSV)
        api_response = api_instance.stream_domainer_dropped_backlinks_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_dropped_backlinks_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_dropped_sample**
> str stream_domainer_dropped_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of dropped domains (CSV)
        api_response = api_instance.stream_domainer_dropped_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_dropped_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_dropped_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired**
> str stream_domainer_expired(var_date, whois=whois, offset=offset, limit=limit)

Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream expiring domains (CSV)
        api_response = api_instance.stream_domainer_expired(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired_cleaned**
> str stream_domainer_expired_cleaned(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned expiring domains (CSV)
        api_response = api_instance.stream_domainer_expired_cleaned(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired_cleaned:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired_cleaned: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired_cleaned_email**
> str stream_domainer_expired_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned expiring domains with an email (CSV)
        api_response = api_instance.stream_domainer_expired_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired_cleaned_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired_cleaned_phone**
> str stream_domainer_expired_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned expiring domains with a phone (CSV)
        api_response = api_instance.stream_domainer_expired_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired_cleaned_phone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_phone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired_cleaned_sample**
> str stream_domainer_expired_cleaned_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of cleaned expiring domains (CSV)
        api_response = api_instance.stream_domainer_expired_cleaned_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired_cleaned_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_expired_sample**
> str stream_domainer_expired_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of expiring domains (CSV)
        api_response = api_instance.stream_domainer_expired_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_expired_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_expired_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld**
> str stream_domainer_gtld(var_date, whois=whois, offset=offset, limit=limit)

Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream newly registered gTLD domains (CSV)
        api_response = api_instance.stream_domainer_gtld(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld_cleaned**
> str stream_domainer_gtld_cleaned(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered gTLD domains (CSV)
        api_response = api_instance.stream_domainer_gtld_cleaned(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld_cleaned:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld_cleaned_email**
> str stream_domainer_gtld_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered gTLD domains with an email (CSV)
        api_response = api_instance.stream_domainer_gtld_cleaned_email(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld_cleaned_email:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_email: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld_cleaned_phone**
> str stream_domainer_gtld_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)

Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream cleaned newly registered gTLD domains with a phone (CSV)
        api_response = api_instance.stream_domainer_gtld_cleaned_phone(var_date, whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld_cleaned_phone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_phone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld_cleaned_sample**
> str stream_domainer_gtld_cleaned_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of cleaned newly registered gTLD domains (CSV)
        api_response = api_instance.stream_domainer_gtld_cleaned_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld_cleaned_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_domainer_gtld_sample**
> str stream_domainer_gtld_sample(whois=whois, offset=offset, limit=limit)

Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    whois = False # bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to False)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of newly registered gTLD domains (CSV)
        api_response = api_instance.stream_domainer_gtld_sample(whois=whois, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_domainer_gtld_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_domainer_gtld_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to False]
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_malware**
> str stream_threat_feed_malware(var_date, offset=offset, limit=limit)

Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream the daily malware threat feed (CSV)
        api_response = api_instance.stream_threat_feed_malware(var_date, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_malware:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_malware: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_malware_sample**
> str stream_threat_feed_malware_sample(offset=offset, limit=limit)

Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of the malware threat feed (CSV)
        api_response = api_instance.stream_threat_feed_malware_sample(offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_malware_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_malware_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_phishing**
> str stream_threat_feed_phishing(var_date, offset=offset, limit=limit)

Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream the daily phishing threat feed (CSV)
        api_response = api_instance.stream_threat_feed_phishing(var_date, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_phishing:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_phishing: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_phishing_sample**
> str stream_threat_feed_phishing_sample(offset=offset, limit=limit)

Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of the phishing threat feed (CSV)
        api_response = api_instance.stream_threat_feed_phishing_sample(offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_phishing_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_phishing_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_spam**
> str stream_threat_feed_spam(var_date, offset=offset, limit=limit)

Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example

* Api Key Authentication (ApiKeyAuth):

```python
import whoisfreaks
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
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    var_date = '2026-10-01' # date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream the daily spam threat feed (CSV)
        api_response = api_instance.stream_threat_feed_spam(var_date, offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_spam:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_spam: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_date** | **date**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_threat_feed_spam_sample**
> str stream_threat_feed_spam_sample(offset=offset, limit=limit)

Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example


```python
import whoisfreaks
from whoisfreaks.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.whoisfreaks.com
# See configuration.py for a list of all supported configuration parameters.
configuration = whoisfreaks.Configuration(
    host = "https://api.whoisfreaks.com"
)


# Enter a context with an instance of the API client
with whoisfreaks.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = whoisfreaks.DatabasesStreamingApi(api_client)
    offset = 0 # int | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
    limit = 100 # int | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

    try:
        # Stream a sample of the spam threat feed (CSV)
        api_response = api_instance.stream_threat_feed_spam_sample(offset=offset, limit=limit)
        print("The response of DatabasesStreamingApi->stream_threat_feed_spam_sample:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DatabasesStreamingApi->stream_threat_feed_spam_sample: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **int**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Plain CSV text, streamed as the file is read |  -  |
**4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

