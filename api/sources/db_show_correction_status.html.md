# otp.DbShowCorrectionStatus

### ``class DbShowCorrectionStatus(, operation_id=None, symbol=utils.adaptive, db=utils.adaptive, tick_type='ANY', start=utils.adaptive, end=utils.adaptive, query_parameters=None, **kwargs)``

Bases: ``Source``

When correction EP’s (**DB/UPDATE**, **DB/DELETE**, **DB/INSERT_ROW**, **DB/INSERT_DATA_QUALITY_EVENT**)
are executed against an in-memory database and do not return an immediate outcome
(because memory loader is either not running or does not get to apply the correction
within the specified time frame), this event processor can later be used to check the result.

Output fields:

* **NUM_AFFECTED_ROWS** - the number of rows affected by the correction
* **STATUS** - the status of the operation. Possible values are `SUCCESS`, `FAILURE` and `IN_PROGRESS`
* **OPERATION_ID** - the operation ID (basically the same as the input param)
* **ERROR_MESSAGE** - the error message, in case the correction has failed
* **MESSAGE_TIMESTAMP** - the time at which the correction operation was completed
* **PROCESS_TYPE** - the type of the process that has applied the correction.
  At the moment the only possible value is `MEMORY LOADER`
* **PROCESS_HOST** - host name of the process that has applied the correction.
* **EXECUTABLE_PATH** - path of the executable that has applied the correction.

* **Parameters:**
  * **operation_id** (*str*) – The operation ID, returned by the corresponding correction EP.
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

    Default: `ANY`
  * **start** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **end** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **query_parameters** (``otp.QueryParameters``) – Additional query properties to be set in the resulting .otq file.
    They will be used if they are not overridden by other parameters or in ``otp.run``.

##### Examples

Show the status of the correction operation
(here the operation ID doesn’t exist, so the result is empty):

```
>>> data = otp.DbShowCorrectionStatus(operation_id='123', db='US_COMP_SAMPLE')
>>> otp.run(data, start=otp.dt(2024, 1, 2), end=otp.dt(2024, 1, 3))
Empty DataFrame
Columns: [Time, NUM_AFFECTED_ROWS, OPERATION_ID, STATUS, ERROR_MESSAGE, MESSAGE_TIMESTAMP,
          PROCESS_TYPE, PROCESS_HOST, EXECUTABLE_PATH]
Index: []
```

##### SEE ALSO
**DB/SHOW_CORRECTION_STATUS** OneTick event processor
