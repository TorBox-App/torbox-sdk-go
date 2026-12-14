# DownloadReportQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** | The ID of the download to report. Required. | 
**Reason** | [**DownloadReportReason**](DownloadReportReason.md) | Why the download is reported, one of &#x60;not_working&#x60;, &#x60;malware&#x60;, &#x60;copyright&#x60;, &#x60;slow_download&#x60;, &#x60;illicit_content&#x60; or &#x60;missing_files&#x60;. Required. | 
**Comment** | Pointer to **string** | More detail about the problem, at most 500 characters. Accented letters are reduced to their base letter and other characters outside plain ASCII are removed. Optional. | [optional] 
**Type** | [**DownloadReportType**](DownloadReportType.md) | The download&#39;s type, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Required. | 

## Methods

### NewDownloadReportQuery

`func NewDownloadReportQuery(id int64, reason DownloadReportReason, type_ DownloadReportType, ) *DownloadReportQuery`

NewDownloadReportQuery instantiates a new DownloadReportQuery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDownloadReportQueryWithDefaults

`func NewDownloadReportQueryWithDefaults() *DownloadReportQuery`

NewDownloadReportQueryWithDefaults instantiates a new DownloadReportQuery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *DownloadReportQuery) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *DownloadReportQuery) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *DownloadReportQuery) SetId(v int64)`

SetId sets Id field to given value.


### GetReason

`func (o *DownloadReportQuery) GetReason() DownloadReportReason`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *DownloadReportQuery) GetReasonOk() (*DownloadReportReason, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *DownloadReportQuery) SetReason(v DownloadReportReason)`

SetReason sets Reason field to given value.


### GetComment

`func (o *DownloadReportQuery) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *DownloadReportQuery) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *DownloadReportQuery) SetComment(v string)`

SetComment sets Comment field to given value.

### HasComment

`func (o *DownloadReportQuery) HasComment() bool`

HasComment returns a boolean if a field has been set.

### GetType

`func (o *DownloadReportQuery) GetType() DownloadReportType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *DownloadReportQuery) GetTypeOk() (*DownloadReportType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *DownloadReportQuery) SetType(v DownloadReportType)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


