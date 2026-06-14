This guide collects practical patterns for the most common validation tasks in Pydantic v2.
Each section provides ready-to-use code examples covering built-in constraints, custom validators,
nested model validation, and friendly error formatting.

!!! tip
    All examples use the Pydantic v2 API. If you are migrating from v1, see the
    [migration guide](../migration.md).

## String validation

Pydantic supports string constraints via [`Field()`][pydantic.Field] or the
[`Annotated`][typing.Annotated] pattern. The most commonly used constraints are
`min_length`, `max_length`, and `pattern`.

```python
from typing import Annotated

from pydantic import BaseModel, Field, ValidationError


class UserProfile(BaseModel):
    # Basic length constraints
    username: str = Field(min_length=3, max_length=20)

    # The annotated pattern: attach constraints via Annotated metadata
    email: Annotated[str, Field(pattern=r'^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$')]

    # Pattern for hex color code
    theme_color: Annotated[str, Field(pattern=r'^#[0-9a-fA-F]{6}$')] = '#ffffff'


user = UserProfile(username='alice', email='alice@example.com')
print(user)
#> username='alice' email='alice@example.com' theme_color='#ffffff'

try:
    UserProfile(username='ab', email='not-an-email')
except ValidationError as e:
    print(e)
    """
    2 validation errors for UserProfile
    username
      String should have at least 3 characters [type=string_too_short, input_value='ab', input_type=str]
    email
      String should match pattern '^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$' [type=string_pattern_mismatch, input_value='not-an-email', input_type=str]
    """
```

!!! tip "Reusable constrained types"
    Define reusable [`Annotated`][typing.Annotated] aliases to keep your models DRY:

    ```python
    from typing import Annotated

    from pydantic import BaseModel, Field

    EmailStr = Annotated[str, Field(pattern=r'^[\w.+-]+@[\w-]+\.[\w.-]+$')]
    Username = Annotated[str, Field(min_length=3, max_length=20)]


    class User(BaseModel):
        username: Username
        email: EmailStr
    ```

## Numeric validation

For integers and floats, Pydantic provides `gt`, `ge`, `lt`, `le`, and `multiple_of` constraints.
For [`Decimal`][decimal.Decimal], `max_digits` and `decimal_places` are also available.

```python
from decimal import Decimal
from typing import Annotated

from pydantic import BaseModel, Field, ValidationError


class Product(BaseModel):
    name: str

    # Integer with range
    quantity: Annotated[int, Field(ge=0, le=10000)]

    # Float with lower bound
    weight_kg: Annotated[float, Field(gt=0)]

    # Decimal with precision control
    price: Annotated[Decimal, Field(gt=0, max_digits=10, decimal_places=2)]

    # Multiple-of constraint
    pack_size: Annotated[int, Field(multiple_of=6)] = 6


product = Product(name='Widget', quantity=100, weight_kg=0.5, price=Decimal('19.99'))
print(product)
#> name='Widget' quantity=100 weight_kg=0.5 price=Decimal('19.99') pack_size=6

try:
    Product(name='Bad', quantity=-1, weight_kg=0, price=Decimal('9.999'), pack_size=7)
except ValidationError as e:
    print(e)
    """
    3 validation errors for Product
    quantity
      Input should be greater than or equal to 0 [type=greater_than_equal, input_value=-1, input_type=int]
    weight_kg
      Input should be greater than 0 [type=greater_than, input_value=0, input_type=int]
    pack_size
      Input should be a multiple of 6 [type=multiple_of, input_value=7, input_type=int]
    """
```

## Date and datetime validation

