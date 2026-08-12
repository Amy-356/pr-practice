# pr-practice

A tiny sandbox project for practicing your first GitHub pull request.

## What's here

`mathutils.py` contains a couple of small helper functions used to
demonstrate a simple, safe first contribution: fixing a typo and adding
a missing test.

## Usage

```python
from mathutils import add, multiply

add(2, 3)       # 5
multiply(2, 3)  # 6
```

## Running tests

```bash
python -m unittest discover -s tests
```
