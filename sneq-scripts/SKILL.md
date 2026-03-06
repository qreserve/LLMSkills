# SNEQ SCRIPTING LANGUAGE SKILL

You are generating scripts in **sneq**, a domain-specific language for the QReserve resource management platform. sneq looks like Python but IS NOT Python. You MUST NOT assume any Python capability exists in sneq. Only use features explicitly documented below. Any feature not listed here DOES NOT EXIST in sneq.

## CRITICAL RULES - READ FIRST

1. sneq is NOT Python. Do not use Python features not listed here.
2. There are NO imports, NO classes, NO try/except, NO while loops, NO with statements, NO lambda, NO *args/**kwargs, NO decorators, NO generators, NO yield, NO global/nonlocal, NO walrus operator, NO f-strings, NO string multiplication, NO ternary expressions, NO `elif` (use `else:` then `if`), NO `break`, NO `continue`, NO `pass`, NO `del`, NO `assert`, NO tuple type, NO set type, NO bytes type, NO `print()`, NO `type()`, NO `range()` (use `util.lists.range()`), NO `map()` (use list comprehension), NO `abs()`, NO `min()`, NO `max()`, NO `sum()`, NO `any()`, NO `all()`, NO `zip()`, NO `enumerate()`, NO `dict()` constructor, NO `list()` constructor, NO `.append()`, NO `.extend()`, NO `.pop()`, NO `.keys()`, NO `.values()`, NO `.items()`, NO `.get()` on dicts (use `util.dicts.get()`), NO `.upper()`, NO `.lower()`, NO `.replace()`, NO `.split()`, NO `.join()`, NO `.strip()`, NO `.startswith()`, NO `.endswith()`, NO `.find()` on strings, NO `in` for substring matching (use `util.strings.match()`), NO string indexing/slicing, NO augmented assignment (`+=`, `-=`, `*=`, `/=`), NO multiple assignment (`a, b = 1, 2`), NO chained comparisons (`a < b < c`), boolean expressions DO short-circuit (`and` stops on first False, `or` stops on first True.
3. All data is immutable (lists, dicts). You cannot mutate in place.
4. All user-defined functions MUST use keyword arguments with defaults. Positional arguments are FORBIDDEN for user functions.
5. All user-defined functions MUST return a value. Functions without return crash.
6. All user-defined functions MUST be pure - they cannot access variables from outer scope, modify external state, or produce side effects. Pass everything as arguments.
7. Every statement must either be an assignment, a return, a control flow statement, or a function definition. Bare expressions like `2 + 2` are ILLEGAL.
8. All function calls MUST assign their result: `result = foo(x=1)`. Use `_ = foo(x=1)` to discard.
9. `in` and `has` only check list membership or dict key existence. They do NOT match substrings.
10. All boolean operations evaluate ALL operands before comparing. `True or crash_here()` WILL crash.
11. Numbers are `dec` (decimal) by default, NOT integers. `10` is `dec(10)`. Use `int(10)` for integers.
12. `dec` and `int` CANNOT be mixed in arithmetic. `int(2) + dec(2)` CRASHES. `int(2) + 2` CRASHES because `2` is dec.
13. Comparisons between different types (except with None) CRASH. `int(2) == dec(2)` CRASHES.
14. The top-level script MUST return a value. The final statement should be a `return`.
15. Comments use `#`. There are no docstrings.
16. Line continuation uses `\` at end of line.
17. There is no `elif`. Use nested `if` inside `else:`.
18. Reserved words that cannot be used as variable names: `Exception`, `False`, `None`, `True`, `bool`, `dec`, `def`, `dict`, `filter`, `find`, `for`, `in`, `int`, `list`, `reduce`, `reverse`, `sort`, `str`, `unique`, `api`, `datetime`.

---

## TYPES

### `bool`
Values: `True`, `False`. Required for all logical operators (`and`, `or`, `not`).

### `str`
Unicode string. Created with single or double quotes: `'hello'` or `"hello"`. Concatenate with `+`: `'a' + 'b'` gives `'ab'`. Cast from other types: `str(42)` gives `'42'`.

### `dec`
Decimal number. ALL untyped numeric literals are dec: `5`, `3.14`, `0.1`. Precision=28, Emin=-9999, Emax=9999, rounds down. Cast: `dec('3.14')`, `dec(int(5))`.

### `int`
Integer. Must be explicitly created: `int(5)`. Min=-9223372036854775807, Max=9223372036854775807. Cast: `int(5.9)` truncates to `int(5)`. `int('5')` works.

### `list`
Ordered, immutable collection. Created with `[]`: `[1, 2, 3]`. Access by index: `my_list[0]`. Max 99999 elements. Concatenate with `+`: `[1] + [2]` gives `[1, 2]`. Subtract with `-`: `[1, 2, None] - [None]` gives `[1, 2]`. You CANNOT assign to an index: `my_list[0] = 5` CRASHES.

### `dict`
Ordered key-value mapping. Immutable. Keys MUST be strings. Created with `{}`: `{'key': 'value'}`. Access with `[]`: `my_dict['key']`. Merge with `+`: `{'a': 1} + {'b': 2}` gives `{'a': 1, 'b': 2}`. Key collisions on merge replace old value: `{'a': 1} + {'a': 2}` gives `{'a': 2}`. You CANNOT assign to a key: `my_dict['key'] = 5` CRASHES. Max 99999 keys.

To simulate updating a dict key:
```
foo = {'bar': 5, 'val': 23}
foo = foo + {'bar': 10}
# foo is now {'bar': 10, 'val': 23}
```

### `function`
User-defined function. Passed by reference (but referenced data is immutable). Lists and dicts passed to functions are COPIED BY VALUE. Functions cannot access outer scope variables or context variables like `reservation`, `form`, `user_logged_in`.

### `none`
Nil value. Accessed as `None`. Any value `== None` is `False` (unless it is `None`). Any value `!= None` is `True` (unless it is `None`).

### `datetime`
Date/time object localized to site timezone. Can only be compared with other datetimes using `<`, `>`, `<=`, `>=`, `==`, `!=`. All other operations must use `datetime.*` library functions.

### Type Casting
Cast between types using type name as function: `bool(1)` is `True`, `str(42)` is `'42'`, `dec('3.14')` is `3.14`, `int(5.9)` is `int(5)`. Invalid casts raise DSLTypeError.

### Type Hints

sneq supports optional static type checking. Add type hints to variables and function definitions; the static analyzer verifies them before execution.

**Syntax:**
- Variables: `name: type = value`
- Functions: `def name(arg: type = default) -> return_type:`

**Supported types:**
- Primitives: `int`, `dec`, `str`, `bool`, `none`, `datetime`, `function`
- Generic list: `list[type]` (e.g., `list[int]`)
- Generic dict: `dict[value_type]` (e.g., `dict[int]`). Dict keys are always strings.
- Callable generic: `function[[param: type, ...], return_type]` (e.g., `function[[x: int, y: str], bool]`). Plain `function` is valid for opaque references.
- Union: `type1 | type2` (e.g., `int | none`)
- Any: `any` disables type checking for that variable.

**Example:**
```
count: int = int(5)
scores: list[dec] = [1.5, 2.5, 3.0]
inventory: dict[int] = {"apples": int(10), "oranges": int(5)}
result: int | none = None

def calculate_total(price: dec = 0.0, tax_rate: dec = 0.13) -> dec:
    return price + (price * tax_rate)

total: dec = calculate_total(price=10.0)

def is_positive(x: int = int(0)) -> bool:
    return x > int(0)

check: function[[x: int], bool] = is_positive
```

---

## OPERATORS

### Arithmetic (dec with dec, or int with int only - NO mixing)
- `+` : Add numbers, concatenate lists, merge dicts, concatenate strings
- `-` : Subtract numbers, or list filtering (`[1,2,None] - [None]` gives `[1,2]`)
- `*` : Multiply numbers
- `/` : Divide numbers (crashes on division by zero)
- `**` : Exponentiate (max base 9223372036854775807, max exponent 9999)
- `-` (unary): Negate a number

### Comparison (same-type only, except None comparisons)
- `==` : Equal. Cross-type comparison with non-None CRASHES.
- `!=` : Not equal. Cross-type comparison with non-None CRASHES.
- `<`, `>`, `<=`, `>=` : Order comparison. Works on dec, int, str (alphabetical), list (item-by-item), datetime. Does NOT work on dict or function.
- Comparisons CANNOT be chained: `a < b < c` is ILLEGAL.

### Membership
- `in` : Check if value is in list or if key is in dict. `'foo' in ['foo', 'bar']` is `True`. `'key' in {'key': 1}` is `True`. Does NOT check substrings.
- `has` : Same as `in`. Order does not matter: `['foo'] has 'foo'` works.

### Logical (bool operands ONLY)
- `and` : Logical AND. Can chain: `True and True and False`. ALL operands must be bool.
- `or` : Logical OR. Can chain: `True or False or True`. ALL operands must be bool.
- `not` : Logical NOT. Cannot chain. Operand must be bool.
- WARNING: ALL operands are evaluated. `True or some_crash()` WILL evaluate `some_crash()` and crash.

---

## CONTROL FLOW

### if/else
```
if condition:
  # statements
else:
  # statements
```
There is NO `elif`. Nest `if` inside `else`:
```
if condition1:
  a = 1
else:
  if condition2:
    a = 2
  else:
    a = 3
```

### for loops
Iterate over lists (single variable) or dicts (two variables for key, value):
```
# List iteration
total = 0
for item in [1, 2, 3]:
  total = total + item

# Dict iteration
result = ""
for key, value in {"a": 1, "b": 2}:
  result = result + key + str(value)
```
There is NO `break`, NO `continue`, NO `enumerate()`, NO `range()` in for loops. Use `util.lists.range()` to generate a list of numbers.

---

## FUNCTION DEFINITIONS

```
def function_name(param1=default1, param2=default2):
  # body
  return some_value
```

RULES:
- ALL parameters MUST have default values: `def foo(x):` is ILLEGAL. Use `def foo(x=None):`.
- ALL calls MUST use keyword arguments: `foo('hello')` is ILLEGAL. Use `foo(x='hello')`.
- Functions MUST return a value. A function without `return` will crash.
- Functions MUST be pure: they CANNOT access variables from outer scope, modify external state, or produce side effects. All inputs must come from parameters and all outputs must come from the return value. You must pass all needed values as parameters with defaults set to the outer variable.
- Context variables (`reservation`, `user_logged_in`, `script`, etc.) are NOT accessible inside functions. Pass them as parameters.

Pattern for accessing outer variables:
```
outer_var = "hello"
def my_func(val=outer_var):
  return val + " world"
result = my_func()
# result is "hello world"
```

---

## BUILT-IN FUNCTIONS

These are the ONLY functions that take positional (unnamed) arguments:

### `len(collection)` -> dec
Returns length of a list as dec: `len([1, 2, 3])` is `3` (dec, not int).

### `bool(value)` -> bool
Cast to boolean: `bool(1)` is `True`, `bool(0)` is `False`.

### `int(value)` -> int
Cast to integer: `int(5.9)` is `int(5)`, `int('5')` is `int(5)`.

### `dec(value)` -> dec
Cast to decimal: `dec('3.14')` is `3.14`, `dec(int(5))` is `5`.

### `str(value)` -> str
Cast to string: `str(42)` is `'42'`.

### `unique(list)` -> list
Remove duplicates. Only works with lists of `int`, `dec`, `str`, `bool`, `none`, `datetime`: `unique([1, 2, 2, 3])` is `[1, 2, 3]`.

### `isinstance(value, type_string)` -> bool
Check type. Second argument is a string: `isinstance('foo', 'str')` is `True`. Valid type strings: `'str'`, `'dec'`, `'int'`, `'bool'`, `'list'`, `'dict'`, `'none'`, `'datetime'`, `'function'`.

### `find(list, function)` -> value or None
Find first element where function returns True. Function must have keyword `key`:
```
def matcher(key=''):
  return key['name'] == 'Bob'
result = find([{'name': 'Alice'}, {'name': 'Bob'}], matcher)
# result is {'name': 'Bob'}
```

### `filter(list, function)` -> list
Keep elements where function returns True. Function must have keyword `key`:
```
def gt5(key=0):
  return key > 5
result = filter([1, 4, 7, 10], gt5)
# result is [7, 10]
```

### `reduce(list, function, default)` -> value
Reduce a list. Function must have keywords `acc` and `val`, optionally `idx` and `idx_to_end`:
```
def sum_fn(acc=0, val=0):
  return acc + val
result = reduce([1, 4, 7, 10], sum_fn, 0)
# result is 22
```

### `reverse(list)` -> list
Reverse a list: `reverse([1, 2, 3])` is `[3, 2, 1]`.

### `sort(list)` or `sort(list, function_or_none)` -> list
Sort a list. With no function or None, sorts by identity. Function must have keyword `key`:
```
result = sort([4, 1, 7])
# result is [1, 4, 7]

def by_name(key=''):
  return key['name']
result = sort([{'name': 'Zoe'}, {'name': 'Amy'}], by_name)
# result is [{'name': 'Amy'}, {'name': 'Zoe'}]
```

### `Exception(value)` -> Exception
Create an exception. MUST be returned (not raised): `return Exception('Error message')`. Breaks out of any nested function.

---

## COMPREHENSIONS

### List Comprehension
```
foo = [1, 2, 3]
bar = [x ** 2 for x in foo]
# bar is [1, 4, 9]
```
NO conditions allowed in comprehensions. This is NOT valid: `[x for x in foo if x > 2]`. Use `filter()` instead.

### Dict Comprehension
From dict:
```
foo = {'chunky': 'ice cream'}
bar = {k + ' monkey': v + ' cone' for k, v in foo}
# bar is {'chunky monkey': 'ice cream cone'}
```
From list (index is first variable, value is second):
```
lst = ["foo", "bar"]
result = {val + str(idx): "test" + str(idx) for idx, val in lst}
# result is {'foo0': 'test0', 'bar1': 'test1'}
```
NO conditions allowed in comprehensions.

---

## DATETIME LIBRARY

All datetime functions are called as `datetime.function_name(...)`. All return datetimes unless noted. Datetimes are ALWAYS in site timezone.

### Creation
- `datetime.now()` -> datetime: Current time.
- `datetime.from_unix(ts=<dec or int>)` -> datetime: From Unix timestamp (UTC).
- `datetime.from_date_and_time(year=<num>, month=<num>, day=<num>, hour=<num or None>, minute=<num or None>, second=<num or None>)` -> datetime: Year, month, day required. Others default to current time values if None.

### Info/Formatting
- `datetime.info(dt=<datetime>)` -> dict: Returns `{'day_of_month': dec, 'day_of_week': str, 'day_of_year': dec, 'hour': dec, 'minute': dec, 'month': str, 'month_as_number': dec, 'quarter': dec, 'second': dec, 'timezone': str, 'unix': dec, 'week_of_year': dec, 'year': dec}`. `day_of_week` is lowercase: `'monday'`, `'tuesday'`, etc. `month` is lowercase: `'january'`, etc.
- `datetime.format(dt=<datetime>, fmt=<str>)` -> str: Format with tokens. Key tokens: `YYYY`=4-digit year, `MM`=2-digit month, `DD`=2-digit day, `HH`=24h hour, `mm`=minute, `ss`=second, `A`=AM/PM, `dddd`=day name, `MMMM`=month name. Escape with `[]`.
- `datetime.difference(dt1=<datetime>, dt2=<datetime>, as_seconds=False, as_minutes=False, as_hours=False, as_days=False)` -> dec: Returns dt1 - dt2 in specified unit. Default is seconds.
- `datetime.difference_relative(dt1=<datetime>, dt2=<datetime>)` -> dict: Returns `{'years': dec, 'months': dec, 'weeks': dec, 'days': dec, 'hours': dec, 'minutes': dec, 'seconds': dec}`. Ignores DST transitions.

### Transformations
- `datetime.add(dt=<datetime>, years=0, months=0, days=0, hours=0, minutes=0, seconds=0)` -> datetime: Add duration. Use negative values to subtract.
- `datetime.modify(dt=<datetime>, year=None, month=None, day=None, hour=None, minute=None, second=None)` -> datetime: Override specific components.
- `datetime.start_of(dt=<datetime>, unit=<str>)` -> datetime: Start of `'hour'`, `'day'`, `'week'` (Monday 00:00), `'month'`, or `'year'`.
- `datetime.end_of(dt=<datetime>, unit=<str>)` -> datetime: End of `'hour'`, `'day'`, `'week'` (Sunday 23:59:59), `'month'`, or `'year'`.
- `datetime.first_of(dt=<datetime>, unit=<str>, day_of_week=None)` -> datetime: First of `'month'`, `'quarter'`, or `'year'`. With `day_of_week`, first occurrence of that weekday.
- `datetime.last_of(dt=<datetime>, unit=<str>, day_of_week=None)` -> datetime: Last of `'month'`, `'quarter'`, or `'year'`. With `day_of_week`, last occurrence.
- `datetime.nth_of(dt=<datetime>, unit=<str>, day_of_week=<str>, nth=<dec>)` -> datetime: Nth weekday in unit.
- `datetime.last(dt=<datetime>, day_of_week=<str>)` -> datetime: Most recent preceding specified weekday. If called on that weekday, returns previous week's.
- `datetime.next(dt=<datetime>, day_of_week=<str>)` -> datetime: Next succeeding specified weekday. If called on that weekday, returns next week's.

---

## UTILITY LIBRARY

### util.strings
- `util.strings.lowercase(s=<str>)` -> str: Lowercase string.
- `util.strings.uppercase(s=<str>)` -> str: Uppercase string. NOTE: call is `util.strings.uppercase()` not `util.strings.to_uppercase()`.
- `util.strings.replace(s=<str>, remove=<str>, inject=<str>)` -> str: Replace all occurrences of `remove` with `inject`.
- `util.strings.split(s=<str>, separator=',', maxsplit=-1)` -> list of str.
- `util.strings.join(lst=<list of str>, s=<str>)` -> str: Join list with separator.
- `util.strings.strip(s=<str>)` -> str: Remove leading/trailing whitespace.
- `util.strings.substring(s=<str>, start=0, end=None)` -> str: Substring by index. Negative indices allowed.
- `util.strings.match(s=<str>, test=<str>)` -> bool: Glob-style pattern match. `*`=anything, `?`=single char, `[seq]`=any in seq, `[!seq]`=any not in seq. THIS IS THE ONLY WAY TO CHECK SUBSTRINGS. Use `util.strings.match(s=mystr, test='*substring*')`.
- `util.strings.to_decimal(s=<str>)` -> dec: Parse string to decimal.
- `util.strings.newline()` -> str: Returns `\n` character.
- `util.strings.tab()` -> str: Returns `\t` character.

### util.lists
- `util.lists.sublist(lst=<list>, start=0, end=None)` -> list: Sublist from start to end. Negative indices allowed.
- `util.lists.range(start=None, stop=None, step=None)` -> list of dec: Generate range. `util.lists.range(stop=5)` gives `[0, 1, 2, 3, 4]`.
- `util.lists.groupby(lst=<list>, key=<str or function>)` -> dict: Group elements. If key is string, groups by that dict path. If function, function must accept `key=` keyword.

### util.dicts
- `util.dicts.get(d=<dict>, path=<str>)` -> value or None: Get nested value by dot-separated path. Array indices with `[n]`. Returns None if not found. Example: `util.dicts.get(d=d, path='foo.bar[0].baz')`.
- `util.dicts.filter(d=<dict>, fn=<function>)` -> dict: Filter dict. Function signature: `def fn(key='', val='')` returning bool.
- `util.dicts.reduce(d=<dict>, fn=<function>, default=<value>)` -> value: Reduce dict. Function signature: `def fn(acc=None, key='', val='')`.
- `util.dicts.to_pairs(d=<dict>)` -> list of lists: Convert dict to `[['key1', val1], ['key2', val2], ...]`.

### util.math
- `util.math.floor(value=<dec or int>)` -> int: Floor.
- `util.math.ceiling(value=<dec or int>)` -> int: Ceiling.
- `util.math.modulo(value=<dec or int>, modulus=<dec or int>)` -> dec or int: Modulo. Returns dec if either operand is dec.

### util.random
- `util.random.choice(lst=<list>)` -> element: Random element from list.
- `util.random.integer(start=<dec or int>, end=<dec or int>)` -> dec: Random integer in [start, end). Returns dec, not int.
- `util.random.shuffle(lst=<list>)` -> list: Shuffled copy.

### util.forms
- `util.forms.form_response_from_form_id(form_id=<str>)` -> dict or None: Get full form response from form ID.
- `util.forms.form_response_value_from_form_id_and_field_id(form_id=<str>, field_id=<str>)` -> value or None: Get specific field value.

### util.reservations
NOTE: These only work in reservation scripts that have reservation context.
- `util.reservations.all()` -> list of dict: All single-resource reservations. For single-resource: returns `[reservation]`. For multi-resource: returns list of child reservations. USE THIS to iterate resources.
- `util.reservations.for_reservable(reservable_id=<str>)` -> dict or None: Get reservation for specific resource.

---

## API LIBRARY

The `api` library accesses the database as a site administrator. Available in reservation, rate, invoice, approver, and workflow scripts. NOT available in form visibility scripts.

All reservation API calls execute from the perspective of the reservation ALREADY BEING MADE. The current reservation is counted in results.

### api.reservations
- `api.reservations.count(...)` -> dec: Count reservations matching filters.
- `api.reservations.hours_consumed(...)` -> dec (with reservable_id) or dict (without): Total hours.
- `api.reservations.minutes_consumed(...)` -> dec or dict: Total minutes.
- `api.reservations.seconds_consumed(...)` -> dec or dict: Total seconds.
- `api.reservations.days_consumed(...)` -> dec or dict: Total days.
- `api.reservations.units_consumed(...)` -> dec or dict: Total units. Multi-unit reservations return duration * units.
- `api.reservations.fetch(...)` -> list of dict: Fetch full reservation dicts. EXPENSIVE - use only when other functions insufficient. Use `attribs` parameter to limit returned fields.
- `api.reservations.from_reservation_id(reservation_id=<str>, latest=<bool or None>)` -> dict or None: Get single reservation by ID. `latest=True` gets latest edit.
- `api.reservations.reservation_to_input_format(reservation=<dict>)` -> dict: Convert reservation dict to workflow input format.

Common filter parameters for count/consumed/fetch functions:
```
reservable_id: str = None       # Resource ID
user_id: str = None             # User ID
start: datetime = None          # Start time filter
end: datetime = None            # End time filter
tags: list of str = None        # Tags (case insensitive)
usergroup_name: str = None      # User group name (case insensitive)
account_number: str = None      # Account number
include_blocked: bool = False   # Include blocked resource reservations
include_cancelled: bool = False # Include cancelled reservations
include_ical_feeds: bool = False
include_maintenance: bool = False
include_maintenance_nonblocking: bool = False
include_templates: bool = True
requests: bool = None           # Filter requests instead of reservations
```

### api.resources
- `api.resources.from_id(reservable_id=<str>, attribs=None, attribs_only=False, check_status=False, full_training=False, inc_approvers=False, inc_rates=False, inc_user=False, showblocks=False)` -> dict or None: Get resource details.
- `api.resources.tags(reservable_id=<str>)` -> list of str: Get tags for resource.
- `api.resources.for_tag(tag=<str>, include_inactive=False)` -> list of str: Get resource IDs by tag.
- `api.resources.related(reservable_id=<str>, include_inactive=False)` -> list of str: Get related resource IDs.
- `api.resources.custom_property(reservable_id=<str>, prop_name=<str>)` -> str, dec, or None: Get custom property (case insensitive name). Dates returned as 'YYYY-MM-DD' string.
- `api.resources.credentials_required(reservable_id=<str>)` -> list of dict: Required credentials.
- `api.resources.temporary_tag(reservable_ids=<list of str>)` -> str: Create temp tag for filtering.
- `api.resources.available(start=<datetime>, end=<datetime>, requested=<list>, user_id=<str>, ...)` -> dict: Check availability. `requested` format: `[["reservable_id", units]]` or `[["reservable_id", units, "named_unit_id"]]`.

### api.users
- `api.users.from_user_id(user_id=<str>)` -> dict: `{'user_id': str, 'email': str, 'display_name': str}`.
- `api.users.from_email(email=<str>, include_unverified=True)` -> dict: Same format.
- `api.users.usergroups(user_id=<str>)` -> list of dict: `[{'usergroup_id': int, 'name': str, 'color': str, 'meta_data': None|dict, 'reservation_visibility': bool, 'reservation_editing': bool}]`.
- `api.users.account_numbers(user_id=<str>)` -> list of dict: `[{'account_number': str, 'description': str, 'invoice_email': str, 'valid_from': None|datetime, 'valid_until': None|datetime}]`.
- `api.users.credentials(user_id=<str>)` -> list of dict: Credential records (includes expired). Check `expired` field.
- `api.users.fetch(training_id=None, training_name=None, usergroup_id=None, usergroup_name=None)` -> list of dict: All users with optional filters. May timeout on large sites.

### api.sites
- `api.sites.site_custom_property_from_portal(name=<str>)` -> str, dec, bool, or None.
- `api.sites.site_user_custom_property(name=<str>, user_id=<str>)` -> str, dec, bool, or None.

### api.forms
- `api.forms.form_response_from_form_id_with_evaluated_scripts(form_id=<str>)` -> dict: Form response with `values_show_if_scripts` key containing row visibility.

---

## SCRIPT TYPES AND THEIR CONTEXTS

### 1. RESERVATION SCRIPTS

Purpose: Gate or modify reservation/request creation and editing.

Context variables available at top level (NOT inside user functions):
- `reservation` (dict): The reservation being made. See Reservation Dict below.
- `script` (dict): `{'attached_to_reservable_ids': [str], 'site_reservation_script_id': str}`.
- `user_logged_in` (dict): `{'bot': bool, 'display_name': str, 'email': str, 'is_administrator': bool, 'is_moderator': bool, 'user_id': str}`.

Return values:
- `return True` : Reservation can proceed.
- `return Exception('message')` : Block with conflict message string.
- `return Exception({...})` : Block with dict controlling UI (see Exception Dict below).
- `return {'disclaimer_top': '## markdown'}` : Allow but show top disclaimer.
- `return {'disclaimer_resource': '## markdown'}` : Allow but show resource disclaimer.
- `return {'lockNote': bool, 'lockPurpose': bool}` : Allow but lock note/purpose fields.

Exception dict structure for UI control:
```
{
  'conflict': str,              # Conflict message
  'alert': {                    # Show alert popup
    'title': str,
    'text': str,
    'confirmText': str,         # Optional button text
    'type': str,                # 'error','info','question','success','warning'
  },
  'times': {                    # Modify dates
    'start': datetime,
    'end': datetime,
    'lockStart': bool,          # Lock until conflict cleared
    'lockEnd': bool,
    'lockStartPermanent': bool, # Lock permanently
    'lockEndPermanent': bool,
  },
  'reservables': [              # Set resources
    {
      'reservable_id': str,     # Required
      'units': dec or int,      # >= 1, default 1
      'rate_id': dec or int,
    },
  ],
  'note': str,                  # Set note
  'purpose': str,               # Set purpose
  'lockNote': bool,
  'lockPurpose': bool,
}
```

IMPORTANT: Scripts attached to a resource apply to the ENTIRE reservation, not just that resource. For multi-resource reservations, use `util.reservations.all()` to iterate children, and check tags or IDs to target specific resources.

IMPORTANT: API calls see the reservation as already made. If checking limits, the current reservation is already counted.

### 2. RATE SCRIPTS

Purpose: Dynamically calculate pricing for a reservation.

Context variables:
- `reservation` (dict): The reservation.
- `script` (dict): `{'attached_to_reservable_id': str, 'attached_to_named_unit_id': str, 'rate': dict, 'site_reservation_script_id': str}`. The `rate` key contains the base rate info.
- `user_logged_in` (dict): Same as reservation scripts.

MUST return a dict:
```
{
  'rate': dec,                  # Rate amount
  'rate_unit': str,             # REQUIRED. One of: 'per hour','per use','per block','each','per request','per session','per sample','per km','per mile','per mL','per L','per person','per day','per week','per month'
  'rate_basis': str,            # REQUIRED. One of: 'per unit','per reservable'
  'rate_description': str,      # Description shown to user
  'rate_int': int,              # Integer rate in cents
  'tax_rate': int,              # Tax as 10000 * percentage (13.4% = 134000)
  'tax_code': str,
  'tax_note': str,
  'prorate_half_interval_multiplier': dec,
  'sku': str,
  'meta_data': dict,
}
```

Rate scripts CANNOT return Exception to block - they must always return a valid rate dict.

### 3. INVOICE SCRIPTS

Purpose: Customize invoice items when a reservation is invoiced.

Context variables:
- `reservation` (dict): The reservation being invoiced.
- `parent_reservation` (dict): Parent reservation for multi-resource.
- `invoice` (dict): Invoice being generated.
- `invoice_items` (list of dict): Default invoice items.

Return values:
- `return {}` : Use default invoice items.
- `return {'invoice_items': []}` : No invoice items (removes default).
- `return {'invoice_items': [...]}` : Replace with specified items.
- `return {'invoice': {...}, 'invoice_items': [...]}` : Modify both.

Invoice item dict:
```
{
  'date': str,          # ISO date YYYY-MM-DD
  'item': str,          # Short name
  'sku': str,
  'description': str,
  'units': dec,         # Quantity
  'unit_rate': dec,     # Price per unit
  'units_name': str,    # e.g. 'hours', 'sessions'
  'tax_rate': int,      # 10000 * percentage
  'tax_code': str,
  'tax_note': str,
}
```

Invoice modification dict:
```
{
  'bill_to_account_number': str,
  'bill_to_address': str,
  'bill_to_email': str,
  'bill_to_name': str,
  'bill_to_user_id': str,
  'discount_rate': int,     # Hundredths of percent (12.55% = 1255)
  'due_date': str,          # ISO date
  'hidden_note': str,
  'invoice_date': str,      # ISO date
  'invoice_number_prefix': str,
  'memo': str,
  'payment_instructions': str,
  'purchase_order_number': str,
  'status': str,
}
```

### 4. APPROVER SCRIPTS

Purpose: Dynamically determine approval workflow.

Context variables:
- `approvers` (list of dict): Pre-set approvers from resource config.
- `reservation` (dict): The reservation.
- `previous_reservation` (dict or None): Original reservation if editing.
- `script` (dict): `{'attached_to_reservable_id': str, 'site_reservation_approvers_script_id': str}`.
- `reservation_form` (dict): Input JSON for looking up account numbers etc.
- `user_logged_in` (dict): Same as above.

Input approver dict format:
```
{
  'automatic': bool,
  'silent': bool,
  'approver_user_id': str,
  'approver_site_user_group_id': dec or int,
  'show_group_name': bool,
  'sub_approver_type': str,     # 'm_of_n', 'any', or 'all'
  'sub_approver_m_of_n': int,
  'approver_from': list of str, # 'reservable' and/or 'site_user'
}
```

MUST return a dict:
```
{
  'approvers': [               # Required
    {
      'automatic': bool,
      'silent': bool,
      'approver_user_id': str,          # For individual
      'approver_user_email': str,       # Alternative to user_id
      'approver_site_user_group_id': dec or int,  # For group
      'approver_site_user_group_name': str,       # Alternative to group_id
      'sub_approver_type': str,
      'sub_approver_m_of_n': dec or int,
    },
  ],
  'anyapprovers': bool,        # Optional
}
```
Return `{'approvers': []}` to skip all approvals.

### 5. WORKFLOW SCRIPTS

Purpose: Process data and generate inputs for workflow tasks (emails, invoices, credentials, webhooks, etc.).

Context variables:
- `reservation` (dict): The triggering reservation.
- `input_task` (dict or None): Output from a previous script task.
- `user_logged_in` (dict): Same as above.

Return any value needed by downstream tasks. Common patterns:

For email tasks:
```
return {
  'recipient_id': str,      # User ID
  'cc_ids': [str],
  'bcc_ids': [str],
  'subject': str,
  'body': str,
  'vars': {str: str},       # Template variables
}
```

For multiple task outputs:
```
return {
  'list': {
    'items': [
      {'field': 'value', 'for_task_id': 'task_1'},
      {'field': 'value', 'for_task_id': 'task_2'},
    ]
  }
}
```

To skip a task: `return {'skip': 'task_id_to_skip'}`.

---

## RESERVATION DICT STRUCTURE

Key fields available in `reservation`:
```
{
  'reservation_id': str,
  'start': datetime,
  'end': datetime,
  'duration': dec,               # In seconds
  'units': dec,
  'status': str,
  'cancelled': bool,
  'checked_in': bool,
  'created': datetime,
  'current': bool,
  'is_loan': bool,
  'maintenance': bool,
  'note': str,
  'purpose': str,
  'rate': dec,
  'rate_description': str,
  'rate_unit': str,
  'rate_basis': str,
  'soft': bool,
  'summary': str,
  'account_number': str,
  'site_id': str,
  'site_name': str,
  'reservation_url': str,
  'reservation_type': str,

  'reserved_for': {
    'email': str,
    'display_name': str,
    'user_id': str,
  },
  'created_by': {
    'email': str,
    'display_name': str,
    'user_id': str,
  },

  # Single-resource only (not on parent multi-resource):
  'reservable': {
    'reservable_id': str,
    'name': str,
    'active': bool,
    'category': str,
    'units': dec,
    'loanable': bool,
    'bgcolor': str,
    # ... many more fields
  },

  # Multi-resource parent only:
  'reservation_children': [<reservation dict>],
  'reservation_parent': str,     # On children

  # Optional fields:
  'form_responses': [{
    'form': {
      'form_id': str,
      'name': str,
      'schema': [<form row dicts>],
    },
    'form_response_id': str,
    'values': {str: value},      # field_model -> value
  }],
  'approvals': [{
    'approval_id': str,
    'status': str,               # 'approved','denied','pending'
    'approver': {user dict},
  }],
  'named_unit': {
    'named_unit_id': str,
    'name': str,
    'properties': {str: str},
  },
  'price': dec,
  'accessory_users': [{user dict with 'checked_in','status'}],
  'recurring_reservation': {recurrence dict},
}
```

---

## COMMON PATTERNS

### Check if user is admin/moderator
```
if user_logged_in['is_administrator'] or user_logged_in['is_moderator']:
  return True
```

### Limit bookings per time period
```
def check_limit(resv=None, max_units=1):
  start_of_day = datetime.start_of(dt=resv['start'], unit='day')
  end_of_day = datetime.end_of(dt=resv['end'], unit='day')
  units = api.reservations.units_consumed(
    reservable_id=resv['reservable']['reservable_id'],
    user_id=resv['reserved_for']['user_id'],
    start=start_of_day,
    end=end_of_day)
  if units > max_units:
    return False
  return True

for resv in util.reservations.all():
  if not check_limit(resv=resv):
    return Exception('Limit exceeded.')
return True
```

### Check user group membership
```
groups = api.users.usergroups(user_id=reservation['reserved_for']['user_id'])
is_staff = False
for grp in groups:
  if grp['name'] == 'Staff':
    is_staff = True
if is_staff:
  return True
return Exception('Only staff may book this resource.')
```

### Check resource tags
```
tags = api.resources.tags(reservable_id=reservation['reservable']['reservable_id'])
if 'restricted' in tags:
  return Exception('This resource is restricted.')
return True
```

### Get form field value
```
value = util.forms.form_response_value_from_form_id_and_field_id(
  form_id='YOUR_FORM_ID',
  field_id='YOUR_FIELD_ID')
if value == 'blocked_value':
  return Exception('This value is not allowed.')
return True
```

### Check substring (no `in` for strings!)
```
# WRONG: 'foo' in some_string  -- this crashes or checks list membership
# RIGHT:
if util.strings.match(s=some_string, test='*foo*'):
  return Exception('Contains foo.')
return True
```

### Build a list incrementally
```
# Cannot use .append(). Use concatenation:
items = []
for x in source_list:
  items = items + [x]
```

### Update a dict field
```
# Cannot assign to dict key. Use merge:
my_dict = my_dict + {'field_to_update': new_value}
```

### Nested if (no elif)
```
if condition1:
  result = 'a'
else:
  if condition2:
    result = 'b'
  else:
    result = 'c'
```

### Safe None checking before accessing
```
value = util.dicts.get(d=some_dict, path='nested.path')
if value != None:
  # safe to use value
```

### Find available resource from a list
```
def find_free(start=None, end=None, ids=None, uid=''):
  requested = [[rid, 1] for rid in ids]
  avail = api.resources.available(
    start=start, end=end,
    requested=requested, user_id=uid)
  if len(avail['availability_combined']) == 0:
    return None
  return util.random.choice(lst=avail['availability_combined'])
```

---

## COMMON MISTAKES TO AVOID

1. Using positional args in user functions: `foo('bar')` -> Use `foo(x='bar')`.
2. Forgetting default values in params: `def f(x):` -> Use `def f(x=None):`.
3. Trying to mutate: `lst[0] = 5` or `d['k'] = v` -> Reassign entire variable.
4. Using `+=`: `x += 1` -> Use `x = x + 1`.
5. Mixing int and dec: `int(2) + 3` crashes -> Keep types consistent.
6. Using `in` for substring: `'foo' in 'foobar'` -> Use `util.strings.match()`.
7. Bare expression: `2 + 2` -> Assign it: `_ = 2 + 2`.
8. Accessing outer vars in function: Pass them as default parameters instead.
9. Using `elif`: -> Use `else:` then `if:` nested.
10. Relying on short-circuit: `x != None and x['key'] == 'val'` -> Both sides evaluate, will crash if x is None. Use nested if instead:
```
if x != None:
  if x['key'] == 'val':
    # safe
```
11. Functions without return: Every function path must return a value.
12. Not assigning function call result: `my_func()` alone is illegal -> `_ = my_func()` or `result = my_func()`.
13. Using Python builtins: `range()`, `print()`, `min()`, `max()`, `abs()`, `sum()`, `zip()`, `enumerate()` do not exist.
14. String indexing: `s[0]` does not work on strings. Use `util.strings.substring()`.
15. Using `.append()`, `.keys()`, `.values()`, `.items()` -> These methods do not exist.
