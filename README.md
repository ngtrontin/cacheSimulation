# L1 Cache Simulator

A trace-driven simulator of a split L1 cache (instruction + data) backed by an inclusive L2, written in Python as a computer architecture course project.

The simulator tracks tags and line state only, not data. It reports hit/miss statistics, cache contents and the traffic sent to L2.

## Configuration

| | Instruction cache | Data cache |
|---|---|---|
| Sets | 16K (16,384) | 16K (16,384) |
| Associativity | 2-way | 4-way |
| Line size | 64 B | 64 B |
| Capacity | 2 MiB | 4 MiB |
| Replacement | LRU | LRU |

A 32-bit address is split as follows:

```
 31            20 19                      6 5          0
+----------------+-------------------------+------------+
|  Tag (12 bits) |     Set (14 bits)       | Byte (6)   |
+----------------+-------------------------+------------+
```

L2 is modeled only as a message sink, with no sets or ways of its own.

## Write policy

The data cache uses **write-allocate** with a **write-once** style scheme:

- **First write** to a line: write-through to L2. The line stays clean.
- **Later writes** to the same line: write-back. The line is marked dirty.
- **Eviction** of a dirty line: the line is written back to L2.

## Usage

Requires Python 3. There are no external dependencies.

```bash
python main.py <mode> <trace_file>
```

| Mode | Output |
|---|---|
| `0` | Statistics, plus cache contents when requested by the trace |
| `1` | Everything in mode 0, plus L2 messages |

### Trace format

One event per line: `<event> <hex address>`. The `0x` prefix is optional.

| Event | Meaning |
|---|---|
| `0` | Read data (D-cache) |
| `1` | Write data (D-cache) |
| `2` | Instruction fetch (I-cache) |
| `3` | Invalidate: L2 evicts a block, so remove it from both L1 caches |
| `8` | Reset caches and statistics |
| `9` | Print the contents of all valid lines |

Events `8` and `9` still need a placeholder address, such as `9 00000000`.

## Example

`test_cases/G6_spec_example.txt`:

```
2 408ed4
0 10019d94
2 408ed8
1 10019d88
2 408edc
9 00000000
```

```bash
python main.py 1 test_cases/G6_spec_example.txt
```

```
Read from L2 0x408ec0
Read from L2 0x10019d80
--- I-Cache contents ---
Set 0x023b Way 0 Tag 0x004 Dirty 0 LRU 0
--- D-Cache contents ---
Set 0x0676 Way 0 Tag 0x100 Dirty 0 LRU 0
--- I-Cache statistics ---
Cache reads  : 3
Cache writes : 0
Cache hits   : 2
Cache misses : 1
Hit ratio    : 0.6667
--- D-Cache statistics ---
Cache reads  : 1
Cache writes : 1
Cache hits   : 1
Cache misses : 1
Hit ratio    : 0.5000
```

In the contents listing, `LRU 0` is the least recently used line in its set.

## Test cases

| Files in `test_cases/` | What they exercise |
|---|---|
| `G1` | Address decoding and reads |
| `G2` | LRU replacement |
| `G3` | Write policy |
| `G4` | Invalidation (event 3) |
| `G5` | Reset and print |
| `G6`, `G7` | Specification example and a mixed program |
| `G8` | Accepted input formats |
| `E1` to `E4` | Invalid input: unknown event, missing address, bad hex, extra tokens |
| `R1`, `R2` | Longer randomized traces |

On invalid input the simulator prints an error, stops reading, and reports statistics up to that point.

## Project structure

```
main.py           Command line entry point and event dispatch
cache.py          Lookup, LRU, read, write, invalidate and printing
cache_line.py     State of one cache line
cache_status.py   Read, write, hit and miss counters
address_info.py   Address decoding into tag, set and byte
l2_cache.py       L2 message interface
read_trace.py     Trace file parser
```

## Simplifications

- No data storage, timing or latency model.
- A single core, with no coherence protocol between caches.
- The first write-through to L2 does not print a message.
- Invalidation drops the line without writing dirty data back.
