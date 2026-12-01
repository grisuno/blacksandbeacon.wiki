# include: aes

*Community 3 | 6 files | cohesion 0.62*

## Definition

This community groups 6 file(s) rooted at `include` with dominant language c (cohesion 0.62). Central symbols: `AES256`, `AES_BLOCKLEN`, `AES_CBC_decrypt_buffer`, `AES_CBC_encrypt_buffer`, `AES_CTR_xcrypt_buffer`, `AES_ECB_decrypt`, `AES_ECB_encrypt`, `AES_KEYLEN`. Core file: [`include/aes.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c) (43 symbols). Documented purpose: tiny-AES-c (https://github.com/kokke/tiny-AES-c).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/aes.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c) | c | utility | 43 | yes |
| [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.h) | h | utility | 21 | yes |
| [`include/aes_cfb.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.c) | c | utility | 4 | no |
| [`include/aes_cfb.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.h) | h | utility | 3 | no |
| [`mutants/tests/crypto_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/mutants/tests/crypto_harness.c) | c | testing | 2 | no |
| [`tests/crypto_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/tests/crypto_harness.c) | c | testing | 2 | no |

## Key Symbols

- `Nb` (macro, [`include/aes.c:5`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L5)) `#define Nb`
- `KEYLEN_256` (macro, [`include/aes.c:7`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L7)) `#define KEYLEN_256`
- `RKLENGTH` (macro, [`include/aes.c:8`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L8)) `#define RKLENGTH`
- `BLOCKLEN` (macro, [`include/aes.c:9`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L9)) `#define BLOCKLEN`
- `__attribute__` (function, [`include/aes.c:11`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L11)) `static __attribute__((unused)) uint8_t getSBoxValue(uint8_t num)`
- `__attribute__` (function, [`include/aes.c:35`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L35)) `static __attribute__((unused)) uint8_t getSBoxInvert(uint8_t num)`
- `__attribute__` (function, [`include/aes.c:59`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L59)) `static __attribute__((unused)) uint8_t Td0(int x)`
- `__attribute__` (function, [`include/aes.c:63`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L63)) `static __attribute__((unused)) uint8_t Td1(int x)`
- `__attribute__` (function, [`include/aes.c:67`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L67)) `static __attribute__((unused)) uint8_t Td2(int x)`
- `__attribute__` (function, [`include/aes.c:71`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L71)) `static __attribute__((unused)) uint8_t Td3(int x)`
- `__attribute__` (function, [`include/aes.c:75`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L75)) `static __attribute__((unused)) uint8_t Td4(int x)`
- `Nb` (macro, [`include/aes.c:84`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L84)) `#define Nb`
- `Nk` (macro, [`include/aes.c:87`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L87)) `#define Nk`
- `Nr` (macro, [`include/aes.c:88`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L88)) `#define Nr`
- `Nk` (macro, [`include/aes.c:90`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L90)) `#define Nk`
- `Nr` (macro, [`include/aes.c:91`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L91)) `#define Nr`
- `Nk` (macro, [`include/aes.c:93`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L93)) `#define Nk`
- `Nr` (macro, [`include/aes.c:94`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L94)) `#define Nr`
- `MULTIPLY_AS_A_FUNCTION` (macro, [`include/aes.c:101`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L101)) `#define MULTIPLY_AS_A_FUNCTION`
- `getSBoxValue` (macro, [`include/aes.c:177`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L177)) `#define getSBoxValue(num)`
- `KeyExpansion` (function, [`include/aes.c:181`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L181)) `static void KeyExpansion(uint8_t *RoundKey, const uint8_t *Key)` - This function produces Nb(Nr+1) round keys. The round keys are used in each round to decrypt the sta
- `AES_init_ctx` (function, [`include/aes.c:254`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L254)) `void AES_init_ctx(struct AES_ctx *ctx, const uint8_t *key)`
- `AES_init_ctx_iv` (function, [`include/aes.c:259`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L259)) `void AES_init_ctx_iv(struct AES_ctx *ctx, const uint8_t *key, const uint8_t *iv)` - if (defined(CBC) && (CBC == 1)) \|\| (defined(CTR) && (CTR == 1))
- `AES_ctx_set_iv` (function, [`include/aes.c:264`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L264)) `void AES_ctx_set_iv(struct AES_ctx *ctx, const uint8_t *iv)`
- `AddRoundKey` (function, [`include/aes.c:272`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L272)) `static void AddRoundKey(uint8_t round, state_t *state, const uint8_t *RoundKey)` - This function adds the round key to state. The round key is added to the state by an XOR function.
- `SubBytes` (function, [`include/aes.c:286`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L286)) `static void SubBytes(state_t *state)` - The SubBytes Function Substitutes the values in the state matrix with values in an S-box.
- `ShiftRows` (function, [`include/aes.c:301`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L301)) `static void ShiftRows(state_t *state)` - The ShiftRows() function shifts the rows in the state to the left. Each row is shifted with differen
- `xtime` (function, [`include/aes.c:329`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L329)) `static uint8_t xtime(uint8_t x)`
- `MixColumns` (function, [`include/aes.c:335`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L335)) `static void MixColumns(state_t *state)` - MixColumns function mixes the columns of the state matrix
- `Multiply` (function, [`include/aes.c:363`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c#L363)) `static uint8_t Multiply(uint8_t x, uint8_t y)` - Multiply is used to multiply numbers in the field GF(2^8) Note: The last call to xtime() is unneeded

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 5
- Cross-boundary resolved imports (EXTRACTED): 1

## Connections

- [EXTRACTED] depends_on community 0 <-> 3 (strength 0.9): Extracted import edge crosses communities: include/beacon_common.c imports include/aes.h.

## Risks

- [dataflow UNCHECKED_ALLOC] [`include/aes_cfb.c:26`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.c#L26) `aes256_cfb_encrypt` `ciphertext`: Result of allocator stored in `ciphertext` is never checked against NULL.
- [dataflow UNCHECKED_ALLOC] [`include/aes_cfb.c:60`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.c#L60) `aes256_cfb_decrypt` `plaintext`: Result of allocator stored in `plaintext` is never checked against NULL.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`include/aes_cfb.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.c))? What purpose do they serve?
- What would break if the most connected file in include: aes changed?
- Should include: aes be split, given cohesion 0.62?

## Sources

- [`include/aes.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.c)
- [`include/aes.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes.h)
- [`include/aes_cfb.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.c)
- [`include/aes_cfb.h`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/include/aes_cfb.h)
- [`mutants/tests/crypto_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/mutants/tests/crypto_harness.c)
- [`tests/crypto_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/94b4574e80569d10bce57a6a83c676846cbcf3c0/tests/crypto_harness.c)
