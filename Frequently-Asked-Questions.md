* **I see the following error in Zabbix: `"Received value [10,11353] is not suitable for value type [Numeric (float)]"`. What should I do?**
* Set `NLS_LANG` environment variable to `AMERICAN_AMERICA.{DB-ENCODING}` (for example, `AMERICAN_AMERICA.AL32UTF8`) and restart ZabbixDBA
---
* **How can I debug this application?**
* Change `INFO` to `DEBUG` in the first line of `conf/log4perl.conf` and restart ZabbixDBA