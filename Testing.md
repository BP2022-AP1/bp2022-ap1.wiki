## Decorators for Database recreation

The decorators `recreate_db` and `recreate_db_setup` are defined in `tests/decorators.py`.

Put `recreate_db` in front of a test function to recreate the db before its execution like this:
```python
from tests.decorators import recreate_db

@recreate_db
def test_function():
    # db will be recreated here
    assert True
```

Put `recreate_db_setup` in front of test setup functions like that:
```python
from tests.decorators import recreate_db_setup

class TestClass:

    @recreate_db_setup
    def setup_method(self):
        pass

    def test_method(self):
        # db will be recreated here
        assert True

    def test_method2(self):
        # db will be recreated here
        assert True
```

## test_tables_basic.py

You can reuse the classes `TestCorrectFilledDict` and `TestFailingDict` in `test_tables_basic.py` to test simple object creation, serialization and deserialization of you tables. 

Just your class and invalid dicts to the TestFailingDict class and your class and valid dicts to TestCorrectFilledDict class 😇 We recommend using dict with all fields filled and a dict with only required fields filled in the last class 😄