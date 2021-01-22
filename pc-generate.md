## pc generate

In this stage, the next pc is generated, and the next instruction will be read out from ICCM then. 
When there is a mispredict or `fence_i` retire or `jalr` resolved, the address will update from `branch predict unit`, when there is an expectation flush, the address will update from `commit`. Or the address will be calculated by the previous one and align to 64bits.
 


