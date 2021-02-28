A Universal Asynchronous Receiver/Transmitter (UART) is a hardware feature that handles communication.
The ESP32 chip has three UART controllers:
 * UART0 
 * UART1
 * UART2

Each UART controller is independently configurable with parameters such as baud rate, data bit length

The C struct configuration:
```c
const int uart_num = UART_NUM_2;
uart_config_t uart_config = {
    .baud_rate = 115200,
    .data_bits = UART_DATA_8_BITS,
    .parity = UART_PARITY_DISABLE,
    .stop_bits = UART_STOP_BITS_1,
    .flow_ctrl = UART_HW_FLOWCTRL_CTS_RTS,
    .rx_flow_ctrl_thresh = 122,
};
// Configure UART parameters
ESP_ERROR_CHECK(uart_param_config(uart_num, &uart_config));
```
The baud rate is the rate at which information is transferred in a communication channel.
In the serial port context, "9600 baud" means that the serial port is capable of transferring a maximum of 9600 bits per second.

You can easily access serial port information in any unix platform with this command: 
`stty -f /dev/ttyS0`

you can also change the baud rate using `tty speed 4800 < /dev/ttyS0 > /dev/ttyS0`