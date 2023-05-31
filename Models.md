[See the client page for how to retrieve and use these models](./Client)

## Post Models

### `fuzzly.models.post.Post`
```python
class Post(BaseModel) :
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
- [`PostId`](#fuzzlymodelspostpostid)
- [`UserPortable`](#fuzzlymodelsuseruserportable)
- [`Score`](#fuzzlymodelspostscore)
- [`Rating`](#fuzzlymodelspostrating)
- [`Privacy`](#fuzzlymodelspostprivacy)
- [`MediaType`](#fuzzlymodelspostmediatype)
- [`PostSize`](#fuzzlymodelspostpostsize)


### `fuzzly.models.post.PostId`
```python
PostId: ConstrainedStr = constr(regex=r'^[a-zA-Z0-9_-]{8}$')
```


### `fuzzly.models.post.Score`
```python
class Score(BaseModel) :
	up: int
	down: int
	total: int
	user_vote: int
```
`user_vote` will always be one of: `0`, `1`, `-1`. Representing, in order, no vote, up vote, down vote made by the requesting user.  
If the user is not logged in, `0` will always be returned.


### `fuzzly.models.post.Rating`
```python
@unique
class Rating(Enum) :
	general: str = 'general'
	mature: str = 'mature'
	explicit: str = 'explicit'
```


### `fuzzly.models.post.Privacy`
```python
@unique
class Privacy(Enum) :
	public: str = 'public'
	unlisted: str = 'unlisted'
	private: str = 'private'
	unpublished: str = 'unpublished'
	draft: str = 'draft'
```


### `fuzzly.models.post.MediaType`
```python
class MediaType(BaseModel) :
	file_type: str
	mime_type: str
```


### `fuzzly.models.post.PostSize`
```python
class PostSize(BaseModel) :
	width: int
	height: int
```


### `fuzzly.models.post.PostSort`
```python
@unique
class PostSort(Enum) :
	new: str = 'new'
	old: str = 'old'
	top: str = 'top'
	hot: str = 'hot'
	best: str = 'best'
	controversial: str = 'controversial'
```


## User Models

### `fuzzly.models.user.User`
```python
class User(BaseModel) :
	name: str
	handle: str
	privacy: UserPrivacy
	icon: Optional[PostId]
	banner: Optional[PostId]
	website: Optional[str]
	created: datetime
	description: Optional[str]
	verified: Optional[Verified]
	following: Optional[bool]
	badges: List[Badge]
```

#### subtypes
- [`UserPrivacy`](#fuzzlymodelsuseruserprivacy)
- [`PostId`](#fuzzlymodelspostpostid)
- [`Verified`](#fuzzlymodelsuserverified)
- [`Badge`](#fuzzlymodelsuserbadge)

#### methods
##### `fuzzly.models.user.User.portable(self) -> UserPortable`
```python
user: User
user.portable()
```

#### returns
- [`UserPortable`](#fuzzlymodelsuseruserportable)


### `fuzzly.models.user.UserPortable`
```python
class UserPortable(BaseModel) :
	name: str
	handle: str
	privacy: UserPrivacy
	icon: Optional[PostId]
	verified: Optional[Verified]
	following: Optional[bool]
```

#### subtypes
- [`UserPrivacy`](#fuzzlymodelsuseruserprivacy)
- [`PostId`](#fuzzlymodelspostpostid)
- [`Verified`](#fuzzlymodelsuserverified)


### `fuzzly.models.user.UserPrivacy`
```python
@unique
class UserPrivacy(Enum) :
	public: str = 'public'
	private: str = 'private'
```


### `fuzzly.models.user.Verified`
```python
@unique
class Verified(Enum) :
	artist: str = 'artist'
	mod: str = 'mod'
	admin: str = 'admin'
```


### `fuzzly.models.user.Badge`
```python
class Badge(BaseModel) :
	emoji: str
	label: str
```


## Tag Models

### `fuzzly.models.tag.Tag`
```python
class Tag(BaseModel) :
	tag: str
	owner: Optional[UserPortable]
	group: TagGroupPortable
	deprecated: bool
	inherited_tags: List[str]
	description: Optional[str]
	count: int
```

#### subtypes
- [`UserPortable`](#fuzzlymodelsuseruserportable)
- [`TagGroupPortable`](#fuzzlymodelstagtaggroupportable)


### `fuzzly.models.tag.TagGroupPortable`
```python
@unique
class TagGroupPortable(Enum) :
	artist: str = 'artist'
	subject: str = 'subject'
	sponsor: str = 'sponsor'
	species: str = 'species'
	gender: str = 'gender'
	misc: str = 'misc'
```


### `fuzzly.models.tag.TagGroups`
```python
class TagGroups(Dict[TagGroupPortable, List[str]]) :
	pass
```

#### subtypes
- [`TagGroupPortable`](#fuzzlymodelstagtaggroupportable)


## Set Models

### `fuzzly.models.set.Set`
###### added in [`0.0.5`](../pull/7)
```python
class Set(BaseModel) :
	set_id: SetId
	owner: UserPortable
	count: int
	title: Optional[str]
	description: Optional[str]
	privacy: UserPrivacy
	created: datetime
	updated: datetime
```

#### subtypes
- [`SetId`](#fuzzlymodelssetsetid)
- [`UserPortable`](#fuzzlymodelsuseruserportable)
- [`UserPrivacy`](#fuzzlymodelsuseruserprivacy)


### `fuzzly.models.set.SetId`
###### added in [`0.0.5`](../pull/7)
```python
SetId: ConstrainedStr = constr(regex=r'^[a-zA-Z0-9_-]{7}$')
```


### `fuzzly.models.set.PostSet`
###### added in [`0.0.5`](../pull/7)
```python
class PostSet(BaseModel) :
	set_id: SetId
	owner: UserPortable
	count: int
	title: Optional[str]
	description: Optional[str]
	privacy: UserPrivacy
	created: datetime
	updated: datetime
	post_id: PostId
	neighbors: SetNeighbors
```

#### subtypes
- [`SetId`](#fuzzlymodelssetsetid)
- [`UserPortable`](#fuzzlymodelsuseruserportable)
- [`UserPrivacy`](#fuzzlymodelsuseruserprivacy)
- [`SetNeighbors`](#fuzzlymodelssetsetneighbors)


### `fuzzly.models.set.SetNeighbors`
###### added in [`0.0.5`](../pull/7)
Notice all posts are optional in neighbors. this is in case the user does not have access to certain posts.

- `first`: the first post in the set
- `last`: the last post in the set
- `index`: the central index post around which the neighbors exist in the set
- `before`: neighbors before the index are arranged in descending order such that the first item in the list is always `index - 1` where `index` is `SetNeighbors.index`
  - EX: `before = [index - 1, index - 2, index - 3, ...]`
- `after`: neighbors after the index are arranged in ascending order such that the first item in the list is always `index + 1` where `index` is `SetNeighbors.index`
  - EX: `after = [index + 1, index + 2, index + 3, ...]`
```python
class SetNeighbors(BaseModel) :
	first: Optional[Post]
	last: Optional[Post]
	index: int
	before: List[Optional[Post]]
	after: List[Optional[Post]]
```

#### subtypes
- [`Post`](#fuzzlymodelspostpost)
