# Inner CrossBar

There are 4 master ports and more than 4 slave ports on the inner cross Bar.

* IFU, DM, and Front-Port can produce read-only-access on I-Cache.
* LSU, DM, and Front-Port can produce read-and-write-access on D-Cache.
* ALL master can produce read-and-write-access on System-bus Port.
* DM can produce read-and-write-access on Program Buffer.
* IFU can produce read-only-access on Program Buffer.


------------------------------------
* Inner Memory Map
* 0x0000_0000 ~ 0x1FFF_FFFF: Inner Memory
  - 
* 0x2000_0000 ~ 0x3FFF_FFFF: Peripherals Bus
* 0x4000_0000 ~ 0x7FFF_FFFF: System Bus
* 0x8000_0000 ~ 0xFFFF_FFFF: Memory Bus