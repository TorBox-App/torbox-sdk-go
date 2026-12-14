# CreateTorrentResponseDataDetailsFilesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**Md5** | Pointer to **interface{}** |  | [optional] 
**Hash** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **int64** |  | [optional] 
**Zipped** | Pointer to **bool** |  | [optional] 
**S3Path** | Pointer to **string** |  | [optional] 
**Infected** | Pointer to **bool** |  | [optional] 
**Mimetype** | Pointer to **string** |  | [optional] 
**ShortName** | Pointer to **string** |  | [optional] 
**AbsolutePath** | Pointer to **string** |  | [optional] 
**OpensubtitlesHash** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewCreateTorrentResponseDataDetailsFilesInner

`func NewCreateTorrentResponseDataDetailsFilesInner() *CreateTorrentResponseDataDetailsFilesInner`

NewCreateTorrentResponseDataDetailsFilesInner instantiates a new CreateTorrentResponseDataDetailsFilesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateTorrentResponseDataDetailsFilesInnerWithDefaults

`func NewCreateTorrentResponseDataDetailsFilesInnerWithDefaults() *CreateTorrentResponseDataDetailsFilesInner`

NewCreateTorrentResponseDataDetailsFilesInnerWithDefaults instantiates a new CreateTorrentResponseDataDetailsFilesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMd5

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetMd5() interface{}`

GetMd5 returns the Md5 field if non-nil, zero value otherwise.

### GetMd5Ok

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetMd5Ok() (*interface{}, bool)`

GetMd5Ok returns a tuple with the Md5 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMd5

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetMd5(v interface{})`

SetMd5 sets Md5 field to given value.

### HasMd5

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasMd5() bool`

HasMd5 returns a boolean if a field has been set.

### SetMd5Nil

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetMd5Nil(b bool)`

 SetMd5Nil sets the value for Md5 to be an explicit nil

### UnsetMd5
`func (o *CreateTorrentResponseDataDetailsFilesInner) UnsetMd5()`

UnsetMd5 ensures that no value is present for Md5, not even an explicit nil
### GetHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetHash(v string)`

SetHash sets Hash field to given value.

### HasHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasHash() bool`

HasHash returns a boolean if a field has been set.

### GetName

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSize

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetSize() int64`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetSizeOk() (*int64, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetSize(v int64)`

SetSize sets Size field to given value.

### HasSize

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetZipped

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetZipped() bool`

GetZipped returns the Zipped field if non-nil, zero value otherwise.

### GetZippedOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetZippedOk() (*bool, bool)`

GetZippedOk returns a tuple with the Zipped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZipped

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetZipped(v bool)`

SetZipped sets Zipped field to given value.

### HasZipped

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasZipped() bool`

HasZipped returns a boolean if a field has been set.

### GetS3Path

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetS3Path() string`

GetS3Path returns the S3Path field if non-nil, zero value otherwise.

### GetS3PathOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetS3PathOk() (*string, bool)`

GetS3PathOk returns a tuple with the S3Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetS3Path

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetS3Path(v string)`

SetS3Path sets S3Path field to given value.

### HasS3Path

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasS3Path() bool`

HasS3Path returns a boolean if a field has been set.

### GetInfected

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetInfected() bool`

GetInfected returns the Infected field if non-nil, zero value otherwise.

### GetInfectedOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetInfectedOk() (*bool, bool)`

GetInfectedOk returns a tuple with the Infected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInfected

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetInfected(v bool)`

SetInfected sets Infected field to given value.

### HasInfected

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasInfected() bool`

HasInfected returns a boolean if a field has been set.

### GetMimetype

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetMimetype() string`

GetMimetype returns the Mimetype field if non-nil, zero value otherwise.

### GetMimetypeOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetMimetypeOk() (*string, bool)`

GetMimetypeOk returns a tuple with the Mimetype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMimetype

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetMimetype(v string)`

SetMimetype sets Mimetype field to given value.

### HasMimetype

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasMimetype() bool`

HasMimetype returns a boolean if a field has been set.

### GetShortName

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetShortName() string`

GetShortName returns the ShortName field if non-nil, zero value otherwise.

### GetShortNameOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetShortNameOk() (*string, bool)`

GetShortNameOk returns a tuple with the ShortName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShortName

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetShortName(v string)`

SetShortName sets ShortName field to given value.

### HasShortName

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasShortName() bool`

HasShortName returns a boolean if a field has been set.

### GetAbsolutePath

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetAbsolutePath() string`

GetAbsolutePath returns the AbsolutePath field if non-nil, zero value otherwise.

### GetAbsolutePathOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetAbsolutePathOk() (*string, bool)`

GetAbsolutePathOk returns a tuple with the AbsolutePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbsolutePath

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetAbsolutePath(v string)`

SetAbsolutePath sets AbsolutePath field to given value.

### HasAbsolutePath

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasAbsolutePath() bool`

HasAbsolutePath returns a boolean if a field has been set.

### GetOpensubtitlesHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetOpensubtitlesHash() interface{}`

GetOpensubtitlesHash returns the OpensubtitlesHash field if non-nil, zero value otherwise.

### GetOpensubtitlesHashOk

`func (o *CreateTorrentResponseDataDetailsFilesInner) GetOpensubtitlesHashOk() (*interface{}, bool)`

GetOpensubtitlesHashOk returns a tuple with the OpensubtitlesHash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpensubtitlesHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetOpensubtitlesHash(v interface{})`

SetOpensubtitlesHash sets OpensubtitlesHash field to given value.

### HasOpensubtitlesHash

`func (o *CreateTorrentResponseDataDetailsFilesInner) HasOpensubtitlesHash() bool`

HasOpensubtitlesHash returns a boolean if a field has been set.

### SetOpensubtitlesHashNil

`func (o *CreateTorrentResponseDataDetailsFilesInner) SetOpensubtitlesHashNil(b bool)`

 SetOpensubtitlesHashNil sets the value for OpensubtitlesHash to be an explicit nil

### UnsetOpensubtitlesHash
`func (o *CreateTorrentResponseDataDetailsFilesInner) UnsetOpensubtitlesHash()`

UnsetOpensubtitlesHash ensures that no value is present for OpensubtitlesHash, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


