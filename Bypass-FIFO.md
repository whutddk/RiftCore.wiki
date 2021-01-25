# Bypass FIFO

### Parameter
|Name|Description|
|---|----|
|DW | data width |


### Port

|Name|Direction|Width|Description|
|------|-------|------|------|
|valid_i|Input | 1 | Allow input from pervious stage |
|data_i|Input | DW | Input data from pervious stage|
|ready_i| Output | 1 | Indicate that the bypass FIFO is allowing input at the time |
|valid_o| Output | 1 | Indicate that the bypass FIFO is allowing output at the time |
|data_o| Output | DW | Output data to next stage|
| ready_o| Input | 1| Allow the bypass FIFO to output the data|

|flush| Input | 1 | Synchronous reset of Flip-Flop. Active High|
|CLK | Input | 1 | Clock drives the Flip-Flop|
|RSTn| Input | 1 | Asynchronous reset of Flip-Flop. Active Low|


--------------------------------

Bypass FIFO is used to temporally store data between combination logic. The data will be stored in the `buff/FIFO` when the data comes but the next stage is not ready.

![bpFIFO](https://github.com/whutddk/RiftCore/blob/develop/doc/bpFIFO.png)