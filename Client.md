[See the home page for client setup](.)

# Client Methods
Notice that all client functions are `async`. This is because http requests are made under the hood and they are done in parallel with other requests.

### `fuzzly.FuzzlyClient.post(post_id: PostId) -> Post`
Retrieves the post indicated by the provided `PostId`
```python
client: FuzzlyClient
client.post('Lw_KpQM6')
```

#### params
- [`post_id`](./Models#fuzzlymodelspostpostid)

#### returns
- [`Post`](./Models#fuzzlymodelspostpost)


### `fuzzly.FuzzlyClient.my_posts(sort: PostSort = PostSort.new, count: int = 64, page: int = 1) -> List[Post]`
Retrieve's the user's own posts. Requires a bot token to be provided to the fuzzly client.
```python
client: FuzzlyClient
client.my_posts()
```

#### params
- [`sort`](./Models#fuzzlymodelspostpostsort) (optional, default: `PostSort.new`)
- `count` (optional, default: `64`)
- `page` (optional, default: `1`)

#### returns
- <code>List[<a href="./Models#fuzzlymodelspostpost">Post</a>]</code>
