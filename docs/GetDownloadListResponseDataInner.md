# GetDownloadListResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DownloadType** | Pointer to **string** |  | [optional] 
**Id** | Pointer to **int64** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**DownloadState** | Pointer to **string** |  | [optional] 
**DownloadSpeed** | Pointer to **float32** |  | [optional] 
**Eta** | Pointer to **float32** |  | [optional] 
**Progress** | Pointer to **float32** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**Airlocked** | Pointer to **bool** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Magnet** | Pointer to **string** |  | [optional] 
**UploadSpeed** | Pointer to **float32** |  | [optional] 
**Seeds** | Pointer to **int64** |  | [optional] 
**Peers** | Pointer to **int64** |  | [optional] 
**Ratio** | Pointer to **float32** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**SeedTorrent** | Pointer to **bool** |  | [optional] 
**OriginalUrl** | Pointer to **string** |  | [optional] 

## Methods

### NewGetDownloadListResponseDataInner

`func NewGetDownloadListResponseDataInner() *GetDownloadListResponseDataInner`

NewGetDownloadListResponseDataInner instantiates a new GetDownloadListResponseDataInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetDownloadListResponseDataInnerWithDefaults

`func NewGetDownloadListResponseDataInnerWithDefaults() *GetDownloadListResponseDataInner`

NewGetDownloadListResponseDataInnerWithDefaults instantiates a new GetDownloadListResponseDataInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDownloadType

`func (o *GetDownloadListResponseDataInner) GetDownloadType() string`

GetDownloadType returns the DownloadType field if non-nil, zero value otherwise.

### GetDownloadTypeOk

`func (o *GetDownloadListResponseDataInner) GetDownloadTypeOk() (*string, bool)`

GetDownloadTypeOk returns a tuple with the DownloadType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadType

`func (o *GetDownloadListResponseDataInner) SetDownloadType(v string)`

SetDownloadType sets DownloadType field to given value.

### HasDownloadType

`func (o *GetDownloadListResponseDataInner) HasDownloadType() bool`

HasDownloadType returns a boolean if a field has been set.

### GetId

`func (o *GetDownloadListResponseDataInner) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetDownloadListResponseDataInner) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetDownloadListResponseDataInner) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *GetDownloadListResponseDataInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetDownloadListResponseDataInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetDownloadListResponseDataInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetDownloadListResponseDataInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetDownloadListResponseDataInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetDownloadListResponseDataInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetDownloadListResponseDataInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetDownloadListResponseDataInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetDownloadListResponseDataInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetName

`func (o *GetDownloadListResponseDataInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetDownloadListResponseDataInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetDownloadListResponseDataInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetDownloadListResponseDataInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetHash

`func (o *GetDownloadListResponseDataInner) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *GetDownloadListResponseDataInner) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *GetDownloadListResponseDataInner) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *GetDownloadListResponseDataInner) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetDownloadState

`func (o *GetDownloadListResponseDataInner) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *GetDownloadListResponseDataInner) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *GetDownloadListResponseDataInner) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *GetDownloadListResponseDataInner) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetDownloadSpeed

`func (o *GetDownloadListResponseDataInner) GetDownloadSpeed() float32`

GetDownloadSpeed returns the DownloadSpeed field if non-nil, zero value otherwise.

### GetDownloadSpeedOk

`func (o *GetDownloadListResponseDataInner) GetDownloadSpeedOk() (*float32, bool)`

GetDownloadSpeedOk returns a tuple with the DownloadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadSpeed

`func (o *GetDownloadListResponseDataInner) SetDownloadSpeed(v float32)`

SetDownloadSpeed sets DownloadSpeed field to given value.

### HasDownloadSpeed

`func (o *GetDownloadListResponseDataInner) HasDownloadSpeed() bool`

HasDownloadSpeed returns a boolean if a field has been set.

### GetEta

`func (o *GetDownloadListResponseDataInner) GetEta() float32`

GetEta returns the Eta field if non-nil, zero value otherwise.

### GetEtaOk

`func (o *GetDownloadListResponseDataInner) GetEtaOk() (*float32, bool)`

GetEtaOk returns a tuple with the Eta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEta

`func (o *GetDownloadListResponseDataInner) SetEta(v float32)`

SetEta sets Eta field to given value.

### HasEta

`func (o *GetDownloadListResponseDataInner) HasEta() bool`

HasEta returns a boolean if a field has been set.

### GetProgress

`func (o *GetDownloadListResponseDataInner) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *GetDownloadListResponseDataInner) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *GetDownloadListResponseDataInner) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *GetDownloadListResponseDataInner) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetSize

`func (o *GetDownloadListResponseDataInner) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *GetDownloadListResponseDataInner) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *GetDownloadListResponseDataInner) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *GetDownloadListResponseDataInner) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetActive

`func (o *GetDownloadListResponseDataInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *GetDownloadListResponseDataInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *GetDownloadListResponseDataInner) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *GetDownloadListResponseDataInner) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCached

`func (o *GetDownloadListResponseDataInner) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *GetDownloadListResponseDataInner) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *GetDownloadListResponseDataInner) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *GetDownloadListResponseDataInner) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetAirlocked

`func (o *GetDownloadListResponseDataInner) GetAirlocked() bool`

GetAirlocked returns the Airlocked field if non-nil, zero value otherwise.

### GetAirlockedOk

`func (o *GetDownloadListResponseDataInner) GetAirlockedOk() (*bool, bool)`

GetAirlockedOk returns a tuple with the Airlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirlocked

