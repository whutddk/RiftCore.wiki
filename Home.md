# RiftCore
Welcome to the RiftCore wiki!


Currently, RiftCore is an 8-stage, multi-issue, out of order 64-bits RISC-V Core, which partially supports RV64IMC.  



---------------------------------
### Pineline

* pc Generate (and readout instr)
* instr fetch
* decode
* dispatch (and rename)
* issue ( and read op)
* execute
* writeback
* commit (and reOrder)

![architecture](https://github.com/whutddk/RiftCore/blob/develop/doc/riftCore%20micro-architecture.png)