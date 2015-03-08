### Debug functions

* Delay Initialize


`void Delay_Init(void);`

Initializes timers for delay function

* Delay Function

`void Delay(uint32_t time);`

Accept time in miliseconds.

* Modbus Init

`void Modbus_Init(void);`

Initializes Modbus.

* UART Send String


`void UART_SendStr(const char *s);`

Sends character string via UART protocol needs Modbus init before.

* Byte to Hex

`void ByteToHex(char *hexstring, uint8_t byte);`

Rewrites one byte to Modbus ASCII char format. In Modbus ASCII Protocol one byte is described as 2 ASCII characters for example 0xA4 will be send as character 'A'(65 dec ASCII number) and '4'(52 dec).

* Hex to Byte

`void HexToByte(char *hexstring, uint8_t *byte);`

Rewrites two ASCII chars to one uint8.

* Hex to Byte 16bit version

`void HexToByte_4(char *hexstring_4, uint16_t *byte);`

Rewrites two ASCII chars to uint16.

* Byte to Hex 16bit version

`void ByteToHex_4(char *hexstring, uint16_t byte);`

Rewrites 16 bits to Modbus ASCII char format.

* Set Device Address

`void SetDevAddr(uint8_t Addr);`

Sets device address


* Rewriting chars


`void RewritingChars(char *destination, uint8_t from, uint8_t to);`

Rewrites chars from word(modbus frame) array to destination array