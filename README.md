# File-Backed Key-Value Store

A C++20 command-line database backed by one append-only binary log. Each invocation rebuilds the in-memory index by replaying the file.

## See it run

These are real runs of the `kvstore` CLI on Linux, built with the commands below.

![Basic put, get, list, delete and stats commands, and the first record on disk](docs/images/basic-commands.png)

1. **Prefix listing:** `list user:` prints only keys that start with the prefix, as tab-separated key and value.
2. **Missing key:** a deleted key is reported as not found with exit status 3.
3. **Append-only log:** after three puts and one delete there are 2 live entries but 4 records in the file.
4. **Record format:** the first record starts with the `KVS1` magic, version, operation and lengths, then the CRC-32, key and value (see the [on-disk format](docs/on-disk-format.md)).

![A torn final write being ignored and repaired, then a damaged earlier record being reported as corruption](docs/images/crash-recovery.png)

1. **Simulated crash:** `truncate` cuts 4 bytes off the last record, as if the process died during the write.
2. **Torn tail detected:** replay ignores the incomplete record and reports its 29 bytes as a recoverable tail.
3. **Earlier data intact:** `language` still reads back, while the half-written `session` key is not visible.
4. **Tail repaired:** the next writer truncates the torn bytes before appending, so the tail is back to 0.
5. **Corruption:** flipping a byte inside the first record fails its checksum, and the CLI stops with a storage error instead of skipping it.

![Four writer processes updating the same file in parallel, then compaction shrinking the log](docs/images/parallel-writers-compaction.png)

1. **Parallel writers:** four processes made 500 puts through the exclusive lock, and all 500 records were kept.
2. **Compaction:** `compact` rewrites only the live entries to a temporary file and renames it over the database.
3. **After compaction:** one record per live key remains.
4. **Final values:** each worker's key holds its last write, 125.

To reproduce, build as shown below and run the commands at the top of each image from the repository root.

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
