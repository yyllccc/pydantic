Pydantic's type system already expresses most validation rules declaratively. This page is a
practical, opinionated guide to validating the most common types (strings, numbers, dates) and to
writing your own validators when the built-in constraints aren't enough.

!!! tip "Where to look for the full reference"
    This page focuses on *recommendations*. For exhaustive details, see:

    * [Field constraints](./fields.md#field-constraints) and the [annotated pattern](./fields.md#the-annotated-pattern)
    * [Standard library types](../api/standard_library_types.md) (per-type constraints and strict behavior)
    * [Validators](./validators.md) (field and model validators, all modes)
    * [Validation errors](../errors/validation_errors.md) (every built-in error `type`)

## Prefer built-in constraints over custom validators

Reach for declarative constraints first. They are faster, generate accurate JSON Schema, and are
easier to read than a hand-written validator. Use the [annotated pattern](./fields.md#the-annotated-pattern)
to define reusable constrained types, and only drop down to a [custom validator](#custom-field-validators)
for rules that constraints can't express (cross-field checks, normalization, conditional logic).

```python
from typing import Annotated

from pydantic import Field

# A reusable, self-documenting type (clearer than a hand-written 0..100 check):
Percentage = Annotated[int, Field(ge=0, le=100)]
```

## String validation

Use [`StringConstraints`][pydantic.types.StringConstraints] in an `Annotated` type to combine length,
pattern, and normalization (e.g. [`strip_whitespace`][pydantic.types.StringConstraints.strip_whitespace])
in one reusable definition:

```python
from typing import Annotated

from pydantic import BaseModel, StringConstraints, ValidationError

Username = Annotated[
    str,
    StringConstraints(
        min_length=3,
        max_length=20,
        pattern=r'^[a-z][a-z0-9_]*$',
        strip_whitespace=True,  # (1)!
    ),
]


class Account(BaseModel):
    username: Username


print(Account(username='  alice42  '))  # (2)!
#> username='alice42'
try:
    Account(username='Alice')  # (3)!
except ValidationError as e:
    print(e)
    """
    1 validation error for Account
    username
      String should match pattern '^[a-z][a-z0-9_]*$' [type=string_pattern_mismatch, input_value='Alice', input_type=str]
    """
```

1. Normalization runs *before* the length and pattern checks, so surrounding whitespace is removed first.
2. The value is stripped before being stored.
3. The leading uppercase letter fails the `pattern` constraint.

!!! note
    A single `pattern` constraint can also be applied directly with
    [`Field(pattern=...)`][pydantic.fields.Field]. Use `StringConstraints` when you want to bundle
    several string rules into one reusable type.

## Numeric validation

Numeric constraints (`gt`, `ge`, `lt`, `le`, `multiple_of`) and, for [`Decimal`][decimal.Decimal],
`max_digits` / `decimal_places` are all available through [`Field()`][pydantic.fields.Field]:

```python
from decimal import Decimal
from typing import Annotated

from pydantic import BaseModel, Field, ValidationError


class Order(BaseModel):
    quantity: Annotated[int, Field(gt=0, multiple_of=5)]
    price: Annotated[Decimal, Field(max_digits=6, decimal_places=2)]


print(Order(quantity=10, price='19.99'))  # (1)!
#> quantity=10 price=Decimal('19.99')
try:
    Order(quantity=7, price='12.345')
except ValidationError as e:
    print(e)
    """
    2 validation errors for Order
    quantity
      Input should be a multiple of 5 [type=multiple_of, input_value=7, input_type=int]
    price
      Decimal input should have no more than 2 decimal places [type=decimal_max_places, input_value='12.345', input_type=str]
    """
```

1. Strings are coerced to `int` / `Decimal` in the default (lax) mode before the constraints apply.

!!! tip
    The constraints above are equivalent to the [`annotated-types`](https://github.com/annotated-types/annotated-types)
    primitives, so `Annotated[int, Gt(0)]` and `Annotated[int, Field(gt=0)]` behave the same. Prefer
    whichever reads better in your codebase.

## Date and datetime validation

Pydantic ships dedicated [date and datetime types](../api/standard_library_types.md#datetime-types)
that encode common rules directly in the annotation:

```python
from datetime import date

from pydantic import BaseModel, FutureDate, PastDate, ValidationError


class Booking(BaseModel):
    birth_date: PastDate
    checkin: FutureDate


try:
    Booking(birth_date=date(2999, 1, 1), checkin=date(1990, 1, 1))
except ValidationError as e:
    print(e)
    """
    2 validation errors for Booking
    birth_date
      Date should be in the past [type=date_past, input_value=datetime.date(2999, 1, 1), input_type=date]
    checkin
      Date should be in the future [type=date_future, input_value=datetime.date(1990, 1, 1), input_type=date]
    """
```

[`AwareDatetime`][pydantic.types.AwareDatetime] requires timezone-aware input, while
[`NaiveDatetime`][pydantic.types.NaiveDatetime] requires the opposite:

```python
from datetime import datetime

from pydantic import AwareDatetime, BaseModel, ValidationError


class Log(BaseModel):
    created_at: AwareDatetime


try:
    Log(created_at=datetime(2024, 1, 1))  # naive datetime, no tzinfo
except ValidationError as e:
    print(e.errors(include_url=False)[0]['type'])
    #> timezone_aware
```

You can still combine these with ordinary constraints, e.g.
`Annotated[AwareDatetime, Field(gt=datetime(2000, 1, 1, tzinfo=timezone.utc))]`.

## Custom field validators

When a rule can't be expressed with constraints, use a [`field_validator`][pydantic.field_validator].
An *after* validator runs on the already-parsed value and **must return the value**:

```python
from pydantic import BaseModel, ValidationError, field_validator


class User(BaseModel):
    name: str

    @field_validator('name', mode='after')  # (1)!
    @classmethod
    def must_be_title_cased(cls, value: str) -> str:
        if not value.istitle():
            raise ValueError('must be title-cased')
        return value  # (2)!


print(User(name='John Smith'))
#> name='John Smith'
try:
    User(name='john smith')
except ValidationError as e:
    print(e)
    """
    1 validation error for User
    name
      Value error, must be title-cased [type=value_error, input_value='john smith', input_type=str]
    """
```

1. `'after'` is the default mode and can be omitted.
2. Returning the validated value is required.

See [validators](./validators.md#field-validators) for *before*, *plain*, and *wrap* modes.

## Custom model validators

For rules that span multiple fields, use a [`model_validator`][pydantic.model_validator]. An *after*
validator is an instance method that runs once the whole model is built and **must return `self`**:

```python
from datetime import date

from typing_extensions import Self

from pydantic import BaseModel, ValidationError, model_validator


class Event(BaseModel):
    start: date
    end: date

    @model_validator(mode='after')
    def check_dates(self) -> Self:
        if self.start >= self.end:
            raise ValueError('start must be before end')
        return self


print(Event(start=date(2024, 1, 1), end=date(2024, 1, 2)))
#> start=datetime.date(2024, 1, 1) end=datetime.date(2024, 1, 2)
try:
    Event(start=date(2024, 1, 2), end=date(2024, 1, 1))
except ValidationError as e:
    print(e)
    """
    1 validation error for Event
      Value error, start must be before end [type=value_error, input_value={'start': datetime.date(2024, 1, 2), 'end': datetime.date(2024, 1, 1)}, input_type=dict]
    """
```

## Validating nested models

Nested models validate recursively, and the error `loc` reflects the full path to the offending
value — including list indices — which makes failures easy to locate:

```python
from pydantic import BaseModel, Field, ValidationError


class Address(BaseModel):
    city: str
    postal_code: str = Field(pattern=r'^\d{5}$')


class Customer(BaseModel):
    name: str
    address: Address
    orders: list[int] = []


print(Customer(name='Alice', address={'city': 'Paris', 'postal_code': '75001'}))
#> name='Alice' address=Address(city='Paris', postal_code='75001') orders=[]
try:
    Customer(
        name='Alice',
        address={'city': 'Paris', 'postal_code': 'ABC'},
        orders=[1, 'two', 3],
    )
except ValidationError as e:
    print(e)
    """
    2 validation errors for Customer
    address.postal_code
      String should match pattern '^\d{5}$' [type=string_pattern_mismatch, input_value='ABC', input_type=str]
    orders.1
      Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='two', input_type=str]
    """
```

A plain `dict` is validated against the nested `Address` model, and the error `loc`
(`address.postal_code`, `orders.1`) points straight at the offending value.

## Friendly error messages

[`ValidationError`][pydantic_core.ValidationError] collects *all* failures in one exception. Use
[`errors(include_url=False)`][pydantic_core.ValidationError.errors] to get structured records you can
reshape into whatever your API or UI needs:

```python
from pydantic import BaseModel, Field, ValidationError


class SignupForm(BaseModel):
    email: str = Field(pattern=r'^[^@]+@[^@]+$')
    age: int = Field(ge=18)


def format_errors(exc: ValidationError) -> dict[str, str]:
    """Turn a ValidationError into a ``{'field.path': message}`` mapping."""
    return {
        '.'.join(str(loc) for loc in err['loc']): err['msg']
        for err in exc.errors(include_url=False)  # (1)!
    }


try:
    SignupForm(email='not-an-email', age=15)
except ValidationError as e:
    print(format_errors(e))
    #> {'email': "String should match pattern '^[^@]+@[^@]+$'", 'age': 'Input should be greater than or equal to 18'}
```

1. `include_url=False` drops the `https://errors.pydantic.dev/...` help link from each record. You can
   also pass `include_input=False` / `include_context=False` to further trim the output.

For a ready-made machine-readable payload, [`ValidationError.json()`][pydantic_core.ValidationError.json]
serializes the same records directly:

```python {test="skip" lint="skip"}
print(e.json(indent=2, include_url=False))
"""
[
  {
    "type": "string_pattern_mismatch",
    "loc": ["email"],
    "msg": "String should match pattern '^[^@]+@[^@]+$'",
    "input": "not-an-email",
    "ctx": {"pattern": "^[^@]+@[^@]+$"}
  },
  ...
]
"""
```

To control the message *and* the error `type` yourself, raise
[`PydanticCustomError`][pydantic_core.PydanticCustomError] from a validator. Its template is
interpolated with the context dictionary:

```python
from pydantic_core import PydanticCustomError

from pydantic import BaseModel, ValidationError, field_validator


class Product(BaseModel):
    sku: str

    @field_validator('sku', mode='after')
    @classmethod
    def check_sku(cls, value: str) -> str:
        if not value.startswith('SKU-'):
            raise PydanticCustomError(
                'sku_format',  # (1)!
                'value {value} is not a valid SKU',
                {'value': value},  # (2)!
            )
        return value


try:
    Product(sku='ABC123')
except ValidationError as e:
    print(e)
    """
    1 validation error for Product
    sku
      value ABC123 is not a valid SKU [type=sku_format, input_value='ABC123', input_type=str]
    """
```

1. A custom, stable error `type` you can branch on programmatically.
2. The context is substituted into the message template and is available under `err['ctx']`.

!!! tip "See also"
    * [Validators](./validators.md) — full reference for field and model validators, including
      *before*, *plain*, and *wrap* modes, and [raising validation errors](./validators.md#raising-validation-errors).
    * [Fields](./fields.md#field-constraints) — every available constraint.
    * [Validation errors](../errors/validation_errors.md) — the meaning of each built-in error `type`.
