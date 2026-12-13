---
title: "Running OCaml Bytecode Directly on an FPGA – A DIY CPU Adventure"
description: "A hobbyist builds a custom CPU that executes OCaml bytecode on a Digilent Nexys A7 board, comparing proprietary and open‑source FPGA toolchains."
date: 2026-12-13T02:36:28+00:00
category: "Tech Explained"
tags: ["fpga", "ocaml", "hardware", "open-source", "diy"]
source_name: "tunbury.org"
source_url: "https://www.tunbury.org/2026/12/02/zinc-fpga/"
image: "https://live.staticflickr.com/8122/8642625494_9960a2f96d_b.jpg"
image_alt: "VCCINT droop"
image_credit: "Russ Dill"
image_credit_url: "https://www.flickr.com/photos/31208937@N06"
image_source_url: "https://www.flickr.com/photos/31208937@N06/8642625494"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

A hobbyist recently dusted off a Digilent Nexys A7‑100T development board that had been idle in its packaging. Rather than using the board for typical demos—blinking LEDs, VGA output, or a soft‑RISC‑V core—the maker set out to implement a processor whose instruction set matches the bytecode format used by the OCaml programming language.  

The design was written in **Hardcaml**, an OCaml library that lets developers describe hardware circuits using familiar functional‑programming constructs instead of traditional Verilog or VHDL. By leveraging Hardcaml, the entire hardware description, testbench, and simulation environment live in a single OCaml project built with the Dune build system.  

After roughly two weeks of work, an unmodified OCaml 5.5.2 toplevel could be loaded and executed on the FPGA. The processor, named after the historic “ZINC” experiment that introduced the original OCaml bytecode abstract machine, runs as a multi‑stage pipeline (fetch, decode, execute) and operates on 32‑bit words, which aligns with OCaml’s 31‑bit tagged integer representation on 32‑bit platforms.  

The board’s resources—approximately 63 k lookup tables, 135 block RAMs, a handful of DSP slices, and 128 MiB of DDR2—proved sufficient to host the core, a small amount of on‑chip memory for the bytecode image, and a simple UART interface that streams output to a host computer. The host, a Raspberry Pi 5, uses **openFPGALoader** (available in Debian) to program the FPGA over USB and then communicates via the UART to drive the OCaml runtime.  

A notable part of the project was the comparison of two FPGA toolchains: the vendor‑provided Xilinx Vivado suite and the fully open‑source flow consisting of **Yosys**, **nextpnr**, and **Project X‑Ray** (often called “openXC7”). While Vivado required a large download, a proprietary license that must be renewed annually, and struggled with certain Linux environments, the open‑source chain was lightweight (about 1.5 GB), installed quickly, and built bitstreams in seconds. Minor hiccups—such as a malformed XDC constraints file that broke nextpnr’s parser—were resolved with simple text edits.  

Both toolchains produced a working bitstream, but timing analysis differed. Vivado’s timing reports matched the observed behavior, whereas nextpnr’s estimates were optimistic for paths that traversed the DSP blocks, and the open flow could not drive the external DDR2 memory. Consequently, the design kept the DDR2 unused and stored the entire OCaml program image in the on‑chip block RAMs, which comfortably fit the required space thanks to the bytecode’s compactness.  

To verify correctness, the developer used OCaml’s debug runtime (`ocamlrund`) which, when invoked with a special environment variable, prints the complete machine state before each instruction. The same bytecode image was loaded into both the hardware and a software simulator (implemented with Hardcaml’s `Cyclesim`). After each step, the two states were compared, and any divergence caused the hardware core to halt and display the offending opcode on the board’s 7‑segment display. This lock‑step testing method allowed the creator to iteratively implement missing opcodes, gradually expanding the CPU’s capabilities.  

In the end, the Nexys A7 board displayed the hexadecimal instruction count on its 7‑segment display while executing OCaml programs, proving that a functional‑language runtime can be run directly on reconfigurable silicon without a traditional operating system.  

## Why it matters  

### Bridging software and hardware with a high‑level language  

