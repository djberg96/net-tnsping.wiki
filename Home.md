## Description
The net-tnsping library emulates the Oracle tnsping utility. It pings both the listener and the datasource.

## Prerequisites

   * dbi
   * net-ping
   * Any of the Oracle database drivers (oracle, oci8, ruby9i, etc)
   
## Installation

`gem install net-tnsping`

## Synopsis

```
require "net/tnsping"
include Net

t = Ping::TNS.new("my_db")

if t.ping?
  puts "Database appears to be up and running"
else
  puts "There was a problem: " + t.exception
end
```

## Maintainer Wanted

I haven't used Oracle in years, and so I would like to transfer this gem to someone who is both still using Oracle and is willing to maintain and update this library as needed.