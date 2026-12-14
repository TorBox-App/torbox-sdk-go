# GetTorrentResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**AuthId** | Pointer to **string** |  | [optional] 
**Server** | Pointer to **float32** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Magnet** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**DownloadState** | Pointer to **string** |  | [optional] 
**Seeds** | Pointer to **int64** |  | [optional] 
**Peers** | Pointer to **int64** |  | [optional] 
**Ratio** | Pointer to **float32** |  | [optional] 
**Progress** | Pointer to **float32** |  | [optional] 
**DownloadSpeed** | Pointer to **float32** |  | [optional] 
**UploadSpeed** | Pointer to **float32** |  | [optional] 
**Eta** | Pointer to **float32** |  | [optional] 
**TorrentFile** | Pointer to **bool** |  | [optional] 
**ExpiresAt** | Pointer to **string** |  | [optional] 
**DownloadPresent** | Pointer to **bool** |  | [optional] 
**Files** | Pointer to [**[]GetTorrentListResponseDataInnerFilesInner**](GetTorrentListResponseDataInnerFilesInner.md) |  | [optional] 
**DownloadPath** | Pointer to **string** |  | [optional] 
**Availability** | Pointer to **float32** |  | [optional] 
**DownloadFinished** | Pointer to **bool** |  | [optional] 
**Tracker** | Pointer to **string** |  | [optional] 
**TotalUploaded** | Pointer to **int64** |  | [optional] 
**TotalDownloaded** | Pointer to **int64** |  | [optional] 
**Cached** | Pointer to **bool** |  | [optional] 
**Owner** | Pointer to **string** |  | [optional] 
**SeedTorrent** | Pointer to **bool** |  | [optional] 
**AllowZipped** | Pointer to **bool** |  | [optional] 
**LongTermSeeding** | Pointer to **bool** |  | [optional] 
**TrackerMessage** | Pointer to **string** |  | [optional] 
**CachedAt** | Pointer to **string** |  | [optional] 
**Private** | Pointer to **bool** |  | [optional] 
**AlternativeHashes** | Pointer to **[]string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Airlocked** | Pointer to **bool** |  | [optional] 

## Methods

### NewGetTorrentResponseData

`func NewGetTorrentResponseData() *GetTorrentResponseData`

NewGetTorrentResponseData instantiates a new GetTorrentResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetTorrentResponseDataWithDefaults

`func NewGetTorrentResponseDataWithDefaults() *GetTorrentResponseData`

NewGetTorrentResponseDataWithDefaults instantiates a new GetTorrentResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetTorrentResponseData) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetTorrentResponseData) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetTorrentResponseData) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *GetTorrentResponseData) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAuthId

`func (o *GetTorrentResponseData) GetAuthId() string`

GetAuthId returns the AuthId field if non-nil, zero value otherwise.

### GetAuthIdOk

`func (o *GetTorrentResponseData) GetAuthIdOk() (*string, bool)`

GetAuthIdOk returns a tuple with the AuthId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthId

`func (o *GetTorrentResponseData) SetAuthId(v string)`

SetAuthId sets AuthId field to given value.

### HasAuthId

`func (o *GetTorrentResponseData) HasAuthId() bool`

HasAuthId returns a boolean if a field has been set.

### GetServer

`func (o *GetTorrentResponseData) GetServer() float32`

GetServer returns the Server field if non-nil, zero value otherwise.

### GetServerOk

`func (o *GetTorrentResponseData) GetServerOk() (*float32, bool)`

GetServerOk returns a tuple with the Server field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServer

`func (o *GetTorrentResponseData) SetServer(v float32)`

SetServer sets Server field to given value.

### HasServer

`func (o *GetTorrentResponseData) HasServer() bool`

HasServer returns a boolean if a field has been set.

### GetHash

