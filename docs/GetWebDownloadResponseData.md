# GetWebDownloadResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**AuthId** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**DownloadState** | Pointer to **string** |  | [optional] 
**DownloadSpeed** | Pointer to **float32** |  | [optional] 
**OriginalUrl** | Pointer to **string** |  | [optional] 
**Eta** | Pointer to **float32** |  | [optional] 
**Progress** | Pointer to **float32** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**DownloadId** | Pointer to **int64** |  | [optional] 
**Files** | Pointer to [**[]GetTorrentListResponseDataInnerFilesInner**](GetTorrentListResponseDataInnerFilesInner.md) |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**DownloadPresent** | Pointer to **bool** |  | [optional] 
**DownloadFinished** | Pointer to **bool** |  | [optional] 
**ExpiresAt** | Pointer to **string** |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**Server** | Pointer to **float32** |  | [optional] 
**AlternativeHashes** | Pointer to **[]string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Airlocked** | Pointer to **bool** |  | [optional] 

## Methods

### NewGetWebDownloadResponseData

`func NewGetWebDownloadResponseData() *GetWebDownloadResponseData`

NewGetWebDownloadResponseData instantiates a new GetWebDownloadResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetWebDownloadResponseDataWithDefaults

`func NewGetWebDownloadResponseDataWithDefaults() *GetWebDownloadResponseData`

NewGetWebDownloadResponseDataWithDefaults instantiates a new GetWebDownloadResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetWebDownloadResponseData) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetWebDownloadResponseData) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetWebDownloadResponseData) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *GetWebDownloadResponseData) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetWebDownloadResponseData) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetWebDownloadResponseData) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetWebDownloadResponseData) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetWebDownloadResponseData) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetWebDownloadResponseData) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetWebDownloadResponseData) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetWebDownloadResponseData) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetWebDownloadResponseData) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetAuthId

`func (o *GetWebDownloadResponseData) GetAuthId() string`

GetAuthId returns the AuthId field if non-nil, zero value otherwise.

### GetAuthIdOk

`func (o *GetWebDownloadResponseData) GetAuthIdOk() (*string, bool)`

GetAuthIdOk returns a tuple with the AuthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthId

`func (o *GetWebDownloadResponseData) SetAuthId(v string)`

SetAuthId sets AuthId field to given value.

### HasAuthId

`func (o *GetWebDownloadResponseData) HasAuthId() bool`

HasAuthId returns a boolean if a field has been set.

### GetName

`func (o *GetWebDownloadResponseData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetWebDownloadResponseData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetWebDownloadResponseData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetWebDownloadResponseData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetHash

`func (o *GetWebDownloadResponseData) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *GetWebDownloadResponseData) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *GetWebDownloadResponseData) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *GetWebDownloadResponseData) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetDownloadState

`func (o *GetWebDownloadResponseData) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *GetWebDownloadResponseData) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *GetWebDownloadResponseData) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *GetWebDownloadResponseData) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetDownloadSpeed

`func (o *GetWebDownloadResponseData) GetDownloadSpeed() float32`

GetDownloadSpeed returns the DownloadSpeed field if non-nil, zero value otherwise.

### GetDownloadSpeedOk

`func (o *GetWebDownloadResponseData) GetDownloadSpeedOk() (*float32, bool)`

GetDownloadSpeedOk returns a tuple with the DownloadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadSpeed

`func (o *GetWebDownloadResponseData) SetDownloadSpeed(v float32)`

SetDownloadSpeed sets DownloadSpeed field to given value.

### HasDownloadSpeed

`func (o *GetWebDownloadResponseData) HasDownloadSpeed() bool`

HasDownloadSpeed returns a boolean if a field has been set.

### GetOriginalUrl

`func (o *GetWebDownloadResponseData) GetOriginalUrl() string`

GetOriginalUrl returns the OriginalUrl field if non-nil, zero value otherwise.

### GetOriginalUrlOk

`func (o *GetWebDownloadResponseData) GetOriginalUrlOk() (*string, bool)`

GetOriginalUrlOk returns a tuple with the OriginalUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalUrl

`func (o *GetWebDownloadResponseData) SetOriginalUrl(v string)`

SetOriginalUrl sets OriginalUrl field to given value.

### HasOriginalUrl

`func (o *GetWebDownloadResponseData) HasOriginalUrl() bool`

HasOriginalUrl returns a boolean if a field has been set.

### GetEta

`func (o *GetWebDownloadResponseData) GetEta() float32`

GetEta returns the Eta field if non-nil, zero value otherwise.

### GetEtaOk

`func (o *GetWebDownloadResponseData) GetEtaOk() (*float32, bool)`

GetEtaOk returns a tuple with the Eta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEta

`func (o *GetWebDownloadResponseData) SetEta(v float32)`

SetEta sets Eta field to given value.

### HasEta

`func (o *GetWebDownloadResponseData) HasEta() bool`

HasEta returns a boolean if a field has been set.

### GetProgress

`func (o *GetWebDownloadResponseData) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *GetWebDownloadResponseData) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *GetWebDownloadResponseData) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *GetWebDownloadResponseData) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetSize

