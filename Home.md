<p align="center">
	<img src="https://github.com/kheina-com/fuzzly/raw/main/logo.png" alt="fuzzly Logo">
</p>

# Client Setup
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

- [Client Methods](./Client)
- [Models](./Models)
