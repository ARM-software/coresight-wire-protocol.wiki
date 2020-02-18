

Coresight SoC-600 provides features that allow platforms to implement Debug and Trace functionality over a "Functional I/O" interface (as opposed to JTAG/SWD, HSSTP or other traditional debug and trace interfaces).


This allows high-speed functional interfaces (e.g. Ethernet, USB, PCIe, etc) that are already in the SoC to provide debug and trace. The debug and trace data can then be consumed by a host, e.g. a common PC (without the use of a traditional debug/trace probe), or by other specialized debug/trace hardware.
​

A SoC-600 primer for Functional I/O
---------------------


The Coresight SoC-600 standard describes a new CoreSight ETR (Embedded Trace Router) mode that can be used for streaming trace. An ETR can use RAM on the platform as a trace buffer. It can issue a hardware interrupt on a certain buffer fill level, which is processed by a PE (Processing Element) to transmit trace over the Functional I/O.
​

Coresight SoC-600 also describes, as part of ADIv6, a revised DAP architecture. A memory mapped AP (which can provide debug data) can be accessed by a PE.



Enabling Debug and Trace over a Functional I/O
---------------------

The platform to be debugged (i.e. the "target") will provide functionality to process ETR interrupts, read data from a given AP, and send/recv data over a functional I/O. Such a platform needs to:

* Bring up and maintain a functional I/O link to a host
* Collect trace data from an ETR and send it to a host
* Service debug requests from host (halting debug and configure CoreSight trace)
* Provide driver support for ETR and functional I/O
* Run "agent" software, and be able to do so without a host request


Optionally, the platform can provide a System Description File (SDF), which contains information about its Coresight topology and the addresses of Coresight components.

[[https://github.com/arturocastro-arm/coresight-wire-protocol/blob/master/res/cswp.png|alt=CSWP]]


Debug agent configurations
---------------------

The debug agent software can run either in the same processor that is being debugged, or in a separate processor.

When running in the same processor, the agent:

* Accesses Coresight components via a driver, or as memory mapped registers
* Does not need extra hardware
* Cannot provide halting debug
* Has an effect on the system under test (small execution overhead and shared bandwidth on functional I/O)
* Needs an OS with driver support
* Can collect samples of trace of specific OS processes

When running on a separate processor, the agent:

* Does not have an effect on the system under test
* Does not need a driver for Coresight access
* Enables halting debug and trace from boot
* Can be used for OS bring up on another processor
* Uses a separate link to host (no bandwidth contention, needs extra hardware)



Coresight Wire Protocol
---------------------

Coresight Wire Protocol (CSWP) is a defined command-response protocol between the host and the target debug agent. It is transport neutral and a reference C library for decoding and encoding commands and responses is provided in this package. The CSWP specification is available in this package, under cswp/doc.
​


Implementing debug support
---------------------

On the host side, the following components need to be provided:

* Debug interface via a subset of RDDI Debug, RDDI Config and RDDI MEM-AP APIs
* CSWP client layer
* Functional I/O client transport layer

On the target side:

* Debug agent with Coresight access
* CSWP server layer
* Functional I/O drivers and server transport layers


Implementing trace support
---------------------

On the host side:

* Trace interface via the RDDI streaming trace API
* Functional I/O client transport layer and/or driver

On the target side:

* ETR driver that configures ETR and processes interrupts
* Functional I/O server transport layer




ArmDS Integration
---------------------


ArmDS provides support to add, manage, debug and decode trace from platforms over a functional I/O, via its 3rd Party Probe (3PP) integration.


Once a new 3PP has been added to a Configuration Database, the probes.xml file can be edited to specify the location of RDDI library implementations and additional configuration files.


The README in this repository and the following links can provide further guidance:


[Debug and Trace over Functional IO](https://developer.arm.com/docs/101470/1900/debugging-embedded-systems/debug-and-trace-over-functional-io)

[Add a debug connection over Functional IO](https://developer.arm.com/docs/101470/1900/platform-configuration/debug-hardware-configuration/add-a-debug-connection-over-functional-io)