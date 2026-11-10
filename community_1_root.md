# root

*Community 1 | 10 files | cohesion 0.64*

## Definition

This community groups 10 file(s) rooted at `root` with dominant language c (cohesion 0.64). Central symbols: `AES256`, `AES_BLOCKLEN`, `AES_CBC_decrypt_buffer`, `AES_CBC_encrypt_buffer`, `AES_CTR_xcrypt_buffer`, `AES_ECB_decrypt`, `AES_ECB_encrypt`, `AES_KEYLEN`. Core file: [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon_p2p.c) (49 symbols). Documented purpose: tiny-AES-c (https://github.com/kokke/tiny-AES-c).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`aes.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c) | c | utility | 43 | yes |
| [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.h) | h | utility | 21 | yes |
| [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon.h) | h | utility | 13 | yes |
| [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c) | c | utility | 28 | no |
| [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c) | c | utility | 44 | no |
| [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c) | c | utility | 32 | no |
| [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon_p2p.c) | c | utility | 49 | no |
| [`beacons/v1/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/gopher_beacon.c) | c | utility | 28 | no |
| [`bof.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof.c) | c | utility | 1 | yes |
| [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/gopher_beacon.c) | c | utility | 28 | no |

## Key Symbols

- `Nb` (macro, [`aes.c:5`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L5)) `#define Nb`
- `KEYLEN_256` (macro, [`aes.c:9`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L9)) `#define KEYLEN_256`
- `RKLENGTH` (macro, [`aes.c:10`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L10)) `#define RKLENGTH`
- `BLOCKLEN` (macro, [`aes.c:11`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L11)) `#define BLOCKLEN`
- `getSBoxValue` (function, [`aes.c:13`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L13)) `static uint8_t getSBoxValue(uint8_t num)`
- `getSBoxInvert` (function, [`aes.c:35`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L35)) `static uint8_t getSBoxInvert(uint8_t num)`
- `Td0` (function, [`aes.c:57`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L57)) `static uint8_t Td0(int x)`
- `Td1` (function, [`aes.c:58`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L58)) `static uint8_t Td1(int x)`
- `Td2` (function, [`aes.c:59`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L59)) `static uint8_t Td2(int x)`
- `Td3` (function, [`aes.c:60`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L60)) `static uint8_t Td3(int x)`
- `Td4` (function, [`aes.c:61`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L61)) `static uint8_t Td4(int x)`
- `Nb` (macro, [`aes.c:67`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L67)) `#define Nb`
- `Nk` (macro, [`aes.c:70`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L70)) `#define Nk`
- `Nr` (macro, [`aes.c:71`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L71)) `#define Nr`
- `Nk` (macro, [`aes.c:73`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L73)) `#define Nk`
- `Nr` (macro, [`aes.c:74`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L74)) `#define Nr`
- `Nk` (macro, [`aes.c:76`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L76)) `#define Nk`
- `Nr` (macro, [`aes.c:77`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L77)) `#define Nr`
- `MULTIPLY_AS_A_FUNCTION` (macro, [`aes.c:84`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L84)) `#define MULTIPLY_AS_A_FUNCTION`
- `getSBoxValue` (macro, [`aes.c:163`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L163)) `#define getSBoxValue(num)`
- `KeyExpansion` (function, [`aes.c:166`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L166)) `static void KeyExpansion(uint8_t* RoundKey, const uint8_t* Key)` - This function produces Nb(Nr+1) round keys. The round keys are used in each round to decrypt the sta
- `AES_init_ctx` (function, [`aes.c:239`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L239)) `void AES_init_ctx(struct AES_ctx* ctx, const uint8_t* key)`
- `AES_init_ctx_iv` (function, [`aes.c:244`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L244)) `void AES_init_ctx_iv(struct AES_ctx* ctx, const uint8_t* key, const uint8_t* iv)` - if (defined(CBC) && (CBC == 1)) \|\| (defined(CTR) && (CTR == 1))
- `AES_ctx_set_iv` (function, [`aes.c:249`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L249)) `void AES_ctx_set_iv(struct AES_ctx* ctx, const uint8_t* iv)`
- `AddRoundKey` (function, [`aes.c:257`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L257)) `static void AddRoundKey(uint8_t round, state_t* state, const uint8_t* RoundKey)` - This function adds the round key to state. The round key is added to the state by an XOR function.
- `SubBytes` (function, [`aes.c:271`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L271)) `static void SubBytes(state_t* state)` - The SubBytes Function Substitutes the values in the state matrix with values in an S-box.
- `ShiftRows` (function, [`aes.c:286`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L286)) `static void ShiftRows(state_t* state)` - The ShiftRows() function shifts the rows in the state to the left. Each row is shifted with differen
- `xtime` (function, [`aes.c:314`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L314)) `static uint8_t xtime(uint8_t x)`
- `MixColumns` (function, [`aes.c:320`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L320)) `static void MixColumns(state_t* state)` - MixColumns function mixes the columns of the state matrix
- `Multiply` (function, [`aes.c:340`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c#L340)) `static uint8_t Multiply(uint8_t x, uint8_t y)` - Multiply is used to multiply numbers in the field GF(2^8) Note: The last call to xtime() is unneeded

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 12
- Cross-boundary resolved imports (EXTRACTED): 5

## Connections

- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: beacon3.c imports cJSON.h.
- [INFERRED] shares_context community 1 <-> 2 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 1 (root) and community 2 (bof/include).
- [INFERRED] shares_context community 1 <-> 5 (strength 0.5): Inferred shared context (language c) with no import path between community 1 (root) and community 5 (include: aes_cfb).
- [INFERRED] shares_context community 1 <-> 6 (strength 0.5): Inferred shared context (layer utility) with no import path between community 1 (root) and community 6 (orphans).
- [INFERRED] bridges community 1 <-> 4 (strength 0.4): Inferred cross-community bridge: bof.c reaches include/config.c in 7 hops.
- [INFERRED] bridges community 1 <-> 4 (strength 0.4): Inferred cross-community bridge: bof.c reaches tests/config_harness.c in 7 hops.
- [INFERRED] bridges community 1 <-> 4 (strength 0.4): Inferred cross-community bridge: beacon.h reaches include/config.c in 6 hops.
- [INFERRED] bridges community 1 <-> 4 (strength 0.4): Inferred cross-community bridge: beacon.h reaches tests/config_harness.c in 6 hops.
- [INFERRED] bridges community 1 <-> 4 (strength 0.4): Inferred cross-community bridge: bof.c reaches include/config.h in 6 hops.

## Risks

- [dataflow UNCHECKED_ALLOC] [`beacon3.c:416`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L416) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:450`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L450) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:478`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L478) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:925`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L925) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon3.c:1163`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c#L1163) `main` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:458`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L458) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:492`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L492) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:520`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L520) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:967`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L967) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.
- [dataflow DEAD_STORE] [`beacon5.c:1215`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L1215) `mesh_discovery_thread` `ip_tok`: `ip_tok` assigned at line 1215 but never read afterwards.
- [dataflow UNCHECKED_ALLOC] [`beacon5.c:1632`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c#L1632) `main` `full_enc`: Result of allocator stored in `full_enc` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:478`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c#L478) `base64_encode` `buf`: Result of allocator stored in `buf` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:512`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c#L512) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:540`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c#L540) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`beacon6.c:987`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c#L987) `get_local_ips` `result`: Result of allocator stored in `result` is never checked against NULL.

## Open Questions

- Why do 6 file(s) lack file-level docs (e.g. [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c))? What purpose do they serve?
- What would break if the most connected file in root changed?
- Should root be split, given cohesion 0.64?

## Sources

- [`aes.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.c)
- [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/aes.h)
- [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon.h)
- [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon3.c)
- [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon5.c)
- [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon6.c)
- [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacon_p2p.c)
- [`beacons/v1/gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/beacons/v1/gopher_beacon.c)
- [`bof.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/bof.c)
- [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/2e53f8059ea9925bca12dcec0428e082fa88034d/gopher_beacon.c)
