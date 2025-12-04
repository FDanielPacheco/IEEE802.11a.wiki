GNU Radio is an open-source software framework used for building 
Software-Defined Radio (SDR) systems. It allows engineers to move 
the signal processing from specialized hardware chips, built with
Register Transfer Level (RTL), into highly customizable software 
written in C++ and Python on user space within Linux.

## GNU Radio Software Layers

Architected into three distinct layers, creating a clean separation 
between high-level logic and low-level Digital Signal Processing (DSP).

### Graphical Layer: GNU Radio Companion (GRC)

GRC is the visual programming interface that sits on top of the 
entire framework. It's a drag-and-drop tool that lets you connect
DSP blocks graphically to form a signal-processing pipeline (the flowgraph).
It can be used for prototyping, debugging, and demonstrating concepts 
without writing code, allowing quick modification of parameters.

GRC does not execute DSP itself. It acts solely as an editor, automatically
generating the underlying Python code necessary to instantiate and 
connect the blocks.

### Python Layer: Flowgraph-Level Logic

The majority of GNU Radio applications are executed through Python 
because it provides the bridge that binds the high-performance C++ 
blocks together.
Used to assemble blocks into a flowgraph, instantiate the C++ kernel 
objects, and configure their parameters (like filter coefficients or FFT size).
High-level system logic, user interfaces, parameter sweeping, and data 
visualization tools are typically written and controlled here.

### C++ Layer: Core DSP Blocks

This is where the demanding work of signal processing is handled. 
Performance is the critical priority here.
Code is written in C++ and compiled to machine code, allowing faster 
processing, it supports directly utilizing optimizations such as 
Single Instruction, Multiple Data (SIMD) instructions that allow 
multiple data operation on a single instruction and efficient memory 
access and handling with smart pointers using the Boost API.

Each processing element (e.g., an adder, a multiplier, an FFT) is 
implemented as a C++ class, consisting of:
- .h header declaring the public interface.
- .cc implementation file containing the DSP logic.
- factory function (make()) that Python calls to create an instance of the block.

### GNU Radio Naming Conventions

GNU Radio follows strict naming rules to maintain consistency, which helps engineers
quickly predict the function and data types of any block or variable.

Identifier Style:
- Underscores: Words are separated by underscores (_) (e.g., gr_vector_int).
- Fundamental Types: All GNU Radio-specific data types start with gr_ (e.g., gr_complex, gr_float).
- Class Members: Private class variables typically begin with d_ (e.g., d_min_stream).

Block Names Encode I/O Types:

| Suffix | Meaning | Example |
| --- | --- | --- |
| _f  |	Float (32-bit)          | add_ff (float input, float output)    |
| _c  |	Complex (complex float) | multiply_cc (complex in, complex out) |
| _i  |	Integer (32-bit)        | vector_source_i (integer output)      |
| _s  |	Short (16-bit integer)  | stream_to_vector_s                    |

Example: A block named ofdm_cyclic_prefixer_cc immediately tells you it's 
the OFDM Cyclic Prefixer, and it takes and produces complex data.

## Block Structure and the Scheduler

GNU Radio uses an data-driven engine known as the scheduler to move samples between blocks.
The system uses a pull-based model, downstream blocks (those closer to the output/sink) 
request samples, and this request propagates upstream to prompt blocks to produce new data.

### Block Signature

Every block must declare its input signature and output signature during instantiation. 
This defines, the number of input and output ports. The data type used by each port 
(e.g., a block might have two float inputs and one complex output).

### The general_work() Function

This is the core function of any C++ block, executed by the scheduler to perform DSP on 
the streaming data.

| Argument |	Meaning	Role in DSP |
| --- | --- |
| noutput_items  | Number of output samples the scheduler expects. Sets the production goal. |
| ninput_items[] | Array of available input samples per port. Tells the block how much it can read. |
| input_items[]  | Pointers to the input buffers. Data is read from these buffers. |
| output_items[] | Pointers to the output buffers. Processed data is written here. |

The function must return the number of output items produced and call consume() or 
consume_each() to inform the scheduler how many input samples were actually used.

### The forecast() Function

Before calling general_work(), the scheduler calls a block's forecast() function to solve 
the dependency problem. Its purpose is calculating how many input items are needed to 
fulfill a request for N output items.

Example: A decimator (which downsamples by 2) would forecast that it needs 2×N input 
samples to produce N output samples.

This is essential for components like resamplers, filters, and OFDM blocks that change
the number of samples in the stream.

### Specialized Block Types

To simplify development, GNU Radio provides specialized base classes for common, 
well-defined DSP patterns. Instead of implementing the full general_work() and forecast(), 
a simpler work() function can be used, overriding general_work().

| Block Type |	Properties | Typical Use Cases |
| ---- | ---- | ---- |
| gr::sync_block | 1 input → 1 output | Always produces/consumes equal items (ratio 1:1). Implements work() instead of general_work().	Basic math operations (add, multiply), modulators, fast kernels. |
| gr::sync_decimator | Decimation. ninput_items = noutput_items × decimation rate. | Downsampling filters, FFT/IFFT blocks in a receiver chain. |
gr::sync_interpolator |	Interpolation. noutput_items = ninput_items × interpolation rate. | Upsampling filters, pulse shaping filters for transmitters. |


## Vector-Optimized Library of Kernels

Is a library of essential DSP functions written in C and optimized for different 
CPU architectures. VOLK automatically detects the capabilities of the host 
CPU (e.g., SSE, AVX on Intel/AMD, NEON on ARM) and selects the fastest version 
of the function available for SIMD instructions.

It provides significant speed boosts for computationally intensive vector operations 
like dot products, inverse square roots, and complex arithmetic. It is used internally 
by many high-performance blocks, including OFDM modulation/demodulation components, 
FIR filters, and FFT pre/post-processing routines.

## Message Passing and Metadata

While continuous signal streams are fundamental, current protocols require out-of-band, 
non-stream information—or metadata—to manage packet boundaries, timing, and control decisions.

### Stream Tags

Stream tags are the primary mechanism for attaching metadata directly to a specific sample
index within the data stream. Enabling precise, sample-aligned timing, allowing blocks to 
know the exact sample where a significant event (like a packet start) occurred.

A tag consists of an offset (the sample index), a key (e.g., packet_len), and a value (e.g., 1500).

### Message Passing

Message passing provides an asynchronous, event-based communication system between blocks, 
independent of the sample stream. Messages carry PMT (Polymorphic Type) objects, which can 
hold arbitrary data structures (strings, vectors, dictionaries, or even entire decoded packets).

Communication occurs over separate message ports, not the streaming ports, and is not bound to 
the sample rate, happening asynchronously.

Consider the example of, a PHY layer block sends a message (crc_ok: true) to a MAC layer 
block, which then decides to send an ACK response message back to the PHY.
Another example, passing a complex channel estimate vector or an estimated CFO value to a 
subsequent correction block.

## References

[1] Tanguy Risset, "Introduction to GNU Radio MAC-TC." Accessed: Dec. 4, 2025. [Online]. Available: https://gnuradio-fr-18.sciencesconf.org/data/pages/gnuRadioArchitecture.pdf

[2] GNU Radio, Accessed: Dec. 4, 2025. [Online]. Available: https://wiki.gnuradio.org/index.php/Tutorials