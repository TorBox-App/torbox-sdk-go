# \DownloadsAPI

All URIs are relative to *https://api.torbox.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetDownloadList**](DownloadsAPI.md#GetDownloadList) | **Get** /v1/api/downloads/mylist | Get Download List
[**ReportDownload**](DownloadsAPI.md#ReportDownload) | **Post** /v1/api/downloads/report | Report Download
[**SearchDownloads**](DownloadsAPI.md#SearchDownloads) | **Get** /v1/api/downloads/search | Search Downloads



## GetDownloadList

> GetDownloadListResponse GetDownloadList(ctx).BypassCache(bypassCache).Offset(offset).Limit(limit).Files(files).Active(active).Cached(cached).Airlocked(airlocked).HasTags(hasTags).Tag(tag).TagMatch(tagMatch).DownloadState(downloadState).Progress(progress).DownloadSpeed(downloadSpeed).Eta(eta).Size(size).Type_(type_).TorrentId(torrentId).UsenetId(usenetId).WebdlId(webdlId).Execute()

Get Download List



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/TorBox-App/torbox-sdk-go/v9"
)

func main() {
	bypassCache := true // bool | Accept cached data only if it is at most 3 seconds old. (optional) (default to false)
	offset := int64(789) // int64 | Determines how many matching items to skip. Default is 0. Optional. (optional) (default to 0)
	limit := int64(789) // int64 | Determines the number of items to recieve per request. Default is 1000. Optional. (optional) (default to 1000)
	files := true // bool | Include each item's `files` and `expires_at`. Default is false, so the list leaves them out unless you set `files=true`. Optional. (optional) (default to false)
	active := true // bool | Shows only active (true) or only inactive (false) downloads. Optional. (optional)
	cached := true // bool | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
	airlocked := true // bool | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. (optional)
	hasTags := true // bool | Shows only downloads with at least one tag (true), or with no tags (false). Optional. (optional)
	tag := []string{"Inner_example"} // []string | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. (optional)
	tagMatch := "tagMatch_example" // string | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional. (optional) (default to "any")
	downloadState := []string{"Inner_example"} // []string | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. (optional)
	progress := []string{"Inner_example"} // []string | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional. (optional)
	downloadSpeed := []string{"Inner_example"} // []string | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
	eta := []string{"Inner_example"} // []string | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional. (optional)
	size := []string{"Inner_example"} // []string | Shows only downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
	type_ := []string{"Type_example"} // []string | Shows only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
	torrentId := []int64{int64(123)} // []int64 | Shows only the torrents with these ids. Repeat it for several ids. Optional. (optional)
	usenetId := []int64{int64(123)} // []int64 | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. (optional)
	webdlId := []int64{int64(123)} // []int64 | Shows only the web downloads with these ids. Repeat it for several ids. Optional. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DownloadsAPI.GetDownloadList(context.Background()).BypassCache(bypassCache).Offset(offset).Limit(limit).Files(files).Active(active).Cached(cached).Airlocked(airlocked).HasTags(hasTags).Tag(tag).TagMatch(tagMatch).DownloadState(downloadState).Progress(progress).DownloadSpeed(downloadSpeed).Eta(eta).Size(size).Type_(type_).TorrentId(torrentId).UsenetId(usenetId).WebdlId(webdlId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DownloadsAPI.GetDownloadList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetDownloadList`: GetDownloadListResponse
	fmt.Fprintf(os.Stdout, "Response from `DownloadsAPI.GetDownloadList`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetDownloadListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bypassCache** | **bool** | Accept cached data only if it is at most 3 seconds old. | [default to false]
 **offset** | **int64** | Determines how many matching items to skip. Default is 0. Optional. | [default to 0]
 **limit** | **int64** | Determines the number of items to recieve per request. Default is 1000. Optional. | [default to 1000]
 **files** | **bool** | Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the list leaves them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [default to false]
 **active** | **bool** | Shows only active (true) or only inactive (false) downloads. Optional. | 
 **cached** | **bool** | Shows only cached (true) or only uncached (false) downloads. Optional. | 
 **airlocked** | **bool** | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. | 
 **hasTags** | **bool** | Shows only downloads with at least one tag (true), or with no tags (false). Optional. | 
 **tag** | **[]string** | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. | 
 **tagMatch** | **string** | How several tags match. &#x60;any&#x60; (the default) needs one of them, &#x60;all&#x60; needs every one. Optional. | [default to &quot;any&quot;]
 **downloadState** | **[]string** | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. | 
 **progress** | **[]string** | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is &#x60;op:number&#x60;. Repeat it to combine comparisons, for example &#x60;progress&#x3D;gte:0.5&amp;progress&#x3D;lt:1&#x60;. Optional. | 
 **downloadSpeed** | **[]string** | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | 
 **eta** | **[]string** | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons, for example &#x60;eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60;. Optional. | 
 **size** | **[]string** | Shows only downloads whose size, in bytes, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | 
 **type_** | **[]string** | Shows only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | 
 **torrentId** | **[]int64** | Shows only the torrents with these ids. Repeat it for several ids. Optional. | 
 **usenetId** | **[]int64** | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. | 
 **webdlId** | **[]int64** | Shows only the web downloads with these ids. Repeat it for several ids. Optional. | 

### Return type

[**GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReportDownload

> ReportDownloadResponse ReportDownload(ctx).DownloadReportQuery(downloadReportQuery).Execute()

Report Download



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/TorBox-App/torbox-sdk-go/v9"
)

func main() {
	downloadReportQuery := *openapiclient.NewDownloadReportQuery(int64(123), openapiclient.DownloadReportReason("not_working"), openapiclient.DownloadReportType("torrent")) // DownloadReportQuery | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DownloadsAPI.ReportDownload(context.Background()).DownloadReportQuery(downloadReportQuery).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DownloadsAPI.ReportDownload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReportDownload`: ReportDownloadResponse
	fmt.Fprintf(os.Stdout, "Response from `DownloadsAPI.ReportDownload`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiReportDownloadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **downloadReportQuery** | [**DownloadReportQuery**](DownloadReportQuery.md) |  | 

### Return type

[**ReportDownloadResponse**](ReportDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchDownloads

> SearchDownloadsResponse SearchDownloads(ctx).Query(query).Offset(offset).Limit(limit).Files(files).Type_(type_).Cached(cached).Tag(tag).Execute()

Search Downloads



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/TorBox-App/torbox-sdk-go/v9"
)

func main() {
	query := "query_example" // string | The words to find in the download's name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required.
	offset := int64(789) // int64 | Determines how many matching items to skip. Default is 0. Optional. (optional) (default to 0)
	limit := int64(789) // int64 | Determines the number of items to receive per request. Default is 1000. Optional. (optional) (default to 1000)
	files := true // bool | Include each item's `files` and `expires_at`. Default is false, so the results leave them out unless you set `files=true`. Optional. (optional) (default to false)
	type_ := []string{"Type_example"} // []string | Searches only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
	cached := true // bool | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
	tag := []string{"Inner_example"} // []string | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DownloadsAPI.SearchDownloads(context.Background()).Query(query).Offset(offset).Limit(limit).Files(files).Type_(type_).Cached(cached).Tag(tag).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DownloadsAPI.SearchDownloads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchDownloads`: SearchDownloadsResponse
	fmt.Fprintf(os.Stdout, "Response from `DownloadsAPI.SearchDownloads`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchDownloadsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **string** | The words to find in the download&#39;s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. | 
 **offset** | **int64** | Determines how many matching items to skip. Default is 0. Optional. | [default to 0]
 **limit** | **int64** | Determines the number of items to receive per request. Default is 1000. Optional. | [default to 1000]
 **files** | **bool** | Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the results leave them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [default to false]
 **type_** | **[]string** | Searches only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | 
 **cached** | **bool** | Shows only cached (true) or only uncached (false) downloads. Optional. | 
 **tag** | **[]string** | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. | 

### Return type

[**SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

