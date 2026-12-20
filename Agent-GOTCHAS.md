# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/cJSON.h) (score: 28.00, imported by 1 files)
- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/c2/server.py) (score: 27.30, imported by 11 files)
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/aes.h) (score: 22.10, imported by 1 files)
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/beacon_common.h) (score: 18.30, imported by 5 files)
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/cJSON.c) (score: 16.50)
- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/config_py.py) (score: 16.30, imported by 8 files)
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/bof/include/syscalls.h) (score: 15.90, imported by 6 files)
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacon.h) (score: 15.30, imported by 1 files)
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/cJSON.c) (score: 14.50)
- [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/config.h) (score: 14.10, imported by 6 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/config_py.py) -- 8 direct, 14 total dependents
- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/c2/server.py) -- 11 direct, 11 total dependents
- [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/config.h) -- 6 direct, 11 total dependents
- [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/bof/include/beacon_api.h) -- 6 direct, 6 total dependents
- [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/bof/include/syscalls.h) -- 6 direct, 6 total dependents
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/beacon_common.h) -- 5 direct, 5 total dependents
- [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/aes.h) -- 3 direct, 3 total dependents
- [`include/aes_cfb.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/aes_cfb.h) -- 3 direct, 3 total dependents
- [`c2/__init__.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/c2/__init__.py) -- 2 direct, 2 total dependents
- [`include/async_i_o_for_beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/async_i_o_for_beacon.h) -- 2 direct, 2 total dependents

## Hotspots (complexity + centrality)

- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/c2/server.py) -- complexity: 0.3, centrality: 1.0, combined: 0.7
- [`legacy/beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/beacon_p2p.c) -- complexity: 0.4, centrality: 0.7, combined: 0.6
- [`legacy/beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/beacon5.c) -- complexity: 0.4, centrality: 0.7, combined: 0.6
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/cJSON.c) -- complexity: 1.0, centrality: 0.2, combined: 0.5
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/cJSON.c) -- complexity: 1.0, centrality: 0.2, combined: 0.5
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/include/beacon_common.c) -- complexity: 0.3, centrality: 0.7, combined: 0.5
- [`legacy/beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/beacon6.c) -- complexity: 0.3, centrality: 0.7, combined: 0.5
- [`legacy/beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/beacon3.c) -- complexity: 0.2, centrality: 0.7, combined: 0.5
- [`legacy/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/gopher_beacon.c) -- complexity: 0.2, centrality: 0.6, combined: 0.4
- [`legacy/v1_gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/legacy/v1_gopher_beacon.c) -- complexity: 0.2, centrality: 0.6, combined: 0.4

## Dataflow Issues (INFERRED, review each lead)

- [`beacons/v1/beacon.c:80`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v1/beacon.c#L80) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v1/beacon.c:113`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v1/beacon.c#L113) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`beacons/v2/beacon.c:125`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v2/beacon.c#L125) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v2/beacon.c:158`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v2/beacon.c#L158) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`beacons/v3/beacon.c:118`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v3/beacon.c#L118) `report_result` [UNCHECKED_ALLOC] `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [`beacons/v3/beacon.c:151`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/beacons/v3/beacon.c#L151) `execute_command` [UNCHECKED_ALLOC] `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [`bof/desktop_vnc/bof.c:742`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/bof/desktop_vnc/bof.c#L742) `rfb_pointer_event` [DEAD_STORE] `x`: `x` assigned at line 742 but never read afterwards.
- [`bof/desktop_vnc/bof.c:744`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/bof/desktop_vnc/bof.c#L744) `rfb_pointer_event` [DEAD_STORE] `y`: `y` assigned at line 744 but never read afterwards.
- [`c2/server.py:995`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/c2/server.py#L995) `serve` [UNCHECKED_ALLOC] `sock`: Result of allocator stored in `sock` is never checked against NULL.
- [`cJSON.c:1676`](https://github.com/grisuno/blacksandbeacon/blob/7f844d638f21ba8e309038a481dea9cba9313c41/cJSON.c#L1676) `print_array` [DEAD_STORE] `output_pointer`: `output_pointer` assigned at line 1676 but never read afterwards.