`func (o *GetTorrentResponseData) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *GetTorrentResponseData) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *GetTorrentResponseData) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *GetTorrentResponseData) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetName

`func (o *GetTorrentResponseData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetTorrentResponseData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetTorrentResponseData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetTorrentResponseData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetMagnet

`func (o *GetTorrentResponseData) GetMagnet() string`

GetMagnet returns the Magnet field if non-nil, zero value otherwise.

### GetMagnetOk

`func (o *GetTorrentResponseData) GetMagnetOk() (*string, bool)`

GetMagnetOk returns a tuple with the Magnet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMagnet

`func (o *GetTorrentResponseData) SetMagnet(v string)`

SetMagnet sets Magnet field to given value.

### HasMagnet

`func (o *GetTorrentResponseData) HasMagnet() bool`

HasMagnet returns a boolean if a field has been set.

### GetSize

`func (o *GetTorrentResponseData) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *GetTorrentResponseData) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *GetTorrentResponseData) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *GetTorrentResponseData) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetActive

`func (o *GetTorrentResponseData) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *GetTorrentResponseData) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *GetTorrentResponseData) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *GetTorrentResponseData) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetTorrentResponseData) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetTorrentResponseData) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetTorrentResponseData) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetTorrentResponseData) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetTorrentResponseData) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetTorrentResponseData) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetTorrentResponseData) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetTorrentResponseData) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetDownloadState

`func (o *GetTorrentResponseData) GetDownloadState() string`

GetDownloadState returns the DownloadState field if non-nil, zero value otherwise.

### GetDownloadStateOk

`func (o *GetTorrentResponseData) GetDownloadStateOk() (*string, bool)`

GetDownloadStateOk returns a tuple with the DownloadState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadState

`func (o *GetTorrentResponseData) SetDownloadState(v string)`

SetDownloadState sets DownloadState field to given value.

### HasDownloadState

`func (o *GetTorrentResponseData) HasDownloadState() bool`

HasDownloadState returns a boolean if a field has been set.

### GetSeeds

`func (o *GetTorrentResponseData) GetSeeds() int64`

GetSeeds returns the Seeds field if non-nil, zero value otherwise.

### GetSeedsOk

`func (o *GetTorrentResponseData) GetSeedsOk() (*int64, bool)`

GetSeedsOk returns a tuple with the Seeds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeeds

`func (o *GetTorrentResponseData) SetSeeds(v int64)`

SetSeeds sets Seeds field to given value.

### HasSeeds

`func (o *GetTorrentResponseData) HasSeeds() bool`

HasSeeds returns a boolean if a field has been set.

### GetPeers

`func (o *GetTorrentResponseData) GetPeers() int64`

GetPeers returns the Peers field if non-nil, zero value otherwise.

### GetPeersOk

`func (o *GetTorrentResponseData) GetPeersOk() (*int64, bool)`

GetPeersOk returns a tuple with the Peers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeers

`func (o *GetTorrentResponseData) SetPeers(v int64)`

SetPeers sets Peers field to given value.

### HasPeers

`func (o *GetTorrentResponseData) HasPeers() bool`

HasPeers returns a boolean if a field has been set.

### GetRatio

`func (o *GetTorrentResponseData) GetRatio() float32`

GetRatio returns the Ratio field if non-nil, zero value otherwise.

### GetRatioOk

`func (o *GetTorrentResponseData) GetRatioOk() (*float32, bool)`

GetRatioOk returns a tuple with the Ratio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRatio

`func (o *GetTorrentResponseData) SetRatio(v float32)`

SetRatio sets Ratio field to given value.

### HasRatio

`func (o *GetTorrentResponseData) HasRatio() bool`

HasRatio returns a boolean if a field has been set.

### GetProgress

`func (o *GetTorrentResponseData) GetProgress() float32`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *GetTorrentResponseData) GetProgressOk() (*float32, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *GetTorrentResponseData) SetProgress(v float32)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *GetTorrentResponseData) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetDownloadSpeed

`func (o *GetTorrentResponseData) GetDownloadSpeed() float32`

GetDownloadSpeed returns the DownloadSpeed field if non-nil, zero value otherwise.

### GetDownloadSpeedOk

`func (o *GetTorrentResponseData) GetDownloadSpeedOk() (*float32, bool)`

GetDownloadSpeedOk returns a tuple with the DownloadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadSpeed

`func (o *GetTorrentResponseData) SetDownloadSpeed(v float32)`

SetDownloadSpeed sets DownloadSpeed field to given value.

### HasDownloadSpeed

`func (o *GetTorrentResponseData) HasDownloadSpeed() bool`

HasDownloadSpeed returns a boolean if a field has been set.

### GetUploadSpeed

`func (o *GetTorrentResponseData) GetUploadSpeed() float32`

GetUploadSpeed returns the UploadSpeed field if non-nil, zero value otherwise.

### GetUploadSpeedOk

