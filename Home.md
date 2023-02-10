# Basic Usage
Initialize your client locally
```python
# this code should run as-is
import asyncio
from fuzzly import FuzzlyClient

client: FuzzlyClient = FuzzlyClient()
print(asyncio.run(client.post('Lw_KpQM6')))
```

If you have gone through the process to obtain a bot token, initialize your client with your bot token
```python
token: str = 'aGV5IG1hbi4gaXQncyB3ZWlyZCB0aGF0IHlvdSBsb29rZWQgYXQgdGhpcywgYnV0IHRoaXMgaXNuJ3QgYSByZWFsIHRva2Vu'
client: FuzzlyClient = FuzzlyClient(token)
print(asyncio.run(client.post('Lw_KpQM6')))
```


# Client Methods
Notice that all client functions are `async`. This is because http requests are made under the hood and they are done in parallel with other requests.

### `fuzzly.FuzzlyClient.post(post_id: PostId) -> Post`
Retrieves the post indicated by the provided `PostId`
```python
client: FuzzlyClient
client.post('Lw_KpQM6')
```

#### params
- [`PostId`](#fuzzlymodelspostpostid)

#### returns
- [`Post`](#fuzzlymodelspostpost)


### `fuzzly.FuzzlyClient.my_posts(sort: PostSort = PostSort.new, count: int = 64, page: int = 1) -> List[Post]`
Retrieve's the user's own posts. Requires a bot token to be provided to the fuzzly client.
```python
client: FuzzlyClient
client.my_posts()
```

#### params
- [`sort`](#fuzzlymodelspostpostsort) (optional, default: `PostSort.new`) (type: [PostSort](#fuzzlymodelspostpostsort))
- `count` (optional, default: `64`)
- `page` (optional, default: `1`)

#### returns
- [`Post`](#fuzzlymodelspostpost)


# Models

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