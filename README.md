# File-Backed Key-Value Store

A C++20 command-line database backed by one append-only binary log. Each invocation rebuilds the in-memory index by replaying the file.

## Build and run

Use CMake 3.20+, a C++20 compiler, and a POSIX system such as Linux or macOS.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure

./build/kvstore --db demo.db put language cpp
./build/kvstore --db demo.db get language
./build/kvstore --db demo.db list
./build/kvstore --db demo.db compact
```

The CLI also supports `delete KEY`, `list PREFIX`, and `stats`. The default database is `kvstore.db`.

## Storage and recovery

Writes append CRC-32-protected records and flush them before reporting success. Replay ignores an incomplete or checksum-damaged final record, which the next writer truncates. Damage earlier in the file is reported as corruption. See the [binary record format](docs/on-disk-format.md).

Readers take a shared lock on a sidecar file. Writers and compaction take an exclusive lock. Keeping the lock separate lets compaction flush and atomically rename a temporary database while retaining the same lock across the replacement.