`func (o *GetTorrentResponseData) GetUploadSpeedOk() (*float32, bool)`

GetUploadSpeedOk returns a tuple with the UploadSpeed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadSpeed

`func (o *GetTorrentResponseData) SetUploadSpeed(v float32)`

SetUploadSpeed sets UploadSpeed field to given value.

### HasUploadSpeed

`func (o *GetTorrentResponseData) HasUploadSpeed() bool`

HasUploadSpeed returns a boolean if a field has been set.

### GetEta

`func (o *GetTorrentResponseData) GetEta() float32`

GetEta returns the Eta field if non-nil, zero value otherwise.

### GetEtaOk

`func (o *GetTorrentResponseData) GetEtaOk() (*float32, bool)`

GetEtaOk returns a tuple with the Eta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEta

`func (o *GetTorrentResponseData) SetEta(v float32)`

SetEta sets Eta field to given value.

### HasEta

`func (o *GetTorrentResponseData) HasEta() bool`

HasEta returns a boolean if a field has been set.

### GetTorrentFile

`func (o *GetTorrentResponseData) GetTorrentFile() bool`

GetTorrentFile returns the TorrentFile field if non-nil, zero value otherwise.

### GetTorrentFileOk

`func (o *GetTorrentResponseData) GetTorrentFileOk() (*bool, bool)`

GetTorrentFileOk returns a tuple with the TorrentFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTorrentFile

`func (o *GetTorrentResponseData) SetTorrentFile(v bool)`

SetTorrentFile sets TorrentFile field to given value.

### HasTorrentFile

`func (o *GetTorrentResponseData) HasTorrentFile() bool`

HasTorrentFile returns a boolean if a field has been set.

### GetExpiresAt

`func (o *GetTorrentResponseData) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *GetTorrentResponseData) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *GetTorrentResponseData) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *GetTorrentResponseData) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetDownloadPresent

`func (o *GetTorrentResponseData) GetDownloadPresent() bool`

GetDownloadPresent returns the DownloadPresent field if non-nil, zero value otherwise.

### GetDownloadPresentOk

`func (o *GetTorrentResponseData) GetDownloadPresentOk() (*bool, bool)`

GetDownloadPresentOk returns a tuple with the DownloadPresent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPresent

`func (o *GetTorrentResponseData) SetDownloadPresent(v bool)`

SetDownloadPresent sets DownloadPresent field to given value.

### HasDownloadPresent

`func (o *GetTorrentResponseData) HasDownloadPresent() bool`

HasDownloadPresent returns a boolean if a field has been set.

### GetFiles

`func (o *GetTorrentResponseData) GetFiles() []GetTorrentListResponseDataInnerFilesInner`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *GetTorrentResponseData) GetFilesOk() (*[]GetTorrentListResponseDataInnerFilesInner, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *GetTorrentResponseData) SetFiles(v []GetTorrentListResponseDataInnerFilesInner)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *GetTorrentResponseData) HasFiles() bool`

HasFiles returns a boolean if a field has been set.

### GetDownloadPath

`func (o *GetTorrentResponseData) GetDownloadPath() string`

GetDownloadPath returns the DownloadPath field if non-nil, zero value otherwise.

### GetDownloadPathOk

`func (o *GetTorrentResponseData) GetDownloadPathOk() (*string, bool)`

GetDownloadPathOk returns a tuple with the DownloadPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadPath

`func (o *GetTorrentResponseData) SetDownloadPath(v string)`

SetDownloadPath sets DownloadPath field to given value.

### HasDownloadPath

`func (o *GetTorrentResponseData) HasDownloadPath() bool`

HasDownloadPath returns a boolean if a field has been set.

### GetAvailability

