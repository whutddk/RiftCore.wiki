# Inner CrossBar

There are 4 master ports and more than 4 slave ports on the inner cross Bar.

| Slave\Master | Front Port | DM | IFU | LSU |
| ------------ | ---------- | -- | --- | --- |
| ROM          |  o         | o  | o   | X   |
| DM_slave     |  o         | o  | o   | X   |
| CLINT        |  o         | o  | X   | o   |
| PLIC         |  o         | o  | X   | o   |
|Peripherals Bus| o         | o  | o   | o   |
|System Bus    |  o         | o  | o   | o   |
| Memory Bus   |  MUX       | MUX| MUX | MUX |
| Icache       |  X         | X  | MUX | X   |
| Dcache       |  MUX       | MUX| X   | MUX |









* IFU, DM, and Front-Port can produce read-only-access on I-Cache.
* LSU, DM, and Front-Port can produce read-and-write-access on D-Cache.
* ALL master can produce read-and-write-access on System-bus Port.
* DM can produce read-and-write-access on Program Buffer.
* IFU can produce read-only-access on Program Buffer.


------------------------------------
## Inner Memory Map
* 0x0000_0000 ~ 0x1FFF_FFFF: Inner Memory
  - 0x0000_0000 ~ 0x0000_FFFF (64kB): ROM.
  - 0x0100_0000 ~ 0x01FF_FFFF (16MB): DM
  - 0x0200_0000 ~ 0x02FF_FFFF (16MB): CLINT
  - 0x0130_0000 ~ 0x03FF_FFFF (16MB): PLIC
* 0x2000_0000 ~ 0x3FFF_FFFF: Peripherals Bus
* 0x4000_0000 ~ 0x7FFF_FFFF: System Bus
* 0x8000_0000 ~ 0xFFFF_FFFF: Memory Bus
