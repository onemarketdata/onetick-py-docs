# otp.DbGetSymbolOffsets

### ``class DbGetSymbolOffsets(, symbol=utils.adaptive, db=None, tick_type=None, start=utils.adaptive, end=utils.adaptive, query_parameters=None, **kwargs)``

Bases: ``Source``

This EP shows data date, data file (usually the name of the file starts with `data_unassigned`),
start and end offsets within archive data file for each queried symbol for actually loaded days.

It must be the first (source) EP on the graph.

A tick is returned for each loaded day with fields
`DATADATE`, `DATA_FILE`, `START_OFFSET` and `END_OFFSET`.

* **Parameters:**
  * **symbol** (str, list of str, ``Source``, ``query``, ``eval query``) – Symbol(s) from which data should be taken.
    If set, will override the value specified in ``otp.run``.
  * **db** (*str* *,* *optional*) – 

    Database name to set on the OneTick’s graph node.

    If not set, the database should be specified in the symbols
    (parameter `symbol` or symbols of ``otp.run``).

    Note that this EP shows offsets in the database set in this parameter
    even if the symbol has another database.
  * **tick_type** (*str*) – 

    Tick type of the data to set on the OneTick’s graph node.

    This parameter is required, the result is empty for tick type `ANY`.
  * **start** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **end** (``datetime.datetime``, ``otp.datetime``) – Time interval from which the data should be taken.
    Not set by default – the values from ``otp.run`` will be used.
  * **query_parameters** (``otp.QueryParameters``) – Additional query properties to be set in the resulting .otq file.
    They will be used if they are not overridden by other parameters or in ``otp.run``.

##### Examples

Show the offsets of the symbol in the archive data files for each loaded day:

```
>>> data = otp.DbGetSymbolOffsets(db='US_COMP_SAMPLE', tick_type='TRD')
>>> data = data[['DATA_FILE', 'START_OFFSET', 'END_OFFSET']]
>>> otp.run(data, symbols='AAPL', start=otp.dt(2024, 2, 1), end=otp.dt(2024, 2, 6))
                 Time                                    DATA_FILE  START_OFFSET  END_OFFSET
0 2024-02-01 00:00:00  .../us_comp_sample/20240201/data_unassigned    9823406791  9840692324
1 2024-02-01 20:30:00  .../us_comp_sample/20240202/data_unassigned    9369482422  9392930699
2 2024-02-04 20:30:00  .../us_comp_sample/20240205/data_unassigned    7250630290  7267668912
3 2024-02-05 20:30:00  .../us_comp_sample/20240206/data_unassigned    7128814580  7128814580
```

##### SEE ALSO
**DB/GET_SYMBOL_OFFSETS** OneTick event processor
