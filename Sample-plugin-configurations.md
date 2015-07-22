# Sample plugin configurations

## Disk I/O ops/sec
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

## Disk throughput
    [PerfCounterPlugin_diskstats_throughput]
    Object=LogicalDisk
    Counter=*
    IncludePaths=.+(Read|Write) Bytes/sec
    ExcludePaths=.+\(_Total\).+
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Disk Throughput
    GraphInfo=Shows the rate of disk I/O throughput per second
    GraphVLabel=Bytes/sec
    GraphCategory=disk
    GraphArgs=--base 1024 -l 0
    GraphDraw=LINE2

## Disk latency
    [PerfCounterPlugin_diskstats_latency]
    Object=LogicalDisk
    Counter=*
    IncludePaths=.+Avg. Disk sec/(Write|Read|Transfer)
    ExcludePaths=.+\(_Total\).+
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Disk latency
    GraphInfo=Shows average time needed to complete a request to the disk
    GraphVLabel=sec
    GraphCategory=disk
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## Disk access I/O block size
    [PerfCounterPlugin_diskstats_iosize]
    Object=LogicalDisk
    Counter=*
    IncludePaths=.+Avg. Disk Bytes/(Write|Read|Transfer)
    ExcludePaths=.+\(_Total\).+
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Disk I/O request size
    GraphInfo=Shows average size of requests to the disk
    GraphVLabel=Bytes
    GraphCategory=disk
    GraphArgs=--base 1024 -l 0
    GraphDraw=LINE2

## Disk utilization in percent
    [PerfCounterPlugin_diskstat_utilization]
    Object=LogicalDisk
    Counter=*
    IncludePaths=.+% Disk (Write |Read )?Time
    ExcludePaths=.+\(_Total\).+
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Disk I/O Time
    GraphInfo=Shows the percentage of elapsed time that the disk was busy servicing requests
    GraphVLabel=%
    GraphCategory=disk
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## Free disk space in percent
    [PerfCounterPlugin_diskstat_df]
    Object=LogicalDisk
    Counter=% Free Space
    ExcludePaths=.+\(_Total\).+
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Free Disk Space
    GraphCategory=disk
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## CPU time
    [PerfCounterPlugin_processor]
    Object=Processor
    Counter=*
    Instance=_Total
    IncludePaths=.+Time
    ExcludePaths=.+(Processor|C.) Time
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Processor Time
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=AREASTACK

## CPU frequency
    [PerfCounterPlugin_processor_frequency]
    Object=Processor Information
    Counter=Processor Frequency
    ExcludePaths=.+\([^_]*_Total\).+
    CounterFormat=double
    CounterMultiply=1000000.000
    GraphTitle=Processor Frequency
    GraphVLabel=Hz
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## Windows System object counters
    [PerfCounterPlugin_objects]
    Object=Objects
    Counter=*
    Instance=
    CounterFormat=int
    CounterMultiply=1.000000
    GraphTitle=System Objects
    GraphVLabel=count
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## VMware used VM processor frequency
This is supposed to work in VMware/vSphere virtual machines with the VMware Tools installed. In practice, this only works every so often, usually a couple of tries are required to make it work. Adding a retry function to the plugin might help.

    [PerfCounterPlugin_vm_processor_frequency]
    Object=VM Processor
    Counter=*
    Instance=_Total
    IncludePaths=.+MHz
    CounterFormat=double
    CounterMultiply=1000000.000
    GraphTitle=VM Processor Frequency
    GraphVLabel=Hz
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## VMware used VM memory
See notes for other VMware plugin.

    [PerfCounterPlugin_vm_memory]
    Object=VM Memory
    Counter=*
    Instance=
    ExcludePaths=.+Limit.+
    IncludePaths=.+MB
    CounterFormat=large
    CounterMultiply=1.000000
    GraphTitle=Memory Usage
    GraphInfo=This graphs shows the size of the various memory regions
    GraphVLabel=MB
    GraphCategory=system
    GraphArgs=--base 1024 -l 0
    GraphDraw=LINE2

## Network interface throughput
    [PerfCounterPlugin_if]
    Object=Network Interface
    Counter=*
    Instance=*
    IncludePaths=.+Bytes (Sent|Received)/sec
    ExcludePaths=.+\(_Total\).+
    CounterFormat=int
    CounterMultiply=1.000000
    GraphTitle=Network Throughput
    GraphInfo=This graphs shows the network adapter throughput in bytes
    GraphVLabel=Bytes
    GraphCategory=network
    GraphArgs=--base 1024 -l 0
    GraphDraw=LINE2

## TCP connections
Note: `CounterType=DERIVE` doesn't seem to work yet.

    [PerfCounterPlugin_tcpv4]
    Object=TCPv4
    Counter=*
    Instance=
    ExcludePaths=.+/sec
    CounterFormat=int
    CounterType=DERIVE
    CounterMultiply=1.000000
    GraphTitle=TCP connections
    GraphInfo=This graphs shows the TCP connection statistics
    GraphVLabel=connections
    GraphCategory=network
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

## Number of active and inactive RDP sessions
Mostly useful for Terminal Servers.

    [PerfCounterPlugin_rdpsessions]
    Object=Terminal Services
    Counter=*
    Instance=
    IncludePaths=.+(Ina|A)ctive sessions
    CounterFormat=int
    CounterMultiply=1.000000
    GraphTitle=Terminal Services Sessions
    GraphInfo=Number of Terminal Services sessions
    GraphVLabel=Sessions
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINESTACK2

## Pagefile usage in percent
    [PerfCounterPlugin_pagefile]
    Object=Paging File
    Counter=% Usage
    Instance=_Total
    CounterFormat=double
    CounterMultiply=1.000000
    GraphTitle=Pagefile Usage
    GraphVLabel=%
    GraphCategory=system
    GraphArgs=--base 1000 -l 0
    GraphDraw=LINE2

# System uptime
`CounterMultiply` ensures that the graph shows uptime in days.

    [PerfCounterPlugin_uptime]
    Object=System
    Counter=System Up Time
    Instance=
    GraphTitle=Uptime
    GraphCategory=system
    GraphDraw=AREA
    GraphArgs=--base 1000 -l 0
    DropTotal=0
    CounterFormat=large
    CounterMultiply=1.1574074074074073e-005

## Windows memory usage
Alternative for plain German configuration is commented out as an example of how to make a plugin with local names (if English doesn't work or is not needed).

    [PerfCounterPlugin_memory]
    Object=Memory
    ;Object=Arbeitsspeicher
    Counter=*
    Instance=
    ;UseEnglishObjectNames=0
    ;IncludePaths=.+(Zusagegrenze|(Verf.gbare|Cache|Zugesicherte|.+uslagerungsseiten.+) ?\(?[bB]ytes\)?)
    IncludePaths=.+(Commit Limit|(Available|Cache|Committed|Pool (Non)?[pP]aged( Resident)?) Bytes)
    CounterFormat=large
    CounterMultiply=1.000000
    GraphTitle=Memory Usage
    GraphInfo=This graphs shows the size of the various memory regions
    GraphVLabel=Bytes
    GraphCategory=system
    GraphArgs=--base 1024 -l 0
    GraphDraw=LINE2
