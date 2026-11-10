# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.h) (score: 27.70, imported by 6 files)
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.h) (score: 20.10, imported by 6 files)
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.c) (score: 16.50)
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.h) (score: 15.70, imported by 4 files)
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon.h) (score: 15.30, imported by 6 files)
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c) (score: 14.50)
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof/include/syscalls.h) (score: 13.80, imported by 5 files)
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c) (score: 12.70)
- [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof/include/beacon_api.h) (score: 11.40, imported by 5 files)
- [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon_p2p.c) (score: 10.90)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/config.h) -- 3 direct, 7 total dependents
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.h) -- 6 direct, 6 total dependents
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon.h) -- 6 direct, 6 total dependents
- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.h) -- 6 direct, 6 total dependents
- [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof/include/beacon_api.h) -- 5 direct, 5 total dependents
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof/include/syscalls.h) -- 5 direct, 5 total dependents
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.h) -- 4 direct, 4 total dependents
- [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/aes.h) -- 2 direct, 2 total dependents
- [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.h) -- 2 direct, 2 total dependents
- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/config_py.py) -- 1 direct, 2 total dependents

## Hotspots (complexity + centrality)

- [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c) -- complexity: 0.4, centrality: 1.0, combined: 0.7
- [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon_p2p.c) -- complexity: 0.4, centrality: 1.0, combined: 0.7
- [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c) -- complexity: 0.3, centrality: 1.0, combined: 0.7
- [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c) -- complexity: 0.2, centrality: 0.9, combined: 0.7
- [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/gopher_beacon.c) -- complexity: 0.2, centrality: 0.9, combined: 0.6
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c) -- complexity: 1.0, centrality: 0.3, combined: 0.6
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.c) -- complexity: 1.0, centrality: 0.3, combined: 0.6
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c) -- complexity: 0.2, centrality: 0.8, combined: 0.6
- [`beacons/v1/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/gopher_beacon.c) -- complexity: 0.2, centrality: 0.8, combined: 0.5
- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.h) -- complexity: 0.3, centrality: 0.6, combined: 0.5

## Dataflow Issues (INFERRED, review each lead)

- [`beacon3.c:416`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L416) `base64_encode` [UNCHECKED_ALLOC] `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [`beacon3.c:450`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L450) `aes256_cfb_encrypt` [UNCHECKED_ALLOC] `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [`beacon3.c:478`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L478) `aes256_cfb_decrypt` [UNCHECKED_ALLOC] `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [`beacon3.c:925`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L925) `get_local_ips` [UNCHECKED_ALLOC] `result`: Result of allocator stored in `result` is never checked against NULL.
- [`beacon3.c:1163`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L1163) `main` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacon5.c:458`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L458) `base64_encode` [UNCHECKED_ALLOC] `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [`beacon5.c:492`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L492) `aes256_cfb_encrypt` [UNCHECKED_ALLOC] `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [`beacon5.c:520`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L520) `aes256_cfb_decrypt` [UNCHECKED_ALLOC] `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [`beacon5.c:967`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L967) `get_local_ips` [UNCHECKED_ALLOC] `result`: Result of allocator stored in `result` is never checked against NULL.
- [`beacon5.c:1215`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L1215) `mesh_discovery_thread` [DEAD_STORE] `ip_tok`: `ip_tok` assigned at line 1215 but never read afterwards.
