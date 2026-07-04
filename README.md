# UART ↔ CAN Gateway — Interrupt-Driven C++

An embedded-style gateway that bridges UART and CAN ports using interrupt service routines, ring buffers, and a port factory — modeled and testable on the desktop.

## What it does
Routes messages between a UART port and a CAN port through a central gateway. Incoming bytes/frames are captured by ISRs into ring buffers, then consumed and forwarded by the gateway's event handler.

## Features
- `CPort` base class with `CUartPort` / `CCanPort` specializations
- `CRingBuffer` — fixed-size ISR-safe buffering
- `CPortFactory` — factory pattern for port creation
- `CGateway` + `CEH` (event handler) routing logic
- Configurable via `config.h`

## Tech stack
C++ (C++17), design patterns (factory, layered ports), Doxygen, UML model (in `model/`), Eclipse CDT project.

## Build & run
```bash
g++ -std=c++17 myCode/*.cpp -o gateway
./gateway
```

