## Introduction

Most of the information you need to access the serial ports in your applications can be found in the User Manual. This document goes into more depth about a few important considerations.

## Handler Settings - Summary

Options for the COM1 and COM2 Handler setting are summarized in Table 1 below. 

| Setting        | Description |
|----------------|-------------|
| Modbus RTU     | Allows for Modbus RTU command into the ZumLink                        |
| TerminalServer | Connects port 5041 (COM1) or 5042 (COM2) to the serial port           |
| Cli            | Puts the FreeWave Shell command-line interface on the serial port     |
| ModbusPassthru | Passes commands through the ZumLink to Modbus serial devices          |
| Trace          | Puts the CLI on the port with trace capability (useful for debugging) |
| Setup          | Sets the port and then frees it for direct access (RS-232/422 only)   |
| off            | Port will not be configured or opened (RS-232 only)                   |

## Handler Settings - Detail

### ModbusRTU

This allows the ZumLink to receive, process, and respond to Modbus RTU commands. The ZumLink's Modbus registers are listed in the User's manual. They can also be listed using the CLI command **modbus.modbusLayout**.

### TerminalServer

This connects port 5041 (COM1) or 5042 (COM2) to the serial port. In RS-232 mode, applications can connect to the port through either direct connection (see **Setup** below) or through the TCP ports. In RS-485, applications can connect to the serial  port through the TCP ports __only__.

### Cli

This puts the FreeWave Shell CLI on the port. This is the same command-line interface that the user accesses through the USB/serial connection or through an **ssh** connection.

### ModbusPassthru

In ModbusPassthru mode, the ZumLink takes commands that come in through Modbus RTU (the other COM port), MOdbus TCP (port 502) or Modbus RTU over TCP (port) 5021. 

If a command is intended for a Modbus device ID other than the ZumLink, it passes the command to the Modbus device and returns the response to the sender. If a command is intended for the ZumLink (its default Modbus Device ID is 1), it processes the command itself and returns a response to the sender. 

### Trace

Similar to Cli, but it also puts a trace on the serial port.

### Setup

This sets up the serial port and then frees the port for direct access. 

Direct access only works for RS-232 and RS-422, not for RS-485. Instead, for programmatic serial communications in RS-485 mode, set Handler to TerminalServer, and access the serial ports through the IP stack, using ports 5041 (COM1) and 5042 (COM2).

### off

Closes the serial port. With Handler set to off, an application cannot configure or open the port for direct access. However, this only applies to RS-232 direct access. Behavior for other modes of access is undefined and should not be assumed to be deterministic or predictable.

## Direct Access to the Serial Ports

In RS-232 or RS-485 mode, configure the serial port with the following settings. Settings not shown are at the user's discretion.
```
com1.mode=RS232
com1.handler=Setup
...
duplex=Full
```

COM1 can be accessed as **/dev/ttyO5**, and COM2 can be accessed as **/dev/ttyO1**. That's an "oh" for "output", not a "zero".

The following simple Python script demonstrates how to directly access the serial port. Two different serial libraries exist for Python, `serial` and `pyserial`. The `pyserial` library is preferred, and should be installed using `pip` before running this program.


## Accessing the Serial Ports Using the IP Stack

## RS-485 Half-Duplex vs. RS-422

(Derived from Marc Martin's work and input)

## Modbus RTU, Modbus TCP, Modbus RTU over TCP

## Programming Examples

### Example 1: Serial port connected to a terminal

### Example 2: Terminal Server Relay

### Example 4: Modbus RTU

### Example 5: Modbus TCP

### Example 6: Modbus RTU over TCP

## Notes
1. Handler off: 