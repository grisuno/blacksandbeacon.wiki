# root

*Community 0 | 20 files | cohesion 0.89*

## Definition

This community groups 20 file(s) rooted at `root` with dominant language c (cohesion 0.89). Central symbols: `AES256`, `AES_BLOCKLEN`, `AES_CBC_decrypt_buffer`, `AES_CBC_encrypt_buffer`, `AES_CTR_xcrypt_buffer`, `AES_ECB_decrypt`, `AES_ECB_encrypt`, `AES_KEYLEN`. Core file: [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c) (125 symbols). Documented purpose: tiny-AES-c (https://github.com/kokke/tiny-AES-c).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`aes.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c) | c | utility | 43 | yes |
| [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h) | h | utility | 21 | yes |
| [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h) | h | utility | 13 | yes |
| [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c) | c | utility | 28 | no |
| [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c) | c | utility | 44 | no |
| [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c) | c | utility | 32 | no |
| [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c) | c | utility | 49 | no |
| [`beacons/v1/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/beacon.c) | c | utility | 4 | no |
| [`beacons/v1/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c) | c | utility | 28 | no |
| [`beacons/v2/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v2/beacon.c) | c | utility | 11 | no |
| [`beacons/v3/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c) | c | utility | 7 | no |
| [`bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof.c) | c | utility | 1 | yes |
| [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c) | c | utility | 125 | no |
| [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h) | h | utility | 40 | no |
| [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/gopher_beacon.c) | c | utility | 28 | no |
| [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.c) | c | utility | 33 | no |
| [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.h) | h | utility | 58 | no |
| [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/cJSON.c) | c | utility | 125 | no |
| [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/cJSON.h) | h | utility | 40 | no |
| [`tests/test_iv_generation_c.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_iv_generation_c.c) | c | testing | 7 | no |

## Key Symbols

- `Nb` (macro, [`aes.c:5`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L5)) `#define Nb`
- `KEYLEN_256` (macro, [`aes.c:7`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L7)) `#define KEYLEN_256`
- `RKLENGTH` (macro, [`aes.c:8`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L8)) `#define RKLENGTH`
- `BLOCKLEN` (macro, [`aes.c:9`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L9)) `#define BLOCKLEN`
- `getSBoxValue` (function, [`aes.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L11)) `static uint8_t getSBoxValue(uint8_t num)`
- `getSBoxInvert` (function, [`aes.c:35`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L35)) `static uint8_t getSBoxInvert(uint8_t num)`
- `Td0` (function, [`aes.c:59`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L59)) `static uint8_t Td0(int x)`
- `Td1` (function, [`aes.c:63`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L63)) `static uint8_t Td1(int x)`
- `Td2` (function, [`aes.c:67`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L67)) `static uint8_t Td2(int x)`
- `Td3` (function, [`aes.c:71`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L71)) `static uint8_t Td3(int x)`
- `Td4` (function, [`aes.c:75`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L75)) `static uint8_t Td4(int x)`
- `Nb` (macro, [`aes.c:84`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L84)) `#define Nb`
- `Nk` (macro, [`aes.c:87`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L87)) `#define Nk`
- `Nr` (macro, [`aes.c:88`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L88)) `#define Nr`
- `Nk` (macro, [`aes.c:90`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L90)) `#define Nk`
- `Nr` (macro, [`aes.c:91`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L91)) `#define Nr`
- `Nk` (macro, [`aes.c:93`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L93)) `#define Nk`
- `Nr` (macro, [`aes.c:94`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L94)) `#define Nr`
- `MULTIPLY_AS_A_FUNCTION` (macro, [`aes.c:101`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L101)) `#define MULTIPLY_AS_A_FUNCTION`
- `getSBoxValue` (macro, [`aes.c:177`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L177)) `#define getSBoxValue(num)`
- `KeyExpansion` (function, [`aes.c:181`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L181)) `static void KeyExpansion(uint8_t *RoundKey, const uint8_t *Key)` - This function produces Nb(Nr+1) round keys. The round keys are used in each round to decrypt the sta
- `AES_init_ctx` (function, [`aes.c:254`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L254)) `void AES_init_ctx(struct AES_ctx *ctx, const uint8_t *key)`
- `AES_init_ctx_iv` (function, [`aes.c:259`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L259)) `void AES_init_ctx_iv(struct AES_ctx *ctx, const uint8_t *key, const uint8_t *iv)` - if (defined(CBC) && (CBC == 1)) \|\| (defined(CTR) && (CTR == 1))
- `AES_ctx_set_iv` (function, [`aes.c:264`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L264)) `void AES_ctx_set_iv(struct AES_ctx *ctx, const uint8_t *iv)`
- `AddRoundKey` (function, [`aes.c:272`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L272)) `static void AddRoundKey(uint8_t round, state_t *state, const uint8_t *RoundKey)` - This function adds the round key to state. The round key is added to the state by an XOR function.
- `SubBytes` (function, [`aes.c:286`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L286)) `static void SubBytes(state_t *state)` - The SubBytes Function Substitutes the values in the state matrix with values in an S-box.
- `ShiftRows` (function, [`aes.c:301`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L301)) `static void ShiftRows(state_t *state)` - The ShiftRows() function shifts the rows in the state to the left. Each row is shifted with differen
- `xtime` (function, [`aes.c:329`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L329)) `static uint8_t xtime(uint8_t x)`
- `MixColumns` (function, [`aes.c:335`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L335)) `static void MixColumns(state_t *state)` - MixColumns function mixes the columns of the state matrix
- `Multiply` (function, [`aes.c:363`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L363)) `static uint8_t Multiply(uint8_t x, uint8_t y)` - Multiply is used to multiply numbers in the field GF(2^8) Note: The last call to xtime() is unneeded

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 25
- Cross-boundary resolved imports (EXTRACTED): 2

## Connections

- [EXTRACTED] depends_on community 0 <-> 3 (strength 0.9): Extracted import edge crosses communities: include/beacon_common.c imports include/aes.h.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: include/beacon_common.h imports include/config.h.
- [INFERRED] shares_context community 0 <-> 2 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (root) and community 2 (bof/include).
- [INFERRED] shares_context community 0 <-> 5 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (root) and community 5 (mutants/src: async_i_o_for_beacon).
- [INFERRED] shares_context community 0 <-> 6 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (root) and community 6 (mutants/src: beacon_common.c_extraction).
- [INFERRED] shares_context community 0 <-> 7 (strength 0.5): Inferred shared context (language c) with no import path between community 0 (root) and community 7 (mutants/src: beacon_heartbeat___health_endpoint).
- [INFERRED] shares_context community 0 <-> 8 (strength 0.5): Inferred shared context (language c) with no import path between community 0 (root) and community 8 (mutants/src: bof_api_versioning).
- [INFERRED] shares_context community 0 <-> 9 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (root) and community 9 (mutants/src: bof_path_traversal_hardening).
- [INFERRED] shares_context community 0 <-> 10 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (root) and community 10 (mutants/src: bof_streaming_(large_outputs)).
- [INFERRED] shares_context community 0 <-> 11 (strength 0.5): Inferred shared context (language c) with no import path between community 0 (root) and community 11 (mutants/src: c2_rest_api).

## Risks

- [dataflow UNCHECKED_ALLOC] [`beacon3.c:447`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L447) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:485`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L485) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:519`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L519) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:1099`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1099) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:1373`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1373) `main` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:490`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L490) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:528`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L528) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:562`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L562) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:1142`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1142) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.
- [dataflow DEAD_STORE] [`beacon5.c:1420`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1420) `mesh_discovery_thread` `ip_tok`: `ip_tok` assigned at line 1420 but never read afterwards.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:1927`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1927) `main` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:517`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L517) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:555`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L555) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:589`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L589) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:1169`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L1169) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.

## Open Questions

- Why do 16 file(s) lack file-level docs (e.g. [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c))? What purpose do they serve?
- What would break if the most connected file in root changed?
- Should root be split, given cohesion 0.89?

## Sources

- [`aes.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c)
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h)
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h)
- [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c)
- [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c)
- [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c)
- [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c)
- [`beacons/v1/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/beacon.c)
- [`beacons/v1/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c)
- [`beacons/v2/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v2/beacon.c)
- [`beacons/v3/beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c)
- [`bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof.c)
- [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c)
- [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/gopher_beacon.c)
- [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.c)
- [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.h)
- [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/cJSON.c)
- [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/cJSON.h)
- [`tests/test_iv_generation_c.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_iv_generation_c.c)
