# GetUsenetDownloadResponseData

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
**DownloadId** | Pointer to **string** |  | [optional] 
**Files** | Pointer to [**[]GetTorrentListResponseDataInnerFilesInner**](GetTorrentListResponseDataInnerFilesInner.md) |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**DownloadPresent** | Pointer to **bool** |  | [optional] 
**DownloadFinished** | Pointer to **bool** |  | [optional] 
**ExpiresAt** | Pointer to **string** |  | [optional] 
**Server** | Pointer to **float32** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**AlternativeHashes** | Pointer to **[]string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Airlocked** | Pointer to **bool** |  | [optional] 

## Methods

### NewGetUsenetDownloadResponseData

`func NewGetUsenetDownloadResponseData() *GetUsenetDownloadResponseData`

NewGetUsenetDownloadResponseData instantiates a new GetUsenetDownloadResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetUsenetDownloadResponseDataWithDefaults

`func NewGetUsenetDownloadResponseDataWithDefaults() *GetUsenetDownloadResponseData`

NewGetUsenetDownloadResponseDataWithDefaults instantiates a new GetUsenetDownloadResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetUsenetDownloadResponseData) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetUsenetDownloadResponseData) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetUsenetDownloadResponseData) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *GetUsenetDownloadResponseData) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetUsenetDownloadResponseData) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetUsenetDownloadResponseData) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetUsenetDownloadResponseData) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetUsenetDownloadResponseData) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetUsenetDownloadResponseData) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetUsenetDownloadResponseData) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetUsenetDownloadResponseData) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetUsenetDownloadResponseData) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetAuthId

`func (o *GetUsenetDownloadResponseData) GetAuthId() string`

GetAuthId returns the AuthId field if non-nil, zero value otherwise.

### GetAuthIdOk

`func (o *GetUsenetDownloadResponseData) GetAuthIdOk() (*string, bool)`

GetAuthIdOk returns a tuple with the AuthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthId

`func (o *GetUsenetDownloadResponseData) SetAuthId(v string)`

SetAuthId sets AuthId field to given value.

### HasAuthId

`func (o *GetUsenetDownloadResponseData) HasAuthId() bool`

HasAuthId returns a boolean if a field has been set.

### GetName

`func (o *GetUsenetDownloadResponseData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetUsenetDownloadResponseData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetUsenetDownloadResponseData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetUsenetDownloadResponseData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetHash

`func (o *GetUsenetDownloadResponseData) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *GetUsenetDownloadResponseData) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *GetUsenetDownloadResponseData) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *GetUsenetDownloadResponseData) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetDownloadState

`func (o *GetUsenetDownloadResponseData) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *GetUsenetDownloadResponseData) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *GetUsenetDownloadResponseData) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *GetUsenetDownloadResponseData) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetDownloadSpeed

`func (o *GetUsenetDownloadResponseData) GetDownloadSpeed() float32`

GetDownloadSpeed returns the DownloadSpeed field if non-nil, zero value otherwise.

### GetDownloadSpeedOk

`func (o *GetUsenetDownloadResponseData) GetDownloadSpeedOk() (*float32, bool)`

GetDownloadSpeedOk returns a tuple with the DownloadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadSpeed

`func (o *GetUsenetDownloadResponseData) SetDownloadSpeed(v float32)`

SetDownloadSpeed sets DownloadSpeed field to given value.

### HasDownloadSpeed

`func (o *GetUsenetDownloadResponseData) HasDownloadSpeed() bool`

HasDownloadSpeed returns a boolean if a field has been set.

### GetOriginalUrl

`func (o *GetUsenetDownloadResponseData) GetOriginalUrl() string`

GetOriginalUrl returns the OriginalUrl field if non-nil, zero value otherwise.

### GetOriginalUrlOk

`func (o *GetUsenetDownloadResponseData) GetOriginalUrlOk() (*string, bool)`

GetOriginalUrlOk returns a tuple with the OriginalUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalUrl

`func (o *GetUsenetDownloadResponseData) SetOriginalUrl(v string)`

SetOriginalUrl sets OriginalUrl field to given value.

### HasOriginalUrl

`func (o *GetUsenetDownloadResponseData) HasOriginalUrl() bool`

HasOriginalUrl returns a boolean if a field has been set.

### GetEta

`func (o *GetUsenetDownloadResponseData) GetEta() float32`

GetEta returns the Eta field if non-nil, zero value otherwise.

### GetEtaOk

`func (o *GetUsenetDownloadResponseData) GetEtaOk() (*float32, bool)`

GetEtaOk returns a tuple with the Eta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEta

`func (o *GetUsenetDownloadResponseData) SetEta(v float32)`

SetEta sets Eta field to given value.

### HasEta

`func (o *GetUsenetDownloadResponseData) HasEta() bool`

HasEta returns a boolean if a field has been set.

### GetProgress

`func (o *GetUsenetDownloadResponseData) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *GetUsenetDownloadResponseData) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *GetUsenetDownloadResponseData) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *GetUsenetDownloadResponseData) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetSize

