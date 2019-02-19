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
