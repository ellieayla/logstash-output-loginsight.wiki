Accept syslog traffic in, add a field, and stream out to a remote Log Insight service.

```
{ syslog { "port" => "514" add_field => { "cluster" => "5" "env" => "production" } } }  output { loginsight { host => ["loginsight.example.com"] } }' --log.level=debug
```