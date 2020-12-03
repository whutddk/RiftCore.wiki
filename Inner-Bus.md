# Inner CrossBar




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


--------------------------------------

There are 4 master ports and more than 4 slave ports on the inner cross Bar.

| Slave\Master | Front Port | DM | IFU | LSU |
| ------------ | ---------- | -- | --- | --- |
| ROM          |  o         | o  | o   | o   |
| DM_slave     |  o         | o  | o   | o   |
| CLINT        |  o         | o  | o   | o   |
| PLIC         |  o         | o  | o   | o   |
|Peripherals Bus| o         | o  | o   | o   |
|System Bus    |  o         | o  | o   | o   |
| Memory Bus   |  MUX       | MUX| MUX | MUX |
| Icache       |  X         | X  | MUX | X   |
| Dcache       |  MUX       | MUX| X   | MUX |

* among the bus, almost the whole map can be accessed, even IFU can only read. When one master tries to access memory, the inner-bus will decide whether and which the cache will be used, depending on who the master is and whether the cache is enabled. And it's invisible to the master.



