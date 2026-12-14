# CreateWebDownloadResponseDataDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**AuthId** | Pointer to **string** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**OriginalUrl** | Pointer to **string** |  | [optional] 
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

### NewCreateWebDownloadResponseDataDetails

`func NewCreateWebDownloadResponseDataDetails() *CreateWebDownloadResponseDataDetails`

NewCreateWebDownloadResponseDataDetails instantiates a new CreateWebDownloadResponseDataDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateWebDownloadResponseDataDetailsWithDefaults

`func NewCreateWebDownloadResponseDataDetailsWithDefaults() *CreateWebDownloadResponseDataDetails`

NewCreateWebDownloadResponseDataDetailsWithDefaults instantiates a new CreateWebDownloadResponseDataDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateWebDownloadResponseDataDetails) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateWebDownloadResponseDataDetails) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateWebDownloadResponseDataDetails) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *CreateWebDownloadResponseDataDetails) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAuthId

`func (o *CreateWebDownloadResponseDataDetails) GetAuthId() string`

GetAuthId returns the AuthId field if non-nil, zero value otherwise.

### GetAuthIdOk

`func (o *CreateWebDownloadResponseDataDetails) GetAuthIdOk() (*string, bool)`

GetAuthIdOk returns a tuple with the AuthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthId

`func (o *CreateWebDownloadResponseDataDetails) SetAuthId(v string)`

SetAuthId sets AuthId field to given value.

### HasAuthId

`func (o *CreateWebDownloadResponseDataDetails) HasAuthId() bool`

HasAuthId returns a boolean if a field has been set.

### GetHash

`func (o *CreateWebDownloadResponseDataDetails) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *CreateWebDownloadResponseDataDetails) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *CreateWebDownloadResponseDataDetails) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *CreateWebDownloadResponseDataDetails) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetName

`func (o *CreateWebDownloadResponseDataDetails) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateWebDownloadResponseDataDetails) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateWebDownloadResponseDataDetails) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateWebDownloadResponseDataDetails) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSize

`func (o *CreateWebDownloadResponseDataDetails) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *CreateWebDownloadResponseDataDetails) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *CreateWebDownloadResponseDataDetails) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *CreateWebDownloadResponseDataDetails) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetOriginalUrl

`func (o *CreateWebDownloadResponseDataDetails) GetOriginalUrl() string`

GetOriginalUrl returns the OriginalUrl field if non-nil, zero value otherwise.

### GetOriginalUrlOk

`func (o *CreateWebDownloadResponseDataDetails) GetOriginalUrlOk() (*string, bool)`

GetOriginalUrlOk returns a tuple with the OriginalUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalUrl

`func (o *CreateWebDownloadResponseDataDetails) SetOriginalUrl(v string)`

SetOriginalUrl sets OriginalUrl field to given value.

### HasOriginalUrl

`func (o *CreateWebDownloadResponseDataDetails) HasOriginalUrl() bool`

HasOriginalUrl returns a boolean if a field has been set.

### GetActive

`func (o *CreateWebDownloadResponseDataDetails) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *CreateWebDownloadResponseDataDetails) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *CreateWebDownloadResponseDataDetails) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *CreateWebDownloadResponseDataDetails) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCreatedAt

`func (o *CreateWebDownloadResponseDataDetails) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateWebDownloadResponseDataDetails) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateWebDownloadResponseDataDetails) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *CreateWebDownloadResponseDataDetails) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *CreateWebDownloadResponseDataDetails) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreateWebDownloadResponseDataDetails) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreateWebDownloadResponseDataDetails) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *CreateWebDownloadResponseDataDetails) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetDownloadState

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *CreateWebDownloadResponseDataDetails) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *CreateWebDownloadResponseDataDetails) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetProgress

`func (o *CreateWebDownloadResponseDataDetails) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *CreateWebDownloadResponseDataDetails) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *CreateWebDownloadResponseDataDetails) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *CreateWebDownloadResponseDataDetails) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetDownloadPresent

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadPresent() bool`

GetDownloadPresent returns the DownloadPresent field if non-nil, zero value otherwise.

### GetDownloadPresentOk

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadPresentOk() (*bool, bool)`

GetDownloadPresentOk returns a tuple with the DownloadPresent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPresent

`func (o *CreateWebDownloadResponseDataDetails) SetDownloadPresent(v bool)`

SetDownloadPresent sets DownloadPresent field to given value.

### HasDownloadPresent

`func (o *CreateWebDownloadResponseDataDetails) HasDownloadPresent() bool`

HasDownloadPresent returns a boolean if a field has been set.

### GetDownloadFinished

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadFinished() bool`

GetDownloadFinished returns the DownloadFinished field if non-nil, zero value otherwise.

### GetDownloadFinishedOk

`func (o *CreateWebDownloadResponseDataDetails) GetDownloadFinishedOk() (*bool, bool)`

GetDownloadFinishedOk returns a tuple with the DownloadFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadFinished

`func (o *CreateWebDownloadResponseDataDetails) SetDownloadFinished(v bool)`

SetDownloadFinished sets DownloadFinished field to given value.

### HasDownloadFinished

`func (o *CreateWebDownloadResponseDataDetails) HasDownloadFinished() bool`

HasDownloadFinished returns a boolean if a field has been set.

### GetFiles

`func (o *CreateWebDownloadResponseDataDetails) GetFiles() []CreateTorrentResponseDataDetailsFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *CreateWebDownloadResponseDataDetails) GetFilesOk() (*[]CreateTorrentResponseDataDetailsFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *CreateWebDownloadResponseDataDetails) SetFiles(v []CreateTorrentResponseDataDetailsFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *CreateWebDownloadResponseDataDetails) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetCached

`func (o *CreateWebDownloadResponseDataDetails) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *CreateWebDownloadResponseDataDetails) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *CreateWebDownloadResponseDataDetails) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *CreateWebDownloadResponseDataDetails) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetCachedAt

`func (o *CreateWebDownloadResponseDataDetails) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *CreateWebDownloadResponseDataDetails) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *CreateWebDownloadResponseDataDetails) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *CreateWebDownloadResponseDataDetails) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetTags

`func (o *CreateWebDownloadResponseDataDetails) GetTags() []interface{}`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreateWebDownloadResponseDataDetails) GetTagsOk() (*[]interface{}, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreateWebDownloadResponseDataDetails) SetTags(v []interface{})`

SetTags sets Tags field to given value.

### HasTags

`func (o *CreateWebDownloadResponseDataDetails) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


