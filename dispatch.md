## dispatch

Decoupled from the frontend, the dispatch stage is the first stage of the backend. The decoded information is pop out from instruction FIFO. The rs1 and rs2 are looked up from the rename table according to the rename active pointer, and the real indexes of rs1, rs2 will be dispatched. The rd0 will be malloc from the rename buffer if there is a free position, or the dispatch-stage will be stalled. All **WAR** and **WAW** will be resolved in this stage.

According to the execution unit and instruction, the information will be dispatched to different FIFO or parallel buffer belongs to the execution unit. 