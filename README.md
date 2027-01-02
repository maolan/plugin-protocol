# maolan-plugin-protocol

Shared protocol types for Maolan out-of-process plugin hosting.

This crate defines the low-level IPC primitives used by the Maolan DAW and
`maolan-plugin-host` to run CLAP, VST3, LV2, and AudioUnit plugins in separate
processes:

- **Shared-memory layout** (`shm`, `protocol`): fixed-offset audio buffers,
  parameter and MIDI ring buffers, transport state, request fields, and scratch
  space for state and metadata.
- **Lock-free ring buffers** (`ringbuf`): single-producer/single-consumer
  queues backed by atomic indices.
- **Cross-process events** (`events`): bidirectional wake-ups with timeouts
  between the DAW and the plugin host.

## Protocol

The current shared-memory protocol is **version 9**. Each plugin instance uses
a 4 MiB mapping with a fixed layout containing:

- Up to 32 audio channels across main and auxiliary/sidechain buses, with
  blocks of up to 4096 frames.
- Parameter-input and parameter-echo rings, including value, modulation, and
  gesture events.
- Up to 16 MIDI input ports and 16 MIDI output ports, each with its own ring.
- Transport position, tempo, time signature, and sample rate.
- GUI embedding state, including embedded/floating mode and the native parent
  window API.
- Plugin state, latency, resource-directory metadata, port counts, and
  format-specific parameter and note-name metadata in scratch space.
- Requests for state, GUI, resource, LV2, CLAP, and AudioUnit operations,
  including flushing queued CLAP parameter events without processing audio.

The header also has a per-block response counter. The DAW can poll this counter
instead of waiting for an event; when eventless responses are enabled, the host
omits the corresponding per-block completion event.

The DAW and `maolan-plugin-host` must use compatible protocol versions. Changes
to fixed offsets, shared data layouts, or request semantics require a protocol
version update and coordinated changes in both processes.

## Platform support

| Platform | Shared memory | Events |
|----------|---------------|--------|
| Linux | POSIX `shm_open` / `mmap` | `pipe(2)` + `poll(2)` |
| FreeBSD | POSIX `shm_open` / `mmap` | `pipe(2)` + `poll(2)` |
| OpenBSD | POSIX `shm_open` / `mmap` | `pipe(2)` + `poll(2)` |
| macOS | POSIX `shm_open` / `mmap` | `pipe(2)` + `poll(2)` |
| Windows | `CreateFileMappingW` / `MapViewOfFile` | Named auto-reset events |

On Windows, the host can also wait for DAW events while pumping its Win32
message queue.

## Development

```sh
cargo build
cargo test --all-targets
```
