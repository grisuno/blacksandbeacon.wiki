# include: cJSON

*Community 0 | 11 files | cohesion 0.61*

## Definition

This community groups 11 file(s) rooted at `include` with dominant language c (cohesion 0.61). Central symbols: `AES256`, `AES_BLOCKLEN`, `AES_CBC_decrypt_buffer`, `AES_CBC_encrypt_buffer`, `AES_CTR_xcrypt_buffer`, `AES_ECB_decrypt`, `AES_ECB_encrypt`, `AES_KEYLEN`. Core file: [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c) (125 symbols). Documented purpose: tiny-AES-c (https://github.com/kokke/tiny-AES-c).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`beacons/v1/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c) | c | utility | 4 | no |
| [`beacons/v2/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c) | c | utility | 11 | no |
| [`beacons/v3/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c) | c | utility | 7 | no |
| [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c) | c | utility | 125 | no |
| [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.h) | h | utility | 37 | no |
| [`include/aes.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/aes.c) | c | utility | 43 | yes |
| [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/aes.h) | h | utility | 21 | yes |
| [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c) | c | utility | 27 | no |
| [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.h) | h | utility | 57 | no |
| [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.c) | c | utility | 125 | no |
| [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.h) | h | utility | 37 | no |

## Key Symbols

- `_GNU_SOURCE` (macro, [`beacons/v1/beacon.c:13`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L13)) `#define _GNU_SOURCE`
- `report_result` (function, [`beacons/v1/beacon.c:24`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L24)) `static void report_result(const bsb_config_t *cfg,                            co`
- `execute_command` (function, [`beacons/v1/beacon.c:91`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L91)) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function, [`beacons/v1/beacon.c:140`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L140)) `int main(void)`
- `_GNU_SOURCE` (macro, [`beacons/v2/beacon.c:12`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L12)) `#define _GNU_SOURCE`
- `MAX_PEERS` (macro, [`beacons/v2/beacon.c:27`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L27)) `#define MAX_PEERS`
- `DISCOVERY_PORT` (macro, [`beacons/v2/beacon.c:28`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L28)) `#define DISCOVERY_PORT`
- `DISCOVERY_INTERVAL` (macro, [`beacons/v2/beacon.c:29`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L29)) `#define DISCOVERY_INTERVAL`
- `MAX_TTL` (macro, [`beacons/v2/beacon.c:30`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L30)) `#define MAX_TTL`
- `MESH_MSG_SIZE` (macro, [`beacons/v2/beacon.c:31`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L31)) `#define MESH_MSG_SIZE`
- `peer_t` (struct, [`beacons/v2/beacon.c:33`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L33))
- `mesh_msg_t` (struct, [`beacons/v2/beacon.c:40`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L40))
- `report_result` (function, [`beacons/v2/beacon.c:66`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L66)) `static void report_result(const bsb_config_t *cfg,                            co`
- `execute_command` (function, [`beacons/v2/beacon.c:139`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L139)) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function, [`beacons/v2/beacon.c:188`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L188)) `int main(void)`
- `infrastructure` (function, [`beacons/v3/beacon.c:8`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L8)) `*  * All shared infrastructure (HTTP client, crypto, BOF loader)  * lives in bea`
- `_GNU_SOURCE` (macro, [`beacons/v3/beacon.c:12`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L12)) `#define _GNU_SOURCE`
- `compute_primes` (function, [`beacons/v3/beacon.c:36`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L36)) `static int compute_primes(int count)`
- `evasive_sleep` (function, [`beacons/v3/beacon.c:46`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L46)) `static void evasive_sleep(int seconds)`
- `report_result` (function, [`beacons/v3/beacon.c:52`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L52)) `static void report_result(const bsb_config_t *cfg,                            co`
- `execute_command` (function, [`beacons/v3/beacon.c:125`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L125)) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function, [`beacons/v3/beacon.c:174`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L174)) `int main(void)`
- `_CRT_SECURE_NO_DEPRECATE` (macro, [`cJSON.c:28`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L28)) `#define _CRT_SECURE_NO_DEPRECATE`
- `true` (macro, [`cJSON.c:65`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L65)) `#define true`
- `false` (macro, [`cJSON.c:70`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L70)) `#define false`
- `isinf` (macro, [`cJSON.c:74`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L74)) `#define isinf(d)`
- `isnan` (macro, [`cJSON.c:77`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L77)) `#define isnan(d)`
- `NAN` (macro, [`cJSON.c:82`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L82)) `#define NAN`
- `NAN` (macro, [`cJSON.c:84`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L84)) `#define NAN`
- `error` (struct, [`cJSON.c:88`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L88))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 9
- Cross-boundary resolved imports (EXTRACTED): 6

## Connections

- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: beacon3.c imports cJSON.h.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: include/beacon_common.h imports include/config.h.
- [INFERRED] shares_context community 0 <-> 2 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (include: cJSON) and community 2 (bof/include).
- [INFERRED] shares_context community 0 <-> 5 (strength 0.5): Inferred shared context (language c) with no import path between community 0 (include: cJSON) and community 5 (include: aes_cfb).
- [INFERRED] shares_context community 0 <-> 6 (strength 0.5): Inferred shared context (layer utility) with no import path between community 0 (include: cJSON) and community 6 (orphans).

## Risks

- [dataflow UNCHECKED_ALLOC] [`beacons/v1/beacon.c:66`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L66) `report_result` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacons/v1/beacon.c:96`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c#L96) `execute_command` `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacons/v2/beacon.c:108`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L108) `report_result` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacons/v2/beacon.c:144`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c#L144) `execute_command` `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacons/v3/beacon.c:94`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L94) `report_result` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacons/v3/beacon.c:130`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c#L130) `execute_command` `payload`: Result of allocator stored in `payload` is never checked against NULL.
- [dataflow DEAD_STORE] [`cJSON.c:1654`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L1654) `print_array` `output_pointer`: `output_pointer` assigned at line 1654 but never read afterwards.
- [dataflow DEAD_STORE] [`cJSON.c:1887`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c#L1887) `print_object` `output_pointer`: `output_pointer` assigned at line 1887 but never read afterwards.
- [dataflow UNCHECKED_ALLOC] [`include/beacon_common.c:300`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c#L300) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`include/beacon_common.c:418`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c#L418) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.

## Open Questions

- Why do 9 file(s) lack file-level docs (e.g. [`beacons/v1/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c))? What purpose do they serve?
- What would break if the most connected file in include: cJSON changed?
- Should include: cJSON be split, given cohesion 0.61?

## Sources

- [`beacons/v1/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/beacon.c)
- [`beacons/v2/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v2/beacon.c)
- [`beacons/v3/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v3/beacon.c)
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.c)
- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/cJSON.h)
- [`include/aes.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/aes.c)
- [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/aes.h)
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.c)
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/beacon_common.h)
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.c)
- [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/include/cJSON.h)
