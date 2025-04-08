# Bare Metal Operating System for Raspberry Pi 4
## Overview
Bare metal programming means writing software that runs directly on the hardware without an intervening operating system. In this project, you build your own operating system for the Raspberry Pi 4, starting from basic hardware initialization to implementing advanced features such as networking and multiprocessing. This guide outlines every major step of the project:
### Bootstrapping:
Early startup code and bootloader configuration.
### Building:
Setting up a cross-compilation toolchain and compiling your OS.
### UART:
Serial communication for debugging.
### Framebuffer:
 Initializing the video hardware to display output.
### Breakout Game:
This section implements a Breakout game to showcase the OS’s graphics rendering, input handling, and real-time processing capabilities.
### Bluetooth:
Enabling basic Bluetooth communication.
### Sound:
Setting up audio output capabilities.
### Breakout – Bluetooth Low Energy:
Expanding support to BLE devices.
### SPI/Ethernet:
Adding networking support via SPI-based Ethernet adapters.
### Multicore Breakout – Symmetric:
Implementing symmetric multiprocessing across the Pi’s cores.
### Multiprocessing: 
Expanding scheduling and context switching for parallel tasks.
### Interrupts:
Handling hardware interrupts efficiently.
### TCP/IP/Webserver: 
Building a lightweight networking stack and web server.
### Power Management: 
This module provides basic power management functionalities for Raspberry Pi 4 using direct MMIO and the mailbox interface.
### Power Management: 
This memory management module implements a simple dynamic memory allocator for bare-metal environments using a custom heap allocator.
### Final:
Integration and testing of the complete system.
## Table of Contents
[1.Introduction](#Intoduction)

[2.Hardware and Development Environment](#Hardware-and-Development-Environment)

[3.Project Roadmap and Components](#Project-Roadmap-and-Components)

[-Bootstrapping the OS](#Bootstrapping-the-OS)

[-Building the OS Image](#Building-the-OS-Image)

[-UART Initialization](#UART-Initialization)

[-Framebuffer Setup](#Framebuffer-Setup)

[-Breakout Game](#Breakout-Game)

[-Bluetooth Integration](#Bluetooth-Integration)

[-Sound Output](#Sound-Output)

[-Expanding to Bluetooth Low Energy](#Expanding-to-Bluetooth-Low-Energy)

[-PI/Ethernet Networking](#SPI/Ethernet-Networking)

[-Multicore & Multiprocessing](#Multicore-&-Multiprocessing)

[-Interrupt Handling](#Interrupt-Handling)

[-TCP/IP and Webserver](#TCP/IP-and-Webserver)

[-Power Management](#Power-Management)

[-Memory Management](#Memory-Management)

[-Final Integration](#Final-Integration)

[4.Conclusion](#Conclusion)

## Introduction
When you power on a modern computer, an operating system such as Windows, macOS, or Linux takes control of the hardware. These systems hide much of the low-level complexity from developers. In contrast, bare metal programming requires you to handle everything—from hardware initialization to complex task scheduling—directly on the device.

For this project, we use the Raspberry Pi 4 Model B, powered by a 1.5 GHz 64-bit quad-core Arm Cortex-A72 processor. The goal is to create a minimal yet functional OS that demonstrates the inner workings of system bootstrapping, device communication, and even network services—all without relying on an underlying OS.
## Hardware and Development Environment
### Hardware Prerequisites
    1)Raspberry Pi 4 with a dedicated power supply and HDMI cable.
    2)Micro-SD Card for booting.
    3)Monitor/TV connected via HDMI.
    4)Development Machine (Windows/Mac/Linux) with the ability to write to micro-SD cards (via an adapter or USB SD card reader).
### Software Tools
    1)Cross Compiler for ARM (e.g., GCC for ARM).
    2)Debugger/Serial Console to view UART outputs.
    3)Make/CMake for building the OS image.
## Project Roadmap and Components
### Bootstrapping the OS
#### Purpose:
Bootstrapping is the process of initializing the hardware and setting up the environment so that your OS can run.
#### Key Tasks:
    1)Write a minimal bootloader that configures the CPU, memory, and essential peripherals.
    2)Set up the initial stack and program counter.
    3)Load the main OS image from the micro-SD card into memory.
#### Diagram: Boot Process Flow
``` mermaid
[Power On]
    │
    ▼
[Bootloader]
    │  ← Initialize CPU & peripherals
    ▼
[Load OS Image]
    │
    ▼
[Jump to OS Main]
```
### Building the OS Image
#### Purpose:
Compile and link your code to create a binary image that the Raspberry Pi can execute.
#### Key Steps:
    1)Set up a cross-compilation environment.
    2)Organize your code into modules (e.g., UART, framebuffer, network stack).
    3)Create a linker script to correctly map the binary in memory.
    4)Generate an image file (e.g., kernel.img) that the Pi’s bootloader can load.
### UART Initialization
#### Purpose:
UART (Universal Asynchronous Receiver/Transmitter) provides serial communication, which is invaluable for debugging during early boot stages.
#### Tasks:
   1)Configure UART registers to set the correct baud rate.
   2)Write basic routines to send and receive characters.
   3)Use UART to output debugging messages during boot.
#### Diagram: UART Communication Flow
<pre>
+------------+       TX        +-----------------+
| Raspberry  |  ------------>  | Serial Terminal |
| Pi 4 Board |                | (Debugger/PC)   |
+------------+                +-----------------+
</pre>
### Framebuffer Setup

#### Purpose:
The framebuffer provides a memory buffer that represents the screen’s pixels. Initializing it is critical for drawing graphics or simple text output.
#### Key Steps:
    1)Initialize the VideoCore (or equivalent) hardware.
    2)Set the display mode (resolution, color depth).
    3)Create functions to draw pixels, lines, and basic shapes.

