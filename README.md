# NetPulse

A multi-threaded, high-throughput Deep Packet Inspection (DPI) engine built in C++17. NetPulse decodes multi-layer network frames (L2–L7), performs real-time TLS Server Name Indication (SNI) extraction and enforces flow-aware filtering policies across concurrent packet-processing pipelines.

It can:

- Parse Ethernet, IP, TCP, and UDP packets.
- Detect HTTP hosts and TLS SNI domains.
- Identify apps such as YouTube, Facebook, Google, and DNS.
- Block traffic by IP, app, or domain.
- Save allowed packets to a new PCAP file.
- Process packets using simple or multithreaded code.

## Build and Run

```bash
cmake -S . -B build
cmake --build build
./build/dpi_engine data/input/test_dpi.pcap data/output/output.pcap
```

Generate test data with:

```bash
python3 tests/generate_test_pcap.py
```

## Project Layout

```text
include/       Header files
src/           C++ source files
docs/          Detailed documentation
tests/         Test scripts
data/input/    Input PCAP files
data/output/   Generated output files
build/         Build files and executable
```

 ### want the deets?? Check the [detailed documentation](docs/architecture-and-internals.md).

 ### PS: only to be used with PCAP files you are allowed to inspect. I suggest installing Wireshark to actually inspect your test files in real time.
