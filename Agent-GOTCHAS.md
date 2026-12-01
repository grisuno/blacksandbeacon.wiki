# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/cJSON.h) (score: 28.00, imported by 1 files)
- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/c2/server.py) (score: 27.30, imported by 11 files)
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/aes.h) (score: 22.10, imported by 1 files)
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/beacon_common.h) (score: 17.80, imported by 5 files)
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/cJSON.c) (score: 16.50)
- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/config_py.py) (score: 16.30, imported by 8 files)
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/bof/include/syscalls.h) (score: 15.90, imported by 6 files)
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacon.h) (score: 15.30, imported by 1 files)
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/cJSON.c) (score: 14.50)
- [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/config.h) (score: 14.10, imported by 6 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/config_py.py) -- 8 direct, 14 total dependents
- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/c2/server.py) -- 11 direct, 11 total dependents
- [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/config.h) -- 6 direct, 11 total dependents
- [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/bof/include/beacon_api.h) -- 6 direct, 6 total dependents
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/bof/include/syscalls.h) -- 6 direct, 6 total dependents
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/beacon_common.h) -- 5 direct, 5 total dependents
- [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.h) -- 3 direct, 3 total dependents
- [`include/aes_cfb.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.h) -- 3 direct, 3 total dependents
- [`c2/__init__.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/c2/__init__.py) -- 2 direct, 2 total dependents
- [`include/async_i_o_for_beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/async_i_o_for_beacon.h) -- 2 direct, 2 total dependents

## Hotspots (complexity + centrality)

- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/c2/server.py) -- complexity: 0.3, centrality: 1.0, combined: 0.7
- [`legacy/beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/beacon_p2p.c) -- complexity: 0.4, centrality: 0.7, combined: 0.6
- [`legacy/beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/beacon5.c) -- complexity: 0.4, centrality: 0.7, combined: 0.6
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/cJSON.c) -- complexity: 1.0, centrality: 0.2, combined: 0.5
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/cJSON.c) -- complexity: 1.0, centrality: 0.2, combined: 0.5
- [`legacy/beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/beacon6.c) -- complexity: 0.3, centrality: 0.7, combined: 0.5
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/beacon_common.c) -- complexity: 0.3, centrality: 0.7, combined: 0.5
- [`legacy/beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/beacon3.c) -- complexity: 0.2, centrality: 0.7, combined: 0.5
- [`legacy/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/gopher_beacon.c) -- complexity: 0.2, centrality: 0.6, combined: 0.4
- [`legacy/v1_gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/legacy/v1_gopher_beacon.c) -- complexity: 0.2, centrality: 0.6, combined: 0.4

## Dataflow Issues (INFERRED, review each lead)

- [`beacons/v1/beacon.c:78`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v1/beacon.c#L78) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v1/beacon.c:111`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v1/beacon.c#L111) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`beacons/v2/beacon.c:123`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v2/beacon.c#L123) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v2/beacon.c:156`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v2/beacon.c#L156) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`beacons/v3/beacon.c:116`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v3/beacon.c#L116) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v3/beacon.c:149`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/beacons/v3/beacon.c#L149) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`bof/desktop_vnc/bof.c:742`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/bof/desktop_vnc/bof.c#L742) `rfb_pointer_event` [DEAD_STORE] `x`: `x` assigned at line 742 but never read afterwards.
- [`bof/desktop_vnc/bof.c:744`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/bof/desktop_vnc/bof.c#L744) `rfb_pointer_event` [DEAD_STORE] `y`: `y` assigned at line 744 but never read afterwards.
- [`c2/server.py:995`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/c2/server.py#L995) `serve` [UNCHECKED_ALLOC] `sock`: Result of allocator stored in `sock` is never checked against NULL.
- [`cJSON.c:1676`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/cJSON.c#L1676) `print_array` [DEAD_STORE] `output_pointer`: `output_pointer` assigned at line 1676 but never read afterwards.
