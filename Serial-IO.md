## Introduction

Most of the information you need to access the serial ports in your applications can be found in the User Manual. This document goes into more depth about a few important considerations.

## Handler Settings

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

## Handler Settings - More Detail

### ModbusRTU

### TerminalServer

### Cli

### ModbusPassthru

### Trace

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