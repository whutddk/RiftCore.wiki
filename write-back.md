## write-back

In the write-back stage, all execution results will be written back into the physical register files in parallel, and those write-back logs will be set 1 to indicate the results are written back and the `RAW` is resolved.

No same physical register will write-back at the same time， for the `WAW` hazard is resolved in rename unit.

![writeback](https://github.com/whutddk/riftCore/raw/develop/doc/writeback.png)