`func (o *GetWebDownloadResponseData) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *GetWebDownloadResponseData) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *GetWebDownloadResponseData) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *GetWebDownloadResponseData) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetDownloadId

`func (o *GetWebDownloadResponseData) GetDownloadId() int64`

GetDownloadId returns the DownloadId field if non-nil, zero value otherwise.

### GetDownloadIdOk

`func (o *GetWebDownloadResponseData) GetDownloadIdOk() (*int64, bool)`

GetDownloadIdOk returns a tuple with the DownloadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadId

`func (o *GetWebDownloadResponseData) SetDownloadId(v int64)`

SetDownloadId sets DownloadId field to given value.

### HasDownloadId

`func (o *GetWebDownloadResponseData) HasDownloadId() bool`

HasDownloadId returns a boolean if a field has been set.

### GetFiles

`func (o *GetWebDownloadResponseData) GetFiles() []GetTorrentListResponseDataInnerFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *GetWebDownloadResponseData) GetFilesOk() (*[]GetTorrentListResponseDataInnerFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *GetWebDownloadResponseData) SetFiles(v []GetTorrentListResponseDataInnerFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *GetWebDownloadResponseData) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetActive

`func (o *GetWebDownloadResponseData) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *GetWebDownloadResponseData) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *GetWebDownloadResponseData) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *GetWebDownloadResponseData) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCached

`func (o *GetWebDownloadResponseData) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *GetWebDownloadResponseData) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *GetWebDownloadResponseData) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *GetWebDownloadResponseData) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetDownloadPresent

`func (o *GetWebDownloadResponseData) GetDownloadPresent() bool`

GetDownloadPresent returns the DownloadPresent field if non-nil, zero value otherwise.

### GetDownloadPresentOk

`func (o *GetWebDownloadResponseData) GetDownloadPresentOk() (*bool, bool)`

GetDownloadPresentOk returns a tuple with the DownloadPresent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPresent

`func (o *GetWebDownloadResponseData) SetDownloadPresent(v bool)`

SetDownloadPresent sets DownloadPresent field to given value.

### HasDownloadPresent

`func (o *GetWebDownloadResponseData) HasDownloadPresent() bool`

HasDownloadPresent returns a boolean if a field has been set.

### GetDownloadFinished

`func (o *GetWebDownloadResponseData) GetDownloadFinished() bool`

GetDownloadFinished returns the DownloadFinished field if non-nil, zero value otherwise.

### GetDownloadFinishedOk

`func (o *GetWebDownloadResponseData) GetDownloadFinishedOk() (*bool, bool)`

GetDownloadFinishedOk returns a tuple with the DownloadFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadFinished

`func (o *GetWebDownloadResponseData) SetDownloadFinished(v bool)`

SetDownloadFinished sets DownloadFinished field to given value.

### HasDownloadFinished

`func (o *GetWebDownloadResponseData) HasDownloadFinished() bool`

HasDownloadFinished returns a boolean if a field has been set.

### GetExpiresAt

`func (o *GetWebDownloadResponseData) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *GetWebDownloadResponseData) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *GetWebDownloadResponseData) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *GetWebDownloadResponseData) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetError

`func (o *GetWebDownloadResponseData) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetWebDownloadResponseData) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetWebDownloadResponseData) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *GetWebDownloadResponseData) HasError() bool`

HasError returns a boolean if a field has been set.

### GetCachedAt

`func (o *GetWebDownloadResponseData) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *GetWebDownloadResponseData) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *GetWebDownloadResponseData) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *GetWebDownloadResponseData) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetServer

`func (o *GetWebDownloadResponseData) GetServer() float32`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *GetWebDownloadResponseData) GetServerOk() (*float32, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *GetWebDownloadResponseData) SetServer(v float32)`

SetServer sets Server field to given value.

### HasServer

`func (o *GetWebDownloadResponseData) HasServer() bool`

HasServer returns a boolean if a field has been set.

### GetAlternativeHashes

`func (o *GetWebDownloadResponseData) GetAlternativeHashes() []string`

GetAlternativeHashes returns the AlternativeHashes field if non-nil, zero value otherwise.

### GetAlternativeHashesOk

`func (o *GetWebDownloadResponseData) GetAlternativeHashesOk() (*[]string, bool)`

GetAlternativeHashesOk returns a tuple with the AlternativeHashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternativeHashes

`func (o *GetWebDownloadResponseData) SetAlternativeHashes(v []string)`

SetAlternativeHashes sets AlternativeHashes field to given value.

### HasAlternativeHashes

`func (o *GetWebDownloadResponseData) HasAlternativeHashes() bool`

HasAlternativeHashes returns a boolean if a field has been set.

### GetTags

`func (o *GetWebDownloadResponseData) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *GetWebDownloadResponseData) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *GetWebDownloadResponseData) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *GetWebDownloadResponseData) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetAirlocked

`func (o *GetWebDownloadResponseData) GetAirlocked() bool`

GetAirlocked returns the Airlocked field if non-nil, zero value otherwise.

### GetAirlockedOk

`func (o *GetWebDownloadResponseData) GetAirlockedOk() (*bool, bool)`

GetAirlockedOk returns a tuple with the Airlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirlocked

`func (o *GetWebDownloadResponseData) SetAirlocked(v bool)`

SetAirlocked sets Airlocked field to given value.

### HasAirlocked

`func (o *GetWebDownloadResponseData) HasAirlocked() bool`

HasAirlocked returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