Pydantic validates [`date`][datetime.date], [`datetime`][datetime.datetime], and [`time`][datetime.time]
from both native Python objects and ISO 8601 strings. For custom date constraints, use a
[`field_validator`][pydantic.field_validator] or an [*after* validator](../concepts/validators.md#field-after-validator).

```python
import datetime as dt
from typing import Annotated

from pydantic import AfterValidator, BaseModel, Field, ValidationError


def must_be_future(value: dt.date) -> dt.date:
    if value <= dt.date.today():
        raise ValueError(f'Date must be in the future, got {value}')
    return value


FutureDate = Annotated[dt.date, AfterValidator(must_be_future)]


class Event(BaseModel):
    title: str

    # Pydantic parses ISO 8601 strings automatically
    created_at: dt.datetime = Field(default_factory=dt.datetime.now)

    # Custom constraint: date must be in the future
    event_date: FutureDate


event = Event(title='Conference', event_date='2099-12-25')
print(event.title, event.event_date)
#> Conference 2099-12-25

try:
    Event(title='Past Event', event_date='2000-01-01')
except ValidationError as e:
    print(e)
    """
    1 validation error for Event
    event_date
      Value error, Date must be in the future, got 2000-01-01 [type=value_error, input_value='2000-01-01', input_type=str]
    """
```

!!! note
    Pydantic accepts ISO 8601 strings (e.g. `'2025-06-15'`, `'2025-06-15T10:30:00Z'`)
    for date/datetime fields in **lax** mode. Use `Field(strict=True)` to reject strings
    and accept only native Python date/datetime objects. See [strict mode](../concepts/strict_mode.md).

## Custom validators

When built-in constraints are not enough, Pydantic provides two main tools:
[`@field_validator`][pydantic.field_validator] for single-field logic and
[`@model_validator`][pydantic.model_validator] for cross-field logic.

### `field_validator`: single-field validation

Use a [`field_validator`][pydantic.field_validator] when the constraint depends only on the value of one field.

```python
from pydantic import BaseModel, ValidationError, field_validator


class Password(BaseModel):
    value: str

    @field_validator('value', mode='after')
    @classmethod
    def check_password_strength(cls, v: str) -> str:
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters long')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain at least one uppercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain at least one digit')
        return v


pw = Password(value='Str0ngPass')
print(pw)
#> value='Str0ngPass'

try:
    Password(value='weak')
except ValidationError as e:
    print(e)
    """
    1 validation error for Password
    value
      Value error, Password must be at least 8 characters long [type=value_error, input_value='weak', input_type=str]
    """
```

### `model_validator`: cross-field validation

Use a [`model_validator`][pydantic.model_validator] when the constraint depends on
multiple fields. The `mode='after'` validator receives the fully-constructed model instance.

```python
from datetime import date

from typing_extensions import Self

from pydantic import BaseModel, ValidationError, model_validator


class DateRange(BaseModel):
    start: date
    end: date

    @model_validator(mode='after')
    def check_date_order(self) -> Self:
        if self.end <= self.start:
            raise ValueError(
                f'end date ({self.end}) must be after start date ({self.start})'
            )
        return self


range_ok = DateRange(start='2025-01-01', end='2025-12-31')
print(range_ok)
#> start=datetime.date(2025, 1, 1) end=datetime.date(2025, 12, 31)

try:
    DateRange(start='2025-12-31', end='2025-01-01')
except ValidationError as e:
    print(e)
    """
    1 validation error for DateRange
      Value error, end date (2025-01-01) must be after start date (2025-12-31) [type=value_error, input_value={'start': '2025-12-31', 'end': '2025-01-01'}, input_type=dict]
    """
```

!!! note
    Raise a [`ValueError`][] (not [`ValidationError`][pydantic_core.ValidationError]) inside validators.
    Pydantic catches it and wraps it into a [`ValidationError`][pydantic_core.ValidationError] with proper
    location and error type information. See [raising validation errors](../concepts/validators.md#raising-validation-errors).

## Nested model validation

Pydantic automatically validates nested models. You can combine this with custom validators
to enforce cross-model constraints.

```python
from pydantic import BaseModel, Field, ValidationError, model_validator

from typing_extensions import Self


class Address(BaseModel):
    street: str = Field(min_length=1)
    city: str = Field(min_length=1)
    country: str = Field(min_length=2, max_length=2, description='ISO 3166-1 alpha-2')


class Company(BaseModel):
    name: str = Field(min_length=1)
    headquarters: Address
    branches: list[Address] = Field(default_factory=list)

    @model_validator(mode='after')
    def branches_differ_from_hq(self) -> Self:
        for i, branch in enumerate(self.branches):
            if branch == self.headquarters:
                raise ValueError(
                    f'Branch at index {i} must not be identical to headquarters'
                )
        return self


data = {
    'name': 'Acme Corp',
    'headquarters': {'street': '1 Market St', 'city': 'San Francisco', 'country': 'US'},
    'branches': [
        {'street': '10 Downing St', 'city': 'London', 'country': 'GB'},
    ],
}
company = Company(**data)
print(company.name, company.headquarters.city)
#> Acme Corp San Francisco
```

When a nested field fails validation, the error path uses dot notation to indicate the nesting level:

```python
try:
    Company(
        name='Bad Corp',
        headquarters={'street': '', 'city': '', 'country': 'TOOLONG'},
        branches=[],
    )
except ValidationError as e:
    print(e)
    """
    3 validation errors for Company
    headquarters.street
      String should have at least 1 character [type=string_too_short, input_value='', input_type=str]
    headquarters.city
      String should have at least 1 character [type=string_too_short, input_value='', input_type=str]
    headquarters.country
      String should have at most 2 characters [type=string_too_long, input_value='TOOLONG', input_type=str]
    """
```

!!! tip "Accessing nested errors programmatically"
    Use [`e.errors()`][pydantic_core.ValidationError.errors] to get a list of
    [`ErrorDetails`][pydantic_core.ErrorDetails] dicts. The `loc` tuple gives the full path:

    ```python
    try:
        Company(name='', headquarters={'street': '', 'city': '', 'country': 'X'}, branches=[])
    except ValidationError as e:
        for err in e.errors():
            print(' -> '.join(str(p) for p in err['loc']), '|', err['msg'])
            """
            name | String should have at least 1 character
            headquarters -> street | String should have at least 1 character
            headquarters -> city | String should have at least 1 character
            """
    ```

## Friendly error output

By default, [`ValidationError`][pydantic_core.ValidationError] produces a technical string.
For user-facing applications (APIs, CLI tools), you often want friendlier messages.

### Custom error formatting utility

```python
from pydantic import BaseModel, Field, ValidationError


def format_validation_errors(e: ValidationError) -> str:
    """Format validation errors into a user-friendly string."""
    lines: list[str] = []
    for err in e.errors():
        loc = '.'.join(str(p) for p in err['loc'])
        msg = err['msg']
        if loc:
            lines.append(f'  - **{loc}**: {msg}')
        else:
            lines.append(f'  - {msg}')
    return '\n'.join(lines)


class Registration(BaseModel):
    username: str = Field(min_length=3, max_length=20)
    email: str = Field(pattern=r'^[\w.+-]+@[\w-]+\.[\w.-]+$')
    age: int = Field(ge=18, le=120)


try:
    Registration(username='ab', email='bad', age=15)
except ValidationError as e:
    print(format_validation_errors(e))
    """
      - **username**: String should have at least 3 characters
      - **email**: String should match pattern '^[\w.+-]+@[\w-]+\.[\w.-]+$'
      - **age**: Input should be greater than or equal to 18
    """
```

### Custom error messages via validator

For full control over error messages, raise a [`ValueError`][] with a custom string inside
a [`field_validator`][pydantic.field_validator]:

```python
from pydantic import BaseModel, ValidationError, field_validator


class UserRegistration(BaseModel):
    username: str
    age: int

    @field_validator('username', mode='after')
    @classmethod
    def validate_username(cls, v: str) -> str:
        if len(v) < 3:
            raise ValueError('Username must be at least 3 characters. Please choose a longer name.')
        if not v.isalnum():
            raise ValueError('Username can only contain letters and numbers.')
        return v

    @field_validator('age', mode='after')
    @classmethod
    def validate_age(cls, v: int) -> int:
        if v < 18:
            raise ValueError(f'You must be at least 18 years old to register (got {v}).')
        return v


try:
    UserRegistration(username='ab', age=15)
except ValidationError as e:
    print(e)
    """
    2 validation errors for UserRegistration
    username
      Value error, Username must be at least 3 characters. Please choose a longer name. [type=value_error, input_value='ab', input_type=str]
    age
      Value error, You must be at least 18 years old to register (got 15). [type=value_error, input_value=15, input_type=int]
    """
```

### JSON API error response

For web APIs, return validation errors as structured JSON. Here is a pattern compatible with
popular frameworks like FastAPI:

```python
from pydantic import BaseModel, Field, ValidationError


def validation_error_to_dict(e: ValidationError) -> dict:
    """Convert a ValidationError to a JSON-serializable dict for API responses."""
    return {
        'detail': [
            {
                'loc': list(err['loc']),
                'message': err['msg'],
                'type': err['type'],
            }
            for err in e.errors()
        ]
    }


class Order(BaseModel):
    product_id: int = Field(gt=0)
    quantity: int = Field(gt=0, le=999)


try:
    Order(product_id=-1, quantity=0)
except ValidationError as e:
    response = validation_error_to_dict(e)
    print(response)
    """
    {'detail': [{'loc': ['product_id'], 'message': 'Input should be greater than 0', 'type': 'greater_than'}, {'loc': ['quantity'], 'message': 'Input should be greater than 0', 'type': 'greater_than'}]}
    """
```

!!! note
    If you are using [FastAPI](https://fastapi.tiangolo.com/), this conversion is done
    automatically by the framework's built-in exception handler for
    [`ValidationError`][pydantic_core.ValidationError].

## Quick reference

| Validation need | Recommended approach |
|---|---|
| String length / pattern | [`Field(min_length=..., max_length=..., pattern=...)`][pydantic.Field] |
| Numeric range / multiple-of | [`Field(gt=..., ge=..., lt=..., le=..., multiple_of=...)`][pydantic.Field] |
| Decimal precision | [`Field(max_digits=..., decimal_places=...)`][pydantic.Field] |
| Date / datetime parsing | Built-in ISO 8601 parsing + [`AfterValidator`][pydantic.AfterValidator] for custom rules |
| Reusable constrained type | [`Annotated[type, Field(...)]`][typing.Annotated] type alias |
| Single-field custom logic | [`@field_validator('field', mode='after')`][pydantic.field_validator] |
| Cross-field logic | [`@model_validator(mode='after')`][pydantic.model_validator] returning [`Self`][typing_extensions.Self] |
| Nested model validation | Automatic — errors include dotted path in `loc` |
| Friendly error messages | Custom formatting utility + [`ValueError`][] in validators |
