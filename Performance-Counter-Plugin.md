# Windows Performance Counter Plugin

The Windows Performance Counters are Windows' way of gathering statistics of all kinds.

Performance Counters are organized in a short hierarchy of `\\machine\object(instance)\counter`.
- `machine` is the machine (usually the local computer)
- `object` describes entities like `LogicalDisk`, `Processor`, `Memory` etc.
- `instance`s are specific instances, like CPU numbers (0, 1, 2, ...) or disks (`C:`)
- `counter`s describe what data is being collected, something like "Read Bytes/sec"

The plugin enables matching on a specific Object (not across Objects), Instance and Counter. Additionally, it allows to filter on the whole Performance Counter path (as described above) via regular expressions.

## Example
    [PerfCounterPlugin_diskstats_iops]
    Object=LogicalDisk
    Counter=*
    IncludePaths=.+((Read|Write).+|Split IO)/sec
    ExcludePaths=.+\(_Total\).+|.+ Bytes/sec
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Disk I/O operations
    GraphInfo=Shows the number of disk I/O operations per second
    GraphVLabel=I/O ops/sec
    GraphCategory=disk
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

Here we want to record the I/O operations per second of every logical disk in the system.
- `Object=LogicalDisk` - we want to gather logical disk statistics
- `Counter=*` - in general, we don't restrict to a particular counter since we want to have more than one counter value in the graph
- `IncludePaths` - we want to include metrics for "Reads/sec", "Writes/sec" and "Split IO/sec". There are many more counters at the "LogicalDisk" Object, be we only want those three. Note that the **complete** counter path is tested, and needs to end with `/sec` to satisfy the given regular expression (no need to include `^` at the start or `$` at the end)
- `ExcludePaths` - here we exclude `instance`s with the name "_Total" (because in this example we only want the individual disks recorded), it is surrounded by parentheses since that is how instances are specified in the path. We also exclude counters that end with `Bytes/sec`, because it would gather the wrong counters otherwise.
- `CounterFormat=double` - its a floating point value
- `CounterMultiply=1.000000` - no need to do any value adjustment

All the other values in this plugin definition are pretty much standard munin.