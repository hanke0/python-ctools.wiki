* A consistent hash implement. See paper at [jump_consistent_hash](https://arxiv.org/abs/1406.2294).
```python
def jump_consistent_hash(key: int, num_bucket: int) -> int: pass
```


* A normal hash function for str with consistent value.
```python
def strhash(s: str, method: str = 'fnv1a') -> int: ...
```


* Transfer integer like 20170101 (Java style) to python datetime object.
```python
def int8_to_datetime(date_integer: int) -> datetime: ...
```


