## pc generate

In this stage, the next fetch address is generated. 
* By default， the next address is the `+8` of the previous address, which is 64bits align, and the instruction fetch stage fetches 64bits instruction every time.
* When there is a mispredict or `fence_i` retire or `jalr` resolved, the address will update from `branch predict unit`, which can be not 64bits align
* when there is an expectation flush, the address will update from `commit`, which can be not 64bits align.

 ![pc generate](https://github.com/whutddk/riftcore/raw/develop/doc/pc_generate.png)