Most FPGA projects start with low‑level hardware description languages, which can be a steep learning curve for software‑centric engineers. By using Hardcaml, the entire hardware design is expressed in OCaml, a language many developers already know. This approach reduces the mental context switch between software and hardware, making FPGA experimentation more accessible to a broader audience.  

### Demonstrating a complete software stack on silicon  

Running an unmodified OCaml toplevel on an FPGA showcases that a full language runtime—complete with garbage collection, dynamic typing, and a standard library—can be hosted on modest reconfigurable hardware. It opens the door for niche applications where a high‑level language is needed close to the metal, such as rapid prototyping of domain‑specific languages, educational tools, or lightweight edge compute nodes that benefit from OCaml’s strong type system.  

### Highlighting the viability of open‑source FPGA toolchains  

The side‑by‑side comparison underscores a growing trend: open‑source FPGA flows are reaching parity for many hobbyist and research use‑cases. The ability to generate a functional bitstream without a vendor license, large downloads, or Windows‑only tools lowers the barrier to entry and aligns with the broader open‑hardware movement.  

### Lessons on resource budgeting  

The project illustrates how bytecode‑level virtual machines can be a good fit for FPGA block RAMs. Because the instruction set is independent of the underlying word size, the design fits comfortably within the 32‑bit block RAMs, avoiding the need for external memory and simplifying timing closure.  

## What you can do  

### 1. Set up a similar development environment  

```bash
# Install open‑source FPGA tools on Debian/Ubuntu
sudo apt update
sudo apt install -y yosys nextpnr-ecp5 openfpgaloader python3-duniverse

# Clone a Hardcaml‑based project template (replace with your own repo)
git clone https://github.com/example/hardcaml-ocaml-fpga.git
cd hardcaml-ocaml-fpga
dune build
```  

> **Warning**: The `dune build` command compiles OCaml code only; it does not program the FPGA.  

### 2. Generate a bitstream with the open flow  

```bash
# Synthesize the design
yosys -p "read_verilog top.v; synth_ecp5 -json top.json"

# Place and route
nextpnr-ecp5 --json top.json --write top_routed.json --device 85k --freq 100

# Create the final bitstream
ecpbram -g top_routed.json -o top.bit
```  

Adjust the device and frequency parameters to match your board (e.g., `xc7a100t` for the Nexys A7).  

### 3. Load the bitstream onto the board  

```bash
# Connect the board via USB and program it
openFPGALoader -b nexys_a7 top.bit
```  

### 4. Run OCaml bytecode  

On the host (e.g., a Raspberry Pi or any Linux machine with OCaml installed):  

```bash
# Compile a simple OCaml program to bytecode
ocamlc -output-obj hello.ml -o hello.bc

# Use the provided loader script to copy the bytecode into the FPGA’s RAM
./load_bytecode.sh hello.bc /dev/ttyUSB0
```  

The loader script reads the `.bc` file, marshals the initial data, and streams it over the UART to the FPGA, where the hardware core begins execution.  

### 5. Verify correctness with lock‑step testing  

Enable OCaml’s debug output:  

```bash
export OCAMLRUNPARAM=t=2
ocamlrun hello.bc
```  

Observe the state prints and compare them with the output of the Hardcaml simulator (`dune exec ./sim.exe`). Any mismatch indicates an unimplemented or mis‑implemented opcode, which you can then add to the Hardcaml description.  

## Key takeaways  

- **Hardcaml** lets you describe FPGA hardware in OCaml, unifying software and hardware development under a single language ecosystem.  
- An **OCaml bytecode interpreter** can be realized as a modest 32‑bit state machine on a mid‑range FPGA, running the full OCaml toplevel without modification.  
- **Open‑source FPGA toolchains** (Yosys/nextpnr/Project X‑Ray) provide a lightweight, license‑free alternative to vendor suites, though they may need manual tweaks for constraints files and may lack full support for external memory interfaces.  
- **Lock‑step testing** against OCaml’s debug runtime is an effective strategy for incremental hardware verification, turning each missing opcode into a concrete development task.  
- The project demonstrates that high‑level language runtimes are feasible on reconfigurable hardware, opening possibilities for rapid prototyping, education, and edge‑computing scenarios where language safety and expressiveness are valuable.
