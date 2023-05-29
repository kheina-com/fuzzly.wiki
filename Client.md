[See the home page for client setup](.)

# Client Methods
Notice that all client functions are `async`. This is because http requests are made under the hood and they are done in parallel with other requests.

## `fuzzly.FuzzlyClient.post(post_id: PostId) -> Post`
Retrieves the post indicated by the provided `PostId`.
```python
client: FuzzlyClient
await client.post('Lw_KpQM6')
```

#### params
- [`post_id`](./Models#fuzzlymodelspostpostid)

#### returns
- [`Post`](./Models#fuzzlymodelspostpost)


## `fuzzly.FuzzlyClient.my_posts(sort: PostSort = PostSort.new, count: int = 64, page: int = 1) -> List[Post]`
Retrieves the user's own posts. Requires a bot token to be provided to the fuzzly client.
```python
client: FuzzlyClient
await client.my_posts()
```

#### params
- [`sort`](./Models#fuzzlymodelspostpostsort) (optional, default: `PostSort.new`)
- `count` (optional, default: `64`)
- `page` (optional, default: `1`)

#### returns
- <code>List[<a href="./Models#fuzzlymodelspostpost">Post</a>]</code>


## `fuzzly.FuzzlyClient.tag(tag: str) -> Tag`
Retrieves the tag specified by the provided `tag`.
```python
client: FuzzlyClient
await client.tag('female')
```

#### params
- `tag`

#### returns
- [`Tag`](./Models#fuzzlymodelstagtag)


## `fuzzly.FuzzlyClient.post_tags(post_id: PostId) -> TagGroups`
Retrieves the tags belonging to a post, specified by the provided `post_id`.
```python
client: FuzzlyClient
await client.post_tags('Lw_KpQM6')
```

#### params
- [`post_id`](./Models#fuzzlymodelspostpostid)

#### returns
- [`TagGroups`](./Models#fuzzlymodelstagtaggroups)


## `fuzzly.FuzzlyClient.set(set_id: SetId) -> Set`
###### added in [`0.0.5`](../pull/7)
Retrieves the set indicated by the provided `SetId`.
```python
client: FuzzlyClient
await client.set('abc-123')
```

#### params
- [`set_id`](./Models#fuzzlymodelssetsetid)

#### returns
- [`Set`](./Models#fuzzlymodelssetset)
