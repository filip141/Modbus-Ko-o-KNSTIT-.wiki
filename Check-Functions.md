### Check Functions


* Check Device Address

`uint8_t __checkAddr(uint8_t address); `

* Check Function Code

`uint8_t __checkFunc(uint8_t Function_Number); `

Our modbus suppor only few functions codes other codes generate error.

*Check Data Value

`uint8_t Check_DataVal(void);`


`uint8_t Check_DataVal_F16(uint16_t Databytes);`

Checks number of bytes and querry function.

*Check Data Address

`uint8_t Check_DataAddr_F01_F02(uint16_t FirstCoil, uint16_t NumOfCoils);`

`uint8_t Check_DataAddr_F03_F04(uint16_t FirstReg, uint16_t NumofRegs);`

`uint8_t Check_DataAddr_F05(uint16_t Coil);`

`uint8_t Check_DataAddr_F06(uint16_t Register);`

Checks Addresses in Querry Data field if correct return true else it generates error.