#### Diagram: Framebuffer Layout

<pre>
+-----------------------+
| Framebuffer Memory    |
| (Pixel Array)         |
|  ┌───┬───┬───┐ ...    |
|  │   │   │   │        |
|  ├───┼───┼───┤ ...    |
|  │   │   │   │        |
+-----------------------+
</pre>
### Breakout Game
#### Purpose:
Implementing a Breakout game in your bare-metal OS demonstrates graphics rendering, input handling, and real-time processing. It serves as a testbed for multitasking, performance optimization, and hardware interaction, showcasing your OS’s capabilities beyond basic functionality.
#### Key Strategies:
   1) Framebuffer Graphics – Directly render game objects to the screen.
   2) Input Handling – Process GPIO, USB, or UART inputs for paddle movement.
   3) Multitasking – Separate rendering, input, and logic for better performance.
### Bluetooth Integration
#### Purpose:
Add support for classic Bluetooth to allow the OS to communicate with Bluetooth-enabled devices.
#### Key Tasks:
    1) Initialize the Bluetooth hardware and configure its registers.
    2) Implement basic Bluetooth protocols for pairing and data transfer.
    3) Test connectivity using a Bluetooth terminal on a paired device.
### Sound Output
#### Purpose:
Introduce audio capabilities to play sounds or music from the OS.
#### Key Tasks:
   1) Initialize the audio subsystem.
   2) Configure digital-to-analog converters (DAC) or PWM channels to generate sound.
   3) Develop routines to handle simple audio output, such as beeps or synthesized tones.
### Expanding to Bluetooth Low Energy (BLE)
#### Purpose:
Extend the Bluetooth module to support BLE—a protocol optimized for low power, short-range communication.
#### Key Tasks:
    1) Update your Bluetooth initialization code to recognize BLE devices.
    2) Implement BLE-specific protocols and services.
    3) Test using BLE peripherals (e.g., heart rate monitors, beacons).
### SPI/Ethernet Networking
#### Purpose:
Integrate networking by interfacing with an SPI-based Ethernet adapter, enabling Internet connectivity.
#### Key Steps:
   1) Set up the SPI interface to communicate with the Ethernet hardware.
   2) Develop low-level drivers to send and receive packets.
   3) Validate the link by testing simple network protocols (e.g., ICMP ping).
#### Diagram: SPI to Ethernet Interface
<pre>
+------------------+        SPI Bus         +---------------------+
| Raspberry Pi 4   |  <-------------------> | Ethernet Adapter    |
| (Bare Metal OS)  |                        | (SPI Interface)     |
+------------------+                        +---------------------+
</pre>
### Multicore & Multiprocessing
#### Purpose:
Utilize the quad-core processor of the Raspberry Pi 4 by implementing symmetric multiprocessing (SMP) and basic task scheduling.
#### Key Steps:
    1) Initialize all CPU cores during boot.
    2) Design a scheduler to distribute tasks across cores.
    3) Implement inter-core communication mechanisms (e.g., shared memory, message passing).
#### Diagram: Multicore Synchronization
<pre>
       +---------+      +---------+
       | Core 0  |      | Core 1  |
       +----+----+      +----+----+
            │                │
            │  Shared Memory │
            └─────►◄───────┘
       +---------+      +---------+
       | Core 2  |      | Core 3  |
       +---------+      +---------+
