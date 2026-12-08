---
title: "Inside Intel’s 8087: How a 1980s Chip Computed Logarithms"
description: "A look at the 8087 floating‑point coprocessor’s log instructions, the historic algorithms they use, and what modern developers can learn from this legacy design."
date: 2026-12-08T22:14:42+00:00
category: "Tech Explained"
tags: ["intel", "floating-point", "microcode", "cordic", "history"]
source_name: "Lobsters"
source_url: "http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html"
image: "https://live.staticflickr.com/4720/39452841025_8876b6be29_b.jpg"
image_alt: "Xbox (Original) CPU"
image_credit: "Diego3336"
image_credit_url: "https://www.flickr.com/photos/31018257@N00"
image_source_url: "https://www.flickr.com/photos/31018257@N00/39452841025"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

In the early 1980s Intel released a floating‑point coprocessor called the 8087 to work alongside its 8086 CPU. The chip was a popular add‑on for applications that needed heavy numeric crunching, such as computer‑aided design and spreadsheet programs, because it could accelerate floating‑point work by roughly two orders of magnitude.  

Among the instruction set the 8087 offered two dedicated logarithm operations. Those instructions turned out to be the most complex and slowest part of the processor’s microcode. Computing a logarithm is not a matter of simple addition or multiplication; it is a transcendental function that must be approximated. The designers therefore built a hybrid algorithm that combined a technique known as CORDIC with a rational polynomial approximation, achieving high accuracy while staying within the hardware constraints of the day.  

The author of the source article opened a physical 8087 die, removed the metal lid with a chisel, and examined the silicon under a metallurgical microscope. The central rectangular block on the die is the microcode ROM, holding 1,648 micro‑instructions that drive the chip’s behavior. Below that lies the datapath, the part of the silicon that actually performs arithmetic on 80‑bit floating‑point values.  

Key functional blocks visible in the datapath include:  

* **Exponent ROM** – stores fixed exponent values used by many operations.  
* **Constant ROM** – contains constants required for the CORDIC routine that underpins the logarithm calculation.  
* **Shifter** – a wide unit capable of moving a 64‑bit word left or right by any amount.  
* **Adder** – the core arithmetic engine; besides addition/subtraction it is reused in loops that implement multiplication, division, and square‑root.  
* **B register** – feeds one operand into the adder.  
* **Sum register** – captures the adder’s result.  
* **Stack and temporary registers** – hold the 80‑bit floating‑point numbers that flow through the processor.  
* **Shift register** – temporarily stores 16 quotient bits while the CORDIC iteration runs.  

The logarithm algorithm itself traces back to early 17th‑century work by English mathematician Henry Briggs, who spent years compiling base‑10 logarithm tables by hand. Those tables, published in 1617, listed logarithms to fifteen‑digit precision and were used for centuries. The 8087’s designers essentially digitized that historic method, using the pre‑computed differences from Briggs’ tables as a lookup source for the CORDIC routine.  

An anecdotal claim appears in the source material that physicist Richard Feynman invented the same algorithm during the Manhattan Project, but the article treats that story as implausible.  

## Why it matters  

Understanding how the 8087 tackled logarithms offers several lessons for modern engineers and security practitioners:  

1. **Algorithm‑hardware co‑design** – The 8087’s designers did not simply port a software routine; they crafted an algorithm that fit the chip’s limited arithmetic units, ROM size, and timing constraints. Today’s hardware accelerators (GPU shaders, FPGA cores, AI ASICs) face the same trade‑offs, and studying historic examples can inspire efficient designs.  

2. **Legacy instruction sets** – The 8087’s log instructions are still emulated by modern x86 CPUs for backward compatibility. Knowing the original microcode helps security analysts reason about timing side‑channels or potential micro‑architectural quirks that could affect sandboxed code.  

3. **Historical continuity of numerical methods** – The fact that a 400‑year‑old table underlies a 1980s silicon implementation shows how mathematical knowledge persists. Modern libraries (e.g., libm, Intel SVML) often reuse similar polynomial or CORDIC tricks, so the 8087 is a concrete illustration of that lineage.  

4. **Reverse engineering methodology** – The author’s approach—physically exposing the die, photographing it, and correlating visual structures with functional blocks—demonstrates a disciplined reverse‑engineering workflow. Security researchers can apply comparable techniques when analyzing undocumented firmware or custom ASICs.  

## What you can do  

### For developers working with floating‑point code  

* **Prefer library functions** – Modern compilers and standard libraries provide well‑tested logarithm implementations that are often hardware‑accelerated. Relying on them avoids the pitfalls of hand‑rolled approximations that may introduce subtle errors.  

* **Validate precision** – If you must implement a custom log routine (e.g., in an embedded environment without an FPU), test it against high‑precision reference values. Use a tool like `bc` or Python’s `decimal` module to generate ground truth.  

```bash
# Example: generate reference values with Python
python3 - <<'PY'
from decimal import Decimal, getcontext
getcontext().prec = 30
for i in range(1, 11):
    print(i, Decimal(i).ln())
PY
```

### For security analysts  

* **Check for legacy instruction use** – When reviewing binaries that target older x86 platforms, look for the 8087 log opcodes (`FLOG` family). Their presence may indicate reliance on older floating‑point behavior, which could affect emulation accuracy in sandbox environments.  

* **Consider timing variance** – The logarithm instructions were the slowest on the 8087. In a modern context, any code path that still triggers those legacy instructions could exhibit measurable timing differences, potentially useful for side‑channel analysis.  

### For hardware hobbyists and reverse‑engineers  

* **Document your die‑shots** – If you ever open a chip, follow the systematic approach shown in the source: photograph the whole die, then zoom on functional blocks, and map them to known structures (ROM, shifter, adder).  

* **Use open‑source tools** – Projects like `openFPGALoader` or `icestorm` provide frameworks for interpreting ROM contents. While the 8087’s microcode is proprietary, similar techniques can be applied to open‑source cores.  

## Key takeaways  

* The Intel 8087 introduced dedicated logarithm instructions that combined a CORDIC iteration with a rational polynomial, a design rooted in Henry Briggs’ 17th‑century log tables.  
* The chip’s microcode ROM holds 1,648 instructions that orchestrate a datapath composed of exponent/constant ROMs, a wide shifter, a versatile adder, and several registers.  
* Historical algorithms can survive for centuries in silicon, reminding us that modern numerical libraries often inherit the same mathematical foundations.  
* Understanding legacy floating‑point implementations aids both performance tuning and security analysis, especially when dealing with old binaries or emulated environments.  
* The reverse‑engineering workflow—physical die exposure, high‑resolution imaging, and functional mapping—remains a valuable skill set for anyone probing undocumented hardware.
