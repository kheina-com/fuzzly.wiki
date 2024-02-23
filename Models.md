[See the client page for how to retrieve and use these models](./Client)


### `fuzzly.models.post.Post`
```python
class Post(BaseModel):
	post_id: PostId
	title: Optional[str]
	description: Optional[str]
	user: UserPortable
	score: Optional[Score]
	rating: Rating
	parent: Optional[PostId]
	privacy: Privacy
	created: Optional[datetime]
	updated: Optional[datetime]
	filename: Optional[str]
	media_type: Optional[MediaType]
	size: Optional[PostSize]
	blocked: bool
```

#### subtypes
- [`PostId`](#fuzzlymodelspostid)
- [`UserPortable`](#fuzzlymodelsuserportable)
- [`Score`](#fuzzlymodelsscore)
- [`Rating`](#fuzzlymodelsrating)
- [`Privacy`](#fuzzlymodelsprivacy)
- [`MediaType`](#fuzzlymodelspostmediatype)
- [`PostSize`](#fuzzlymodelspostsize)


### `fuzzly.models.PostId`
automatically converts post ids in int, byte, or string format to their user-friendly str format.
also checks for valid values.

```python
PostId(123)
PostId('abcd1234')
PostId(b'abc123')
```


### `fuzzly.models.PostSort`
```python
class PostSort(Enum):
	new: str = 'new'
	old: str = 'old'
	top: str = 'top'
	hot: str = 'hot'
	best: str = 'best'
	controversial: str = 'controversial'
```


### `fuzzly.models.tag.Tag`
```python
class Tag(BaseModel):
	tag: str
	owner: Optional[UserPortable]
	group: TagGroupPortable
	deprecated: bool
	inherited_tags: List[str]
	description: Optional[str]
	count: int
```

#### subtypes
- [`UserPortable`](#fuzzlymodelsuserportable)
- [`TagGroupPortable`](#fuzzlymodelstagtaggroupportable)


### `fuzzly.models.tag.TagGroups`
```python
class TagGroups(Dict[TagGroupPortable, List[str]]) :
	pass
```


### `fuzzly.models.set.Set`
```python
class Set(BaseModel):
	set_id: SetId
	owner: UserPortable
	count: int
	title: Optional[str]
	description: Optional[str]
	privacy: UserPrivacy
	created: datetime
	updated: datetime
	first: Optional[Post]
	last: Optional[Post]
```

#### subtypes
- [`SetId`](#fuzzlymodelssetid)
- [`UserPortable`](#fuzzlymodelsuserportable)
- [`UserPrivacy`](#fuzzlymodelsuserprivacy)
- [`Post`](#fuzzlymodelspostpost)


### `fuzzly.models.SetId`
automatically converts set ids in int, byte, or string format to their user-friendly str format.
also checks for valid values.

```python
SetId(123)
SetId('abc-123')
SetId(b'abcde')
```


### `fuzzly.models.set.PostSet`
```python
class PostSet(Set):
	set_id: SetId
	owner: UserPortable
	count: int
	title: Optional[str]
	description: Optional[str]
	privacy: UserPrivacy
	created: datetime
	updated: datetime
	first: Optional[Post]
	last: Optional[Post]
	neighbors: SetNeighbors
```

#### subtypes
- [`SetId`](#fuzzlymodelssetid)
- [`UserPortable`](#fuzzlymodelsuserportable)
- [`UserPrivacy`](#fuzzlymodelsuserprivacy)
- [`Post`](#fuzzlymodelspostpost)
- [`SetNeighbors`](#fuzzlymodelssetsetneighbors)


### `fuzzly.models.UserPortable`
```python
class UserPortable(BaseModel):
	name: str
	handle: str
	privacy: UserPrivacy
	icon: Optional[PostId]
	verified: Optional[Verified]
	following: Optional[bool]
```

#### subtypes
- [`UserPrivacy`](#fuzzlymodelsuserprivacy)
- [`PostId`](#fuzzlymodelspostid)
- [`Verified`](#fuzzlymodelsverified)


### `fuzzly.models.Score`
```python
class Score(BaseModel):
	up: int
	down: int
	total: int
	user_vote: int
```


### `fuzzly.models.Rating`
```python
class Rating(Enum):
	general: str = 'general'
	mature: str = 'mature'
	explicit: str = 'explicit'
```


### `fuzzly.models.Privacy`
```python
class Privacy(Enum):
	public: str = 'public'
	unlisted: str = 'unlisted'
	private: str = 'private'
	unpublished: str = 'unpublished'
	draft: str = 'draft'
```


### `fuzzly.models.post.MediaType`
```python
class MediaType(BaseModel):
	file_type: str
	mime_type: str
```


### `fuzzly.models.PostSize`
```python
class PostSize(BaseModel):
	width: int
	height: int
```


### `fuzzly.models.tag.TagGroupPortable`
```python
class TagGroupPortable(Enum):
	artist: str = 'artist'
	subject: str = 'subject'
	sponsor: str = 'sponsor'
	species: str = 'species'
	gender: str = 'gender'
	misc: str = 'misc'
```


### `fuzzly.models.UserPrivacy`
```python
class UserPrivacy(Enum):
	public: str = 'public'
	private: str = 'private'
```


### `fuzzly.models.set.SetNeighbors`
```python
class SetNeighbors(BaseModel):
	index: int
	before: List[Optional[Post]]
	after: List[Optional[Post]]
```

#### subtypes
- [`Post`](#fuzzlymodelspostpost)


### `fuzzly.models.Verified`
```python
class Verified(Enum):
	artist: str = 'artist'
	mod: str = 'mod'
	admin: str = 'admin'
```