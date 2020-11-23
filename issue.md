## issue

There are 3 kinds of issue implementation, directly in-order, directly out-of-order, in-order-outside-out-of-order-inside.

#### directly in-order

* The `bru` and `csr` are not quite necessary to execute out-of-order. 
  - Bru will not generate an rd result. So it will not cause a **RAW** data hazard to the following instruction. If it is executed out-of-order, a much complex module should be implemented to reorder the pipeline flush. It's a low-profit design.
  - csr execution can not be canceled even if it has not been committed. As a result, csr should not be executed out-of-order.

#### directly out-of-order

These kinds of issues will check all the valid buffer. If the `RAW` data hazard is resolved, the op will be readout and send to the execution unit.
* The branch result of `jalr` may get directly from ras, otherwise, the pc Generate stage will be stalled and there will be no following instruction until `jalr` being executed. But the rd result may cause **RAW** data hazard to the following instruction, I still want it to be executed out-of-order.

#### in-order-outside-out-of-order-inside

* The lsu may implementation in this way in the following version, to improve the performance.


---------------------------------------------

#### issue block
Some situations may block the issue.
1. csr block
csr execution can not be canceled even if it has not been committed. The operation of the csr register will cause effort once it has been done. As a result, csr instruction will not be issued, until the previous instruction has been committed.
2. lsu block
Store memory execution can not be canceled even if it has not been committed. Also fence instruction will alter  the execution order.



