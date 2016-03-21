## Refactoring 

This seems to be one of Josh's goals, he doesn't like the way the code is currently structured. As a result of this refactoring, we also will do more JSON inspecting instead of relying on hardcoded keys.

***

`{"_id":{"$oid":"56ef460dd37f42431863210e"},"Client":{"IP":"127.0.0.1","TYPE":"HTTPS","Port":"4443","Socket":"55278","Data":{"clientURL":"/","Time":"1458521613.54"}}}

{"_id":{"$oid":"56ef4866d37f424c94b9b01d"},"Client":{"IP":"127.0.0.1","TYPE":"SSH","Port":"22","Socket":"55374","Data":{"Username":"local@localhost","Passwords":"True ","Key":null,"Time":"1458522214.44"}}}`

***

For example, the JSON will always have a id, client and data key. We shouldn't care what's inside of them like the current version does.