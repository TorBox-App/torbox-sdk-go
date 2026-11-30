# SearchDownloadsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DownloadType** | Pointer to **string** |  | [optional] 
**Id** | Pointer to **int64** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**Magnet** | Pointer to **string** |  | [optional] 
**DownloadState** | Pointer to **string** |  | [optional] 
**DownloadSpeed** | Pointer to **float32** |  | [optional] 
**UploadSpeed** | Pointer to **float32** |  | [optional] 
**Seeds** | Pointer to **int64** |  | [optional] 
**Peers** | Pointer to **int64** |  | [optional] 
**Ratio** | Pointer to **float32** |  | [optional] 
**Eta** | Pointer to **float32** |  | [optional] 
**Progress** | Pointer to **float32** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**Airlocked** | Pointer to **bool** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**SeedTorrent** | Pointer to **bool** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 

## Methods

### NewSearchDownloadsResponseDataInner

`func NewSearchDownloadsResponseDataInner() *SearchDownloadsResponseDataInner`

NewSearchDownloadsResponseDataInner instantiates a new SearchDownloadsResponseDataInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchDownloadsResponseDataInnerWithDefaults

`func NewSearchDownloadsResponseDataInnerWithDefaults() *SearchDownloadsResponseDataInner`

NewSearchDownloadsResponseDataInnerWithDefaults instantiates a new SearchDownloadsResponseDataInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDownloadType

`func (o *SearchDownloadsResponseDataInner) GetDownloadType() string`

GetDownloadType returns the DownloadType field if non-nil, zero value otherwise.

### GetDownloadTypeOk

`func (o *SearchDownloadsResponseDataInner) GetDownloadTypeOk() (*string, bool)`

GetDownloadTypeOk returns a tuple with the DownloadType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadType

`func (o *SearchDownloadsResponseDataInner) SetDownloadType(v string)`

SetDownloadType sets DownloadType field to given value.

### HasDownloadType

`func (o *SearchDownloadsResponseDataInner) HasDownloadType() bool`

HasDownloadType returns a boolean if a field has been set.

### GetId

`func (o *SearchDownloadsResponseDataInner) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SearchDownloadsResponseDataInner) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SearchDownloadsResponseDataInner) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *SearchDownloadsResponseDataInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SearchDownloadsResponseDataInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SearchDownloadsResponseDataInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SearchDownloadsResponseDataInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *SearchDownloadsResponseDataInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *SearchDownloadsResponseDataInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SearchDownloadsResponseDataInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SearchDownloadsResponseDataInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *SearchDownloadsResponseDataInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetName

`func (o *SearchDownloadsResponseDataInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SearchDownloadsResponseDataInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SearchDownloadsResponseDataInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SearchDownloadsResponseDataInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetHash

`func (o *SearchDownloadsResponseDataInner) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *SearchDownloadsResponseDataInner) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *SearchDownloadsResponseDataInner) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *SearchDownloadsResponseDataInner) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetMagnet

`func (o *SearchDownloadsResponseDataInner) GetMagnet() string`

GetMagnet returns the Magnet field if non-nil, zero value otherwise.

### GetMagnetOk

`func (o *SearchDownloadsResponseDataInner) GetMagnetOk() (*string, bool)`

GetMagnetOk returns a tuple with the Magnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMagnet

`func (o *SearchDownloadsResponseDataInner) SetMagnet(v string)`

SetMagnet sets Magnet field to given value.

### HasMagnet

`func (o *SearchDownloadsResponseDataInner) HasMagnet() bool`

HasMagnet returns a boolean if a field has been set.

### GetDownloadState

`func (o *SearchDownloadsResponseDataInner) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *SearchDownloadsResponseDataInner) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *SearchDownloadsResponseDataInner) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *SearchDownloadsResponseDataInner) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetDownloadSpeed

`func (o *SearchDownloadsResponseDataInner) GetDownloadSpeed() float32`

GetDownloadSpeed returns the DownloadSpeed field if non-nil, zero value otherwise.

### GetDownloadSpeedOk

`func (o *SearchDownloadsResponseDataInner) GetDownloadSpeedOk() (*float32, bool)`

GetDownloadSpeedOk returns a tuple with the DownloadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadSpeed

`func (o *SearchDownloadsResponseDataInner) SetDownloadSpeed(v float32)`

SetDownloadSpeed sets DownloadSpeed field to given value.

### HasDownloadSpeed

`func (o *SearchDownloadsResponseDataInner) HasDownloadSpeed() bool`

HasDownloadSpeed returns a boolean if a field has been set.

### GetUploadSpeed

`func (o *SearchDownloadsResponseDataInner) GetUploadSpeed() float32`

GetUploadSpeed returns the UploadSpeed field if non-nil, zero value otherwise.

### GetUploadSpeedOk

`func (o *SearchDownloadsResponseDataInner) GetUploadSpeedOk() (*float32, bool)`

GetUploadSpeedOk returns a tuple with the UploadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadSpeed

`func (o *SearchDownloadsResponseDataInner) SetUploadSpeed(v float32)`

SetUploadSpeed sets UploadSpeed field to given value.

### HasUploadSpeed

`func (o *SearchDownloadsResponseDataInner) HasUploadSpeed() bool`

HasUploadSpeed returns a boolean if a field has been set.

