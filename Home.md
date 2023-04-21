<p align="center">
	<img src="https://github.com/kheina-com/fuzzly/raw/main/logo.png" alt="fuzzly Logo">
	<br>
	Current Version: <a href="../pull/3"><code>0.0.3</code></a>
</p>

# Installation
You can install the fuzzly client library directly from pip

<table width="100%">
<thead>
<tr>
<td>
pip
</td>
<td>
python
</td>
</tr>
</thead>
<tbody>
<tr>
<td>

Default's to `pip`'s python version
```bash
$ pip install fuzzly
```

</td>
<td>

Ensures package is installed to the `python3` command's py version
```bash
$ python3 -m pip install fuzzly
```

</td>
</tr>
</tbody>
</table>

Or, you can clone and install the package manually
```bash
[home]$ git clone git@github.com:kheina-com/fuzzly.git
Cloning into 'fuzzly'...
remote: Enumerating objects: 89, done.
remote: Counting objects: 100% (89/89), done.
remote: Compressing objects: 100% (63/63), done.
remote: Total 89 (delta 35), reused 76 (delta 22), pack-reused 0
Receiving objects: 100% (89/89), 35.66 KiB | 0 bytes/s, done.
Resolving deltas: 100% (35/35), done.
[home]$ cd fuzzly/
[fuzzly]$ python3 -m pip install .
Defaulting to user installation because normal site-packages is not writeable
Processing /home/fuzzly
  ...
```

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
