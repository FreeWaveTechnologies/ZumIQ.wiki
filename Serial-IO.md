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
| off            | Port will not be configured or opened (RS-232 only - see note below)  |

## Handler Settings - Detail

### ModbusRTU

This allows the ZumLink to receive, process, and respond to Modbus RTU commands. The ZumLink's Modbus registers are listed in the User's manual. They can also be listed using the CLI command ** modbus.modbusLayout**.

### TerminalServer

### Cli

This puts the FreeWave Shell CLI on the port. This is the same command-line interface that the user accesses through the USB/serial connection or through an **ssh** connection.

### ModbusPassthru

In ModbusPassthru mode, the ZumLink takes commands that come in through Modbus RTU (the other COM port), MOdbus TCP (port 502) or MOdbus RTU over TCP (port) 5021. 

If a command is intended for a Modbus device ID other than the ZumLink, it passes the command to the Modbus device and returns the response to the sender. If a command is intended for the ZumLink (default Modbus Device ID is 1), it processes the command itself and returns a response to the sender. 

### Trace

Similar to Cli, but it also puts a trace on the serial port.

### Setup

### off

## Direct Access to the Serial Ports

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
1. Handler off: The app will not configure or open the port for direct access. However, this only applies to RS-232 direct access. Behavior for other modes of access is undefined and should not be assumed to be deterministic or predictable.