`func (o *GetTorrentResponseData) GetAvailability() float32`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *GetTorrentResponseData) GetAvailabilityOk() (*float32, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *GetTorrentResponseData) SetAvailability(v float32)`

SetAvailability sets Availability field to given value.

### HasAvailability

`func (o *GetTorrentResponseData) HasAvailability() bool`

HasAvailability returns a boolean if a field has been set.

### GetDownloadFinished

`func (o *GetTorrentResponseData) GetDownloadFinished() bool`

GetDownloadFinished returns the DownloadFinished field if non-nil, zero value otherwise.

### GetDownloadFinishedOk

`func (o *GetTorrentResponseData) GetDownloadFinishedOk() (*bool, bool)`

GetDownloadFinishedOk returns a tuple with the DownloadFinished field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadFinished

`func (o *GetTorrentResponseData) SetDownloadFinished(v bool)`

SetDownloadFinished sets DownloadFinished field to given value.

### HasDownloadFinished

`func (o *GetTorrentResponseData) HasDownloadFinished() bool`

HasDownloadFinished returns a boolean if a field has been set.

### GetTracker

`func (o *GetTorrentResponseData) GetTracker() string`

GetTracker returns the Tracker field if non-nil, zero value otherwise.

### GetTrackerOk

`func (o *GetTorrentResponseData) GetTrackerOk() (*string, bool)`

GetTrackerOk returns a tuple with the Tracker field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracker

`func (o *GetTorrentResponseData) SetTracker(v string)`

SetTracker sets Tracker field to given value.

### HasTracker

`func (o *GetTorrentResponseData) HasTracker() bool`

HasTracker returns a boolean if a field has been set.

### GetTotalUploaded

`func (o *GetTorrentResponseData) GetTotalUploaded() int64`

GetTotalUploaded returns the TotalUploaded field if non-nil, zero value otherwise.

### GetTotalUploadedOk

`func (o *GetTorrentResponseData) GetTotalUploadedOk() (*int64, bool)`

GetTotalUploadedOk returns a tuple with the TotalUploaded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalUploaded

`func (o *GetTorrentResponseData) SetTotalUploaded(v int64)`

SetTotalUploaded sets TotalUploaded field to given value.

### HasTotalUploaded

`func (o *GetTorrentResponseData) HasTotalUploaded() bool`

HasTotalUploaded returns a boolean if a field has been set.

### GetTotalDownloaded

`func (o *GetTorrentResponseData) GetTotalDownloaded() int64`

GetTotalDownloaded returns the TotalDownloaded field if non-nil, zero value otherwise.

### GetTotalDownloadedOk

`func (o *GetTorrentResponseData) GetTotalDownloadedOk() (*int64, bool)`

GetTotalDownloadedOk returns a tuple with the TotalDownloaded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalDownloaded

`func (o *GetTorrentResponseData) SetTotalDownloaded(v int64)`

SetTotalDownloaded sets TotalDownloaded field to given value.

### HasTotalDownloaded

`func (o *GetTorrentResponseData) HasTotalDownloaded() bool`

HasTotalDownloaded returns a boolean if a field has been set.

### GetCached

`func (o *GetTorrentResponseData) GetCached() bool`

GetCached returns the Cached field if non-nil, zero value otherwise.

### GetCachedOk

`func (o *GetTorrentResponseData) GetCachedOk() (*bool, bool)`

GetCachedOk returns a tuple with the Cached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCached

`func (o *GetTorrentResponseData) SetCached(v bool)`

SetCached sets Cached field to given value.

### HasCached

`func (o *GetTorrentResponseData) HasCached() bool`

HasCached returns a boolean if a field has been set.

### GetOwner

`func (o *GetTorrentResponseData) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *GetTorrentResponseData) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *GetTorrentResponseData) SetOwner(v string)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *GetTorrentResponseData) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### GetSeedTorrent

`func (o *GetTorrentResponseData) GetSeedTorrent() bool`

GetSeedTorrent returns the SeedTorrent field if non-nil, zero value otherwise.

### GetSeedTorrentOk

`func (o *GetTorrentResponseData) GetSeedTorrentOk() (*bool, bool)`

GetSeedTorrentOk returns a tuple with the SeedTorrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeedTorrent

`func (o *GetTorrentResponseData) SetSeedTorrent(v bool)`

SetSeedTorrent sets SeedTorrent field to given value.

### HasSeedTorrent

`func (o *GetTorrentResponseData) HasSeedTorrent() bool`

HasSeedTorrent returns a boolean if a field has been set.

### GetAllowZipped

`func (o *GetTorrentResponseData) GetAllowZipped() bool`

GetAllowZipped returns the AllowZipped field if non-nil, zero value otherwise.

### GetAllowZippedOk

`func (o *GetTorrentResponseData) GetAllowZippedOk() (*bool, bool)`

GetAllowZippedOk returns a tuple with the AllowZipped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowZipped

`func (o *GetTorrentResponseData) SetAllowZipped(v bool)`