### GetSeeds

`func (o *SearchDownloadsResponseDataInner) GetSeeds() int64`

GetSeeds returns the Seeds field if non-nil, zero value otherwise.

### GetSeedsOk

`func (o *SearchDownloadsResponseDataInner) GetSeedsOk() (*int64, bool)`

GetSeedsOk returns a tuple with the Seeds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeeds

`func (o *SearchDownloadsResponseDataInner) SetSeeds(v int64)`

SetSeeds sets Seeds field to given value.

### HasSeeds

`func (o *SearchDownloadsResponseDataInner) HasSeeds() bool`

HasSeeds returns a boolean if a field has been set.

### GetPeers

`func (o *SearchDownloadsResponseDataInner) GetPeers() int64`

GetPeers returns the Peers field if non-nil, zero value otherwise.

### GetPeersOk

`func (o *SearchDownloadsResponseDataInner) GetPeersOk() (*int64, bool)`

GetPeersOk returns a tuple with the Peers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeers

`func (o *SearchDownloadsResponseDataInner) SetPeers(v int64)`

SetPeers sets Peers field to given value.

### HasPeers

`func (o *SearchDownloadsResponseDataInner) HasPeers() bool`

HasPeers returns a boolean if a field has been set.

### GetRatio

`func (o *SearchDownloadsResponseDataInner) GetRatio() float32`

GetRatio returns the Ratio field if non-nil, zero value otherwise.

### GetRatioOk

`func (o *SearchDownloadsResponseDataInner) GetRatioOk() (*float32, bool)`

GetRatioOk returns a tuple with the Ratio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatio

`func (o *SearchDownloadsResponseDataInner) SetRatio(v float32)`

SetRatio sets Ratio field to given value.

### HasRatio

`func (o *SearchDownloadsResponseDataInner) HasRatio() bool`

HasRatio returns a boolean if a field has been set.

### GetEta

`func (o *SearchDownloadsResponseDataInner) GetEta() float32`

GetEta returns the Eta field if non-nil, zero value otherwise.

### GetEtaOk

`func (o *SearchDownloadsResponseDataInner) GetEtaOk() (*float32, bool)`

GetEtaOk returns a tuple with the Eta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEta

`func (o *SearchDownloadsResponseDataInner) SetEta(v float32)`

SetEta sets Eta field to given value.

### HasEta

`func (o *SearchDownloadsResponseDataInner) HasEta() bool`

HasEta returns a boolean if a field has been set.

### GetProgress

`func (o *SearchDownloadsResponseDataInner) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *SearchDownloadsResponseDataInner) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *SearchDownloadsResponseDataInner) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *SearchDownloadsResponseDataInner) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetSize

`func (o *SearchDownloadsResponseDataInner) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *SearchDownloadsResponseDataInner) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *SearchDownloadsResponseDataInner) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *SearchDownloadsResponseDataInner) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetActive

`func (o *SearchDownloadsResponseDataInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *SearchDownloadsResponseDataInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *SearchDownloadsResponseDataInner) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *SearchDownloadsResponseDataInner) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCached

`func (o *SearchDownloadsResponseDataInner) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *SearchDownloadsResponseDataInner) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *SearchDownloadsResponseDataInner) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *SearchDownloadsResponseDataInner) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetAirlocked

`func (o *SearchDownloadsResponseDataInner) GetAirlocked() bool`

GetAirlocked returns the Airlocked field if non-nil, zero value otherwise.

### GetAirlockedOk

`func (o *SearchDownloadsResponseDataInner) GetAirlockedOk() (*bool, bool)`

GetAirlockedOk returns a tuple with the Airlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirlocked

`func (o *SearchDownloadsResponseDataInner) SetAirlocked(v bool)`

SetAirlocked sets Airlocked field to given value.

### HasAirlocked

`func (o *SearchDownloadsResponseDataInner) HasAirlocked() bool`

HasAirlocked returns a boolean if a field has been set.

### GetPrivate

`func (o *SearchDownloadsResponseDataInner) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *SearchDownloadsResponseDataInner) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *SearchDownloadsResponseDataInner) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *SearchDownloadsResponseDataInner) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetSeedTorrent

`func (o *SearchDownloadsResponseDataInner) GetSeedTorrent() bool`

GetSeedTorrent returns the SeedTorrent field if non-nil, zero value otherwise.

### GetSeedTorrentOk

`func (o *SearchDownloadsResponseDataInner) GetSeedTorrentOk() (*bool, bool)`

GetSeedTorrentOk returns a tuple with the SeedTorrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeedTorrent

`func (o *SearchDownloadsResponseDataInner) SetSeedTorrent(v bool)`

SetSeedTorrent sets SeedTorrent field to given value.

### HasSeedTorrent

`func (o *SearchDownloadsResponseDataInner) HasSeedTorrent() bool`

HasSeedTorrent returns a boolean if a field has been set.

### GetCachedAt

`func (o *SearchDownloadsResponseDataInner) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *SearchDownloadsResponseDataInner) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *SearchDownloadsResponseDataInner) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *SearchDownloadsResponseDataInner) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetTags

`func (o *SearchDownloadsResponseDataInner) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SearchDownloadsResponseDataInner) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SearchDownloadsResponseDataInner) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SearchDownloadsResponseDataInner) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


