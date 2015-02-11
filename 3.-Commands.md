## Read
Read value(s) from a configured messages. The result can either be retrieved from the cache (without accessing the eBUS at all) or by directly querying the slave.

```
read [-v] [-f] [-m SECONDS] [-c CLASS] NAME [FIELD]
  -v          be verbose (include field names, units, and comments)
  -f          force reading from the bus (same as '-m 0')
  -m SECONDS  only return cached value if age is less than SECONDS [300]
  -c CLASS    limit to messages of CLASS
  NAME        the NAME of the message to send
  FIELD       only retrieve the single FIELD
```

If the configured message contains more than one field and a no particular field was requested, all fields are concatenated with a semicolon character in between, so the result in principle looks like this:
```
FIELD[;FIELD]*
```

## Write
Write value(s) in a configured message or directly send hex data.

```
write CLASS NAME VALUE[;VALUE]*
  CLASS    the CLASS of the message to send
  NAME     the NAME of the message to send
  VALUE    a single field VALUE
```

For directly sending hex data, use this format:
```
write -h ZZ PB SB NN Dx
  ZZ     destination address (e.g. "FE" for broadcast)
  PB SB  primary/secondary command byte
  NN     number of data bytes to send
  Dx     the data byte(s) to send
```

## Find
Find configured messages by name. This will also print the cached value if requested.

```
find [-v] [-r] [-w] [-p] [-d] [-c CLASS] [NAME]'
  -v       be verbose (include field names, units, and comments)
  -r       limit to active read messages (default all types)
  -w       limit to active write messages (default all types)
  -p       limit to passive messages (default all types)
  -d       only retrieve messages with actual data
  -c CLASS limit to messages of CLASS or a part thereof
  NAME     the NAME of the message to find or a part thereof
```

## Listen
Start or stop printing changed values.

To start listening:
```
listen
```
To stop listening:
```
listen stop
```

If the client is listening for changes, ebusd will automatically feed it with each message that changed a previously cached value like this:
```
CLASS NAME = FIELD[;FIELD]*
```

## State
Report the bus state (signal acquisition).
```
state
```

## Scan
Scan for all seen or all possible slaves, or report the scan result.

To initiate a scan for seen slave adresses:
```
scan
```
To initiate a scan for all possible slave adresses:
```
scan full
```
To show the scan result:
```
scan result
```

The scanning takes a little time depending on the number of queried slaves and the scan configuration (see [Scan](../Configuration#Scan)).

The result could look like e.g. this:
```
08;Joh. Vaillant GmbH & Co.;EHP00;0327;7201;21074500;100027790;000000000;N8
15;Joh. Vaillant GmbH & Co.;UIH00;0216;6901;        ;         ;         ;
23;Joh. Vaillant GmbH & Co.;EHP00;0327;7201;21074500;100027790;000000000;N8
25;Joh. Vaillant GmbH & Co.;EHP00;0327;7201;21074500;100027790;000000000;N8
50;Joh. Vaillant GmbH & Co.;EHP00;0327;7201;21074500;100027790;000000000;N8
52;Joh. Vaillant GmbH & Co.;MC2  ;0500;6301;21114030;6782<<<<0;000000000;N6
53;Joh. Vaillant GmbH & Co.;MC2  ;0500;6301;21114030;6782<<<<0;000000000;N6
```

The columns are:

* slave address
* manufacturer name or code
* device identification
* software version
* hardware version
* further columns depend on the scan configuration (see TODO)


## Logging
Adjust the log level or the log facilities.

Set the area(s) to log:
```
log areas AREA[,AREA]*
```

The possible AREA values are:

* **main**: primary system messages
* **network**: networking subsystem messages
* **bus**: bus related messages
* **update**: updates of message values found by listeing to the eBUS
* **all**: include all areas

Set the log level:
```
log level LEVEL
```

The possible LEVEL values are (similar to syslog):

* **error**: only error messages
* **notice**: error and noticeable messages
* **info**: error, noticeable and informational messages
* **debug**: all messages including debug

## Other
Toggle logging received/sent raw data:
```
raw
```

Toggle writing dump file with received data:
```
dump
```

Reload the message configration files:
```
reload
```

Stop the ebusd process (this will probably be removed in a future version of ebusd):
```
stop
```

Close the client connection:
```
quit
```

Print help:
```
help
```

Print help on a particular command:
```
help COMMAND
```
