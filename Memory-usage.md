There is profiling results gathered using `tools/memory-usage-profile.js`.

[24-hours profiles] waiting at the bottom of this page :)

[24-hours profiles]: https://github.com/Sannis/node-mysql-libmysqlclient/wiki/Memory-usage#wiki-24hours


## Short profiles

Auto GC:
[[images/memory-usage-profile-auto-gc.png]]

Heavy GC (25 times per tick):
[[images/memory-usage-profile-forced-gc.png]]


## 1 hour profiles

Auto GC:
[[images/memory-usage-profiles-60-minutes/gc-0.png]]

Force GC (1 time per tick):
[[images/memory-usage-profiles-60-minutes/gc-1.png]]

Heavy GC (25 times per tick):
[[images/memory-usage-profiles-60-minutes/gc-2.png]]


## 2 hours profiles

Auto GC:
[[images/memory-usage-profiles-120-minutes/gc-0.png]]

Force GC (1 time per tick):
[[images/memory-usage-profiles-120-minutes/gc-1.png]]

Heavy GC (25 times per tick):
[[images/memory-usage-profiles-120-minutes/gc-2.png]]


## <a id="24hours" />24 hours profiles with auto GC

Bindings connection class:
[[images/memory-usage-profiles-24-hours/connection-binding-gc-0.png]]

Queued connection class:
[[images/memory-usage-profiles-24-hours/connection-queued-gc-0.png]]

High-level connection class:
[[images/memory-usage-profiles-24-hours/connection-highlevel-gc-0.png]]