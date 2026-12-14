# CreateUsenetDownloadResponseDataDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**AuthId** | Pointer to **string** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**DownloadId** | Pointer to **string** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**DownloadState** | Pointer to **string** |  | [optional] 
**Progress** | Pointer to **float32** |  | [optional] 
**DownloadPresent** | Pointer to **bool** |  | [optional] 
**DownloadFinished** | Pointer to **bool** |  | [optional] 
**Files** | Pointer to [**[]CreateTorrentResponseDataDetailsFilesInner**](CreateTorrentResponseDataDetailsFilesInner.md) |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]interface{}** |  | [optional] 

## Methods

### NewCreateUsenetDownloadResponseDataDetails

`func NewCreateUsenetDownloadResponseDataDetails() *CreateUsenetDownloadResponseDataDetails`

NewCreateUsenetDownloadResponseDataDetails instantiates a new CreateUsenetDownloadResponseDataDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateUsenetDownloadResponseDataDetailsWithDefaults

`func NewCreateUsenetDownloadResponseDataDetailsWithDefaults() *CreateUsenetDownloadResponseDataDetails`

NewCreateUsenetDownloadResponseDataDetailsWithDefaults instantiates a new CreateUsenetDownloadResponseDataDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateUsenetDownloadResponseDataDetails) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateUsenetDownloadResponseDataDetails) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *CreateUsenetDownloadResponseDataDetails) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAuthId

`func (o *CreateUsenetDownloadResponseDataDetails) GetAuthId() string`

GetAuthId returns the AuthId field if non-nil, zero value otherwise.

### GetAuthIdOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetAuthIdOk() (*string, bool)`

GetAuthIdOk returns a tuple with the AuthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthId

`func (o *CreateUsenetDownloadResponseDataDetails) SetAuthId(v string)`

SetAuthId sets AuthId field to given value.

### HasAuthId

`func (o *CreateUsenetDownloadResponseDataDetails) HasAuthId() bool`

HasAuthId returns a boolean if a field has been set.

### GetHash

`func (o *CreateUsenetDownloadResponseDataDetails) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *CreateUsenetDownloadResponseDataDetails) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *CreateUsenetDownloadResponseDataDetails) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetName

`func (o *CreateUsenetDownloadResponseDataDetails) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateUsenetDownloadResponseDataDetails) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateUsenetDownloadResponseDataDetails) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSize

`func (o *CreateUsenetDownloadResponseDataDetails) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *CreateUsenetDownloadResponseDataDetails) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *CreateUsenetDownloadResponseDataDetails) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetDownloadId

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadId() string`

GetDownloadId returns the DownloadId field if non-nil, zero value otherwise.

### GetDownloadIdOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadIdOk() (*string, bool)`

GetDownloadIdOk returns a tuple with the DownloadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadId

`func (o *CreateUsenetDownloadResponseDataDetails) SetDownloadId(v string)`

SetDownloadId sets DownloadId field to given value.

### HasDownloadId

`func (o *CreateUsenetDownloadResponseDataDetails) HasDownloadId() bool`

HasDownloadId returns a boolean if a field has been set.

### GetActive

`func (o *CreateUsenetDownloadResponseDataDetails) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *CreateUsenetDownloadResponseDataDetails) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *CreateUsenetDownloadResponseDataDetails) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreateUsenetDownloadResponseDataDetails) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetDownloadState

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *CreateUsenetDownloadResponseDataDetails) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *CreateUsenetDownloadResponseDataDetails) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetProgress

`func (o *CreateUsenetDownloadResponseDataDetails) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *CreateUsenetDownloadResponseDataDetails) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *CreateUsenetDownloadResponseDataDetails) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetDownloadPresent

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadPresent() bool`

GetDownloadPresent returns the DownloadPresent field if non-nil, zero value otherwise.

### GetDownloadPresentOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadPresentOk() (*bool, bool)`

GetDownloadPresentOk returns a tuple with the DownloadPresent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPresent

`func (o *CreateUsenetDownloadResponseDataDetails) SetDownloadPresent(v bool)`

SetDownloadPresent sets DownloadPresent field to given value.

### HasDownloadPresent

`func (o *CreateUsenetDownloadResponseDataDetails) HasDownloadPresent() bool`

HasDownloadPresent returns a boolean if a field has been set.

### GetDownloadFinished

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadFinished() bool`

GetDownloadFinished returns the DownloadFinished field if non-nil, zero value otherwise.

### GetDownloadFinishedOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetDownloadFinishedOk() (*bool, bool)`

GetDownloadFinishedOk returns a tuple with the DownloadFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadFinished

`func (o *CreateUsenetDownloadResponseDataDetails) SetDownloadFinished(v bool)`

SetDownloadFinished sets DownloadFinished field to given value.

### HasDownloadFinished

`func (o *CreateUsenetDownloadResponseDataDetails) HasDownloadFinished() bool`

HasDownloadFinished returns a boolean if a field has been set.

### GetFiles

`func (o *CreateUsenetDownloadResponseDataDetails) GetFiles() []CreateTorrentResponseDataDetailsFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetFilesOk() (*[]CreateTorrentResponseDataDetailsFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *CreateUsenetDownloadResponseDataDetails) SetFiles(v []CreateTorrentResponseDataDetailsFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *CreateUsenetDownloadResponseDataDetails) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetCached

`func (o *CreateUsenetDownloadResponseDataDetails) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *CreateUsenetDownloadResponseDataDetails) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *CreateUsenetDownloadResponseDataDetails) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetCachedAt

`func (o *CreateUsenetDownloadResponseDataDetails) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *CreateUsenetDownloadResponseDataDetails) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *CreateUsenetDownloadResponseDataDetails) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetTags

`func (o *CreateUsenetDownloadResponseDataDetails) GetTags() []interface{}`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreateUsenetDownloadResponseDataDetails) GetTagsOk() (*[]interface{}, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreateUsenetDownloadResponseDataDetails) SetTags(v []interface{})`

SetTags sets Tags field to given value.

### HasTags

`func (o *CreateUsenetDownloadResponseDataDetails) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


