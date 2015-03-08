### Modbus Functions

* Read Coil Status 

`void ReadCoilStatus(uint16_t *registers);`

Build response frame with information about value of bits from Output Registers.

* Read Input Status

`void ReadInputStatus(void);`

Build response frame with information about value of bits from Input Registers.

* Read Holding Register

`void ReadHoldingRegisters(uint16_t *registers);`

Build response frame with information about value of registers from Output Register array.

* Read Input Register

`void ReadInputRegisters(void);`

Build response frame with information about value of registers from Input Register array.

* Force Single Coil

`void ForceSingleCoil(void);`

Changes value of bit specified in master querry.

* Preset Single Register

`void PresetSingleRegister(void);`

Changes value of register specified in querry.

* Force Multiple Registers

`void ForceMultipleRegisters(void);`

Changes value of multiple registers. 

* Error Message

`void ErrorMessage(uint8_t ErrorCode);`

Sends Error message. Error Code can be set as 

ILLEGAL_FUNCTION,


ILLEGAL_DATA_ADDR,


ILLEGAL_DATA_VAL,
