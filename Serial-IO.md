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

## Direct access to the serial ports

## Accessing the serial ports using the IP stack

## Modbus RTU, Modbus TCP, Modbus RTU over TCP

## Example 1: Serial port connected to a terminal

## Example 2: Terminal Server Relay

## Notes
1. Handler off: The app will not configure or open the port for direct access. However, this only applies to RS-232 direct access. Behavior for other modes of access is undefined and should not be assumed to be deterministic or predictable.