`func (o *GetDownloadListResponseDataInner) SetAirlocked(v bool)`

SetAirlocked sets Airlocked field to given value.

### HasAirlocked

`func (o *GetDownloadListResponseDataInner) HasAirlocked() bool`

HasAirlocked returns a boolean if a field has been set.

### GetCachedAt

`func (o *GetDownloadListResponseDataInner) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *GetDownloadListResponseDataInner) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *GetDownloadListResponseDataInner) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *GetDownloadListResponseDataInner) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetTags

`func (o *GetDownloadListResponseDataInner) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *GetDownloadListResponseDataInner) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *GetDownloadListResponseDataInner) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *GetDownloadListResponseDataInner) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetMagnet

`func (o *GetDownloadListResponseDataInner) GetMagnet() string`

GetMagnet returns the Magnet field if non-nil, zero value otherwise.

### GetMagnetOk

`func (o *GetDownloadListResponseDataInner) GetMagnetOk() (*string, bool)`

GetMagnetOk returns a tuple with the Magnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMagnet

`func (o *GetDownloadListResponseDataInner) SetMagnet(v string)`

SetMagnet sets Magnet field to given value.

### HasMagnet

`func (o *GetDownloadListResponseDataInner) HasMagnet() bool`

HasMagnet returns a boolean if a field has been set.

### GetUploadSpeed

`func (o *GetDownloadListResponseDataInner) GetUploadSpeed() float32`

GetUploadSpeed returns the UploadSpeed field if non-nil, zero value otherwise.

### GetUploadSpeedOk

`func (o *GetDownloadListResponseDataInner) GetUploadSpeedOk() (*float32, bool)`

GetUploadSpeedOk returns a tuple with the UploadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadSpeed

`func (o *GetDownloadListResponseDataInner) SetUploadSpeed(v float32)`

SetUploadSpeed sets UploadSpeed field to given value.

### HasUploadSpeed

`func (o *GetDownloadListResponseDataInner) HasUploadSpeed() bool`

HasUploadSpeed returns a boolean if a field has been set.

### GetSeeds

`func (o *GetDownloadListResponseDataInner) GetSeeds() int64`

GetSeeds returns the Seeds field if non-nil, zero value otherwise.

### GetSeedsOk

`func (o *GetDownloadListResponseDataInner) GetSeedsOk() (*int64, bool)`

GetSeedsOk returns a tuple with the Seeds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeeds

`func (o *GetDownloadListResponseDataInner) SetSeeds(v int64)`

SetSeeds sets Seeds field to given value.

### HasSeeds

`func (o *GetDownloadListResponseDataInner) HasSeeds() bool`

HasSeeds returns a boolean if a field has been set.

### GetPeers

`func (o *GetDownloadListResponseDataInner) GetPeers() int64`

GetPeers returns the Peers field if non-nil, zero value otherwise.

### GetPeersOk

`func (o *GetDownloadListResponseDataInner) GetPeersOk() (*int64, bool)`

GetPeersOk returns a tuple with the Peers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeers

`func (o *GetDownloadListResponseDataInner) SetPeers(v int64)`

SetPeers sets Peers field to given value.

### HasPeers

`func (o *GetDownloadListResponseDataInner) HasPeers() bool`

HasPeers returns a boolean if a field has been set.

### GetRatio

`func (o *GetDownloadListResponseDataInner) GetRatio() float32`

GetRatio returns the Ratio field if non-nil, zero value otherwise.

### GetRatioOk

`func (o *GetDownloadListResponseDataInner) GetRatioOk() (*float32, bool)`

GetRatioOk returns a tuple with the Ratio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatio

`func (o *GetDownloadListResponseDataInner) SetRatio(v float32)`

SetRatio sets Ratio field to given value.

### HasRatio

`func (o *GetDownloadListResponseDataInner) HasRatio() bool`

HasRatio returns a boolean if a field has been set.

### GetPrivate

`func (o *GetDownloadListResponseDataInner) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *GetDownloadListResponseDataInner) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *GetDownloadListResponseDataInner) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *GetDownloadListResponseDataInner) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetSeedTorrent

`func (o *GetDownloadListResponseDataInner) GetSeedTorrent() bool`

GetSeedTorrent returns the SeedTorrent field if non-nil, zero value otherwise.

### GetSeedTorrentOk

`func (o *GetDownloadListResponseDataInner) GetSeedTorrentOk() (*bool, bool)`

GetSeedTorrentOk returns a tuple with the SeedTorrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeedTorrent

`func (o *GetDownloadListResponseDataInner) SetSeedTorrent(v bool)`

SetSeedTorrent sets SeedTorrent field to given value.

### HasSeedTorrent

`func (o *GetDownloadListResponseDataInner) HasSeedTorrent() bool`

HasSeedTorrent returns a boolean if a field has been set.

### GetOriginalUrl

`func (o *GetDownloadListResponseDataInner) GetOriginalUrl() string`

GetOriginalUrl returns the OriginalUrl field if non-nil, zero value otherwise.

### GetOriginalUrlOk

`func (o *GetDownloadListResponseDataInner) GetOriginalUrlOk() (*string, bool)`

GetOriginalUrlOk returns a tuple with the OriginalUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalUrl

`func (o *GetDownloadListResponseDataInner) SetOriginalUrl(v string)`

SetOriginalUrl sets OriginalUrl field to given value.

### HasOriginalUrl

`func (o *GetDownloadListResponseDataInner) HasOriginalUrl() bool`

HasOriginalUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


