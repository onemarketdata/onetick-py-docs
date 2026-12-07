# otp.DbShowRealtimeStats

### ``class DbShowRealtimeStats(, symbol=utils.adaptive, db=utils.adaptive, tick_type='ANY', start=utils.adaptive, end=utils.adaptive, query_parameters=None, **kwargs)``

Bases: ``Source``

Shows real-time database statistics. The database name will be extracted from the bound security.

A single tick is returned with the following fields:

* **REALTIME_DB_PRESENT_FLAG** - 1 if there is data in the real-time (in-memory) part of the database,
  0 otherwise.
* **LATEST_TICK_TV_SEC** - the timestamp of the latest tick in the real-time part of the database,
  as the number of seconds since the epoch (UTC).
* **LATEST_TICK_TV_USEC** - the fractional part of the timestamp of the latest tick, in microseconds.

The output doesn’t depend on the queried time interval.

* **Parameters:**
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

Show real-time statistics of the database:

```
>>> data = otp.DbShowRealtimeStats(db='US_COMP_REPLAY')
>>> otp.run(data, start=otp.dt(2026, 11, 25), end=otp.dt(2026, 11, 26))
        Time  REALTIME_DB_PRESENT_FLAG  LATEST_TICK_TV_SEC  LATEST_TICK_TV_USEC
0 2026-11-25                         1          1795795972               839000
```

##### SEE ALSO
**DB/SHOW_REALTIME_STATS** OneTick event processor