`func (o *GetUsenetDownloadResponseData) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *GetUsenetDownloadResponseData) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *GetUsenetDownloadResponseData) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *GetUsenetDownloadResponseData) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetDownloadId

`func (o *GetUsenetDownloadResponseData) GetDownloadId() string`

GetDownloadId returns the DownloadId field if non-nil, zero value otherwise.

### GetDownloadIdOk

`func (o *GetUsenetDownloadResponseData) GetDownloadIdOk() (*string, bool)`

GetDownloadIdOk returns a tuple with the DownloadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadId

`func (o *GetUsenetDownloadResponseData) SetDownloadId(v string)`

SetDownloadId sets DownloadId field to given value.

### HasDownloadId

`func (o *GetUsenetDownloadResponseData) HasDownloadId() bool`

HasDownloadId returns a boolean if a field has been set.

### GetFiles

`func (o *GetUsenetDownloadResponseData) GetFiles() []GetTorrentListResponseDataInnerFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *GetUsenetDownloadResponseData) GetFilesOk() (*[]GetTorrentListResponseDataInnerFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *GetUsenetDownloadResponseData) SetFiles(v []GetTorrentListResponseDataInnerFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *GetUsenetDownloadResponseData) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetActive

`func (o *GetUsenetDownloadResponseData) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *GetUsenetDownloadResponseData) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *GetUsenetDownloadResponseData) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *GetUsenetDownloadResponseData) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCached

`func (o *GetUsenetDownloadResponseData) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *GetUsenetDownloadResponseData) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *GetUsenetDownloadResponseData) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *GetUsenetDownloadResponseData) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetDownloadPresent

`func (o *GetUsenetDownloadResponseData) GetDownloadPresent() bool`

GetDownloadPresent returns the DownloadPresent field if non-nil, zero value otherwise.

### GetDownloadPresentOk

`func (o *GetUsenetDownloadResponseData) GetDownloadPresentOk() (*bool, bool)`

GetDownloadPresentOk returns a tuple with the DownloadPresent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPresent

`func (o *GetUsenetDownloadResponseData) SetDownloadPresent(v bool)`

SetDownloadPresent sets DownloadPresent field to given value.

### HasDownloadPresent

`func (o *GetUsenetDownloadResponseData) HasDownloadPresent() bool`

HasDownloadPresent returns a boolean if a field has been set.

### GetDownloadFinished

`func (o *GetUsenetDownloadResponseData) GetDownloadFinished() bool`

GetDownloadFinished returns the DownloadFinished field if non-nil, zero value otherwise.

### GetDownloadFinishedOk

`func (o *GetUsenetDownloadResponseData) GetDownloadFinishedOk() (*bool, bool)`

GetDownloadFinishedOk returns a tuple with the DownloadFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadFinished

`func (o *GetUsenetDownloadResponseData) SetDownloadFinished(v bool)`

SetDownloadFinished sets DownloadFinished field to given value.

### HasDownloadFinished

`func (o *GetUsenetDownloadResponseData) HasDownloadFinished() bool`

HasDownloadFinished returns a boolean if a field has been set.

### GetExpiresAt

`func (o *GetUsenetDownloadResponseData) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *GetUsenetDownloadResponseData) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *GetUsenetDownloadResponseData) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *GetUsenetDownloadResponseData) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetServer

`func (o *GetUsenetDownloadResponseData) GetServer() float32`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *GetUsenetDownloadResponseData) GetServerOk() (*float32, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *GetUsenetDownloadResponseData) SetServer(v float32)`

SetServer sets Server field to given value.

### HasServer

`func (o *GetUsenetDownloadResponseData) HasServer() bool`

HasServer returns a boolean if a field has been set.

### GetCachedAt

`func (o *GetUsenetDownloadResponseData) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *GetUsenetDownloadResponseData) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *GetUsenetDownloadResponseData) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *GetUsenetDownloadResponseData) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetAlternativeHashes

`func (o *GetUsenetDownloadResponseData) GetAlternativeHashes() []string`

GetAlternativeHashes returns the AlternativeHashes field if non-nil, zero value otherwise.

### GetAlternativeHashesOk

`func (o *GetUsenetDownloadResponseData) GetAlternativeHashesOk() (*[]string, bool)`

GetAlternativeHashesOk returns a tuple with the AlternativeHashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternativeHashes

`func (o *GetUsenetDownloadResponseData) SetAlternativeHashes(v []string)`

SetAlternativeHashes sets AlternativeHashes field to given value.

### HasAlternativeHashes

`func (o *GetUsenetDownloadResponseData) HasAlternativeHashes() bool`

HasAlternativeHashes returns a boolean if a field has been set.

### GetTags

`func (o *GetUsenetDownloadResponseData) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *GetUsenetDownloadResponseData) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *GetUsenetDownloadResponseData) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *GetUsenetDownloadResponseData) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetAirlocked

`func (o *GetUsenetDownloadResponseData) GetAirlocked() bool`

GetAirlocked returns the Airlocked field if non-nil, zero value otherwise.

### GetAirlockedOk

`func (o *GetUsenetDownloadResponseData) GetAirlockedOk() (*bool, bool)`

GetAirlockedOk returns a tuple with the Airlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirlocked

`func (o *GetUsenetDownloadResponseData) SetAirlocked(v bool)`

SetAirlocked sets Airlocked field to given value.

### HasAirlocked

`func (o *GetUsenetDownloadResponseData) HasAirlocked() bool`

HasAirlocked returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