</pre>
### Interrupt Handling
#### Purpose:
Efficiently respond to external events (e.g., keyboard input, timer events, network packets) by handling hardware interrupts.
#### Key Tasks:
   1) Set up the interrupt vector table.
   2) Write interrupt service routines (ISRs) for various hardware events.
   3) Ensure that ISRs are fast and that the system can resume normal operation quickly.
#### Diagram: Basic Interrupt Flow
<pre>
[Hardware Event]
       │
       ▼
[Interrupt Controller] → [ISR Dispatch]
       │
       ▼
[Handle Interrupt] → [Resume Task]
</pre>
### TCP/IP and Webserver
#### Purpose:
Implement a minimal TCP/IP stack and web server to demonstrate network communication and server-side capabilities on bare metal.
#### Key Steps:
   1) Build a basic TCP/IP stack that can handle packet routing, address resolution, and basic socket operations.
   2) Implement a simple web server that can serve static pages or respond to HTTP requests.
   3) Test connectivity by accessing the web server from another device on the same network.
#### Diagram: Network Stack Overview
<pre> 
[Application: Web Server]
         │
         ▼
[TCP/IP Stack]
         │
         ▼
[Ethernet Driver]  <-- SPI Interface --> [Ethernet Adapter]
         │
         ▼
[Network (LAN/Internet)]
</pre>
### Power Management
This module provides basic power management functionalities for Raspberry Pi 4 using direct MMIO and the mailbox interface.
#### Key Features: 
##### CPU Frequency Scaling:
      1)Uses the mailbox property interface to set the ARM CPU clock frequency.
      2)Constructs and sends a message to the GPU firmware to adjust clock rate (e.g., reduce to 600 MHz for power saving).
##### Peripheral Power Down:
UART0 and SPI0 are disabled by writing to their respective control registers, reducing idle power draw.
##### Low-Power Idle Mode:
       1)Implements enter_low_power_mode() using the ARM WFI instruction.
       2)This halts the CPU until the next interrupt, significantly reducing power while idle.
This approach balances simplicity and efficiency, allowing basic runtime power control in a bare-metal system without relying on a full-featured OS.
### Memory Managment
This memory management module implements a simple dynamic memory allocator for bare-metal environments using a custom heap allocator.
#### Key Features:
    1)Heap Initialization: A fixed-size heap (e.g., 1MB) is set up at system start using a statically allocated buffer. The entire heap is initially one large free block.
    2)Allocation (kmalloc): Finds a free block of suitable size, optionally splits it to minimize waste, and returns a pointer to usable memory.
    3)Freeing (kfree): Marks the block as free and merges adjacent free blocks to reduce fragmentation.
    4)Reallocation (krealloc): Resizes allocated memory, possibly by allocating a new block, copying contents, and freeing the old block.
    5)Fragmentation Management: Blocks are merged when freed to keep memory usage efficient.
    6)Debug Support: Includes a print_heap_status() function stub for monitoring the heap (e.g., via UART or framebuffer).
This is a lightweight and educational allocator useful for small-scale or kernel-level memory needs where MMU/virtual memory isn't yet enabled.
### Final Integration
#### Purpose:
Combine all the modules into a single cohesive operating system and perform comprehensive testing.
#### Key Tasks
   1) Merge code from UART, framebuffer, Bluetooth, networking, and multiprocessing modules.
   2) Refine system calls, scheduling, and memory management.
   3) Run integration tests to ensure that all components work seamlessly together.
   4) Document the final system architecture and usage guidelines.
#### Diagram: Overall OS Architecture
<pre>
       ┌──────────────────────────────┐
       │       Bare Metal OS          │
       │  ┌───────────────┐  ┌───────┐ │
       │  │   Kernel      │  │Drivers│ │
       │  └───────────────┘  └───────┘ │
       │       |    |    |           │
       │  [UART] [FB] [Bluetooth] ...  │
       └──────────────────────────────┘
</pre>
### Conclusion
Building a bare metal operating system for the Raspberry Pi 4 is a challenging but highly rewarding project. By starting with bootstrapping and fundamental hardware communication (UART), then gradually adding graphical output (framebuffer), connectivity (Bluetooth, SPI/Ethernet), and multitasking features (multiprocessing, interrupts), you gain deep insights into how operating systems function from the ground up. The final TCP/IP stack and web server tie everything together, demonstrating that even a bare metal OS can provide modern network services.
[Check the project here](https://github.com/users/AnassAslane/projects/3)