SetAllowZipped sets AllowZipped field to given value.

### HasAllowZipped

`func (o *GetTorrentResponseData) HasAllowZipped() bool`

HasAllowZipped returns a boolean if a field has been set.

### GetLongTermSeeding

`func (o *GetTorrentResponseData) GetLongTermSeeding() bool`

GetLongTermSeeding returns the LongTermSeeding field if non-nil, zero value otherwise.

### GetLongTermSeedingOk

`func (o *GetTorrentResponseData) GetLongTermSeedingOk() (*bool, bool)`

GetLongTermSeedingOk returns a tuple with the LongTermSeeding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongTermSeeding

`func (o *GetTorrentResponseData) SetLongTermSeeding(v bool)`

SetLongTermSeeding sets LongTermSeeding field to given value.

### HasLongTermSeeding

`func (o *GetTorrentResponseData) HasLongTermSeeding() bool`

HasLongTermSeeding returns a boolean if a field has been set.

### GetTrackerMessage

`func (o *GetTorrentResponseData) GetTrackerMessage() string`

GetTrackerMessage returns the TrackerMessage field if non-nil, zero value otherwise.

### GetTrackerMessageOk

`func (o *GetTorrentResponseData) GetTrackerMessageOk() (*string, bool)`

GetTrackerMessageOk returns a tuple with the TrackerMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrackerMessage

`func (o *GetTorrentResponseData) SetTrackerMessage(v string)`

SetTrackerMessage sets TrackerMessage field to given value.

### HasTrackerMessage

`func (o *GetTorrentResponseData) HasTrackerMessage() bool`

HasTrackerMessage returns a boolean if a field has been set.

### GetCachedAt

`func (o *GetTorrentResponseData) GetCachedAt() string`

GetCachedAt returns the CachedAt field if non-nil, zero value otherwise.

### GetCachedAtOk

`func (o *GetTorrentResponseData) GetCachedAtOk() (*string, bool)`

GetCachedAtOk returns a tuple with the CachedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedAt

`func (o *GetTorrentResponseData) SetCachedAt(v string)`

SetCachedAt sets CachedAt field to given value.

### HasCachedAt

`func (o *GetTorrentResponseData) HasCachedAt() bool`

HasCachedAt returns a boolean if a field has been set.

### GetPrivate

`func (o *GetTorrentResponseData) GetPrivate() bool`

GetPrivate returns the Private field if non-nil, zero value otherwise.

### GetPrivateOk

`func (o *GetTorrentResponseData) GetPrivateOk() (*bool, bool)`

GetPrivateOk returns a tuple with the Private field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivate

`func (o *GetTorrentResponseData) SetPrivate(v bool)`

SetPrivate sets Private field to given value.

### HasPrivate

`func (o *GetTorrentResponseData) HasPrivate() bool`

HasPrivate returns a boolean if a field has been set.

### GetAlternativeHashes

`func (o *GetTorrentResponseData) GetAlternativeHashes() []string`

GetAlternativeHashes returns the AlternativeHashes field if non-nil, zero value otherwise.

### GetAlternativeHashesOk

`func (o *GetTorrentResponseData) GetAlternativeHashesOk() (*[]string, bool)`

GetAlternativeHashesOk returns a tuple with the AlternativeHashes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternativeHashes

`func (o *GetTorrentResponseData) SetAlternativeHashes(v []string)`

SetAlternativeHashes sets AlternativeHashes field to given value.

### HasAlternativeHashes

`func (o *GetTorrentResponseData) HasAlternativeHashes() bool`

HasAlternativeHashes returns a boolean if a field has been set.

### GetTags

`func (o *GetTorrentResponseData) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *GetTorrentResponseData) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *GetTorrentResponseData) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *GetTorrentResponseData) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetAirlocked

`func (o *GetTorrentResponseData) GetAirlocked() bool`

GetAirlocked returns the Airlocked field if non-nil, zero value otherwise.

### GetAirlockedOk

`func (o *GetTorrentResponseData) GetAirlockedOk() (*bool, bool)`

GetAirlockedOk returns a tuple with the Airlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAirlocked

`func (o *GetTorrentResponseData) SetAirlocked(v bool)`

SetAirlocked sets Airlocked field to given value.

### HasAirlocked

`func (o *GetTorrentResponseData) HasAirlocked() bool`

HasAirlocked returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


