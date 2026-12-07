# otp.DbShowDefaultTickTypes

### ``class DbShowDefaultTickTypes(, tick_type_name=None, symbol=utils.adaptive, db=utils.adaptive, tick_type='ANY', start=utils.adaptive, end=utils.adaptive, query_parameters=None, **kwargs)``

Bases: ``Source``

This event processor shows default schemas for the specified (or all) tick types for the queried database.
These schemas are created and modified using **DB/MODIFY_DEFAULT_TICK_TYPES** event processor.
They are recorded in the directory pointed to by the `DEFAULT_SCHEMA_DIR` locator parameter
for this database.
These schemas are used in the queries that have *Apply default db schema* query property enabled.
In those queries, the default schema configured for a tick type of a database
overrides tick descriptors of ticks extracted from that tick type of that database.
These schemas are also used in **DB/INSERT_ROW** event processor
if no ticks are present for the symbol and no schema is specified.

A tick is returned for each field of the configured default schema, for the specified tick type or,
if no tick type was specified in this EP, schemas for all tick types will be shown.

* **Parameters:**
  * **tick_type_name** (*str* *,* *optional*) – 

    If specified, output ticks will be produced only for the schema of this tick type.

    Default: not set
  * **symbol** (str, list of str, ``Source``, ``query``, ``eval query``) – 

    Symbol name to bind to the OneTick’s graph node.

    Input symbols for the queries that involve this event processor
    should be of the form `<db_name>::` or `<db_name>::<some symbol name>`,
    so if parameter `db` is set, the symbol is bound as `<db>::<symbol>`,
    otherwise the symbol must contain the database name.

    If the value is not a string (e.g. ``Source``), it is used as is
    (so the symbols must contain the database name) and parameter `db` can’t be set.

    If neither `symbol` nor `db` is set,
    the symbols from ``otp.run`` are used.
  * **db** (*str*) – 

    Name of the database.
    It is bound to the OneTick’s graph node as a part of the symbol (`<db>::` or `<db>::<symbol>`),
    so symbols can’t be passed to ``otp.run`` if this parameter is set.

    If not set, the database should be specified in `symbol`
    or in the symbols of ``otp.run``.
  * **tick_type** (*str*) – 

    Tick type to set on the OneTick’s graph node.
    It doesn’t affect the output of the event processor,
    use parameter `tick_type_name` to show the schema of the specific tick type.

    Default: `ANY`
  * **start** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **end** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **query_parameters** (``otp.QueryParameters``) – Additional query properties to be set in the resulting .otq file.
    They will be used if they are not overridden by other parameters or in ``otp.run``.

##### Examples

Show default schemas of all tick types of the database
(the database must have `DEFAULT_SCHEMA_DIR` locator parameter configured):

```
>>> data = otp.DbShowDefaultTickTypes(db='SOME_DB')
>>> otp.run(data, start=otp.dt(2024, 1, 1), end=otp.dt(2024, 1, 2))
        Time TICK_TYPE FIELD_NAME    TYPE  SIZE  STATE_KEY_FLAG TYPE_FOR_EP FIELD_PROPERTIES
0 2024-01-02       TT1      PRICE  DOUBLE     8               0      double
1 2024-01-02       TT1       SIZE   INT32     4               0         int
2 2024-01-02       TT2        QTY   INT64     8               0        long
```

Show default schema of the specific tick type:

```
>>> data = otp.DbShowDefaultTickTypes(tick_type_name='TT2', db='SOME_DB')
>>> otp.run(data, start=otp.dt(2024, 1, 1), end=otp.dt(2024, 1, 2))
        Time TICK_TYPE FIELD_NAME   TYPE  SIZE  STATE_KEY_FLAG TYPE_FOR_EP FIELD_PROPERTIES
0 2024-01-02       TT2        QTY  INT64     8               0        long
```

##### SEE ALSO
**DB/SHOW_DEFAULT_TICK_TYPES** OneTick event processor
