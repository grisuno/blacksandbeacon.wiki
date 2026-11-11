# API (page 1 of 3)
Pages: [API.md](Agent-API), [API_p2.md](Agent-API_p2), [API_p3.md](Agent-API_p3)

## aes.c
Depends on: [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h)
- `getSBoxValue` (function) [`aes.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L11) `static uint8_t getSBoxValue(uint8_t num)`
- `getSBoxInvert` (function) [`aes.c:35`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L35) `static uint8_t getSBoxInvert(uint8_t num)`
- `Td0` (function) [`aes.c:59`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L59) `static uint8_t Td0(int x)`
- `Td1` (function) [`aes.c:63`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L63) `static uint8_t Td1(int x)`
- `Td2` (function) [`aes.c:67`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L67) `static uint8_t Td2(int x)`
- `Td3` (function) [`aes.c:71`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L71) `static uint8_t Td3(int x)`
- `Td4` (function) [`aes.c:75`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L75) `static uint8_t Td4(int x)`
- `KeyExpansion` (function) [`aes.c:181`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L181) `static void KeyExpansion(uint8_t *RoundKey, const uint8_t *Key)` -- This function produces Nb(Nr+1) round keys.
- `AES_init_ctx` (function) [`aes.c:254`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L254) `void AES_init_ctx(struct AES_ctx *ctx, const uint8_t *key)`
- `AES_init_ctx_iv` (function) [`aes.c:259`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L259) `void AES_init_ctx_iv(struct AES_ctx *ctx, const uint8_t *key, const uint8_t *iv)` -- if (defined(CBC) && (CBC == 1)) || (defined(CTR) && (CTR == 1))
- `AES_ctx_set_iv` (function) [`aes.c:264`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L264) `void AES_ctx_set_iv(struct AES_ctx *ctx, const uint8_t *iv)`
- `AddRoundKey` (function) [`aes.c:272`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L272) `static void AddRoundKey(uint8_t round, state_t *state, const uint8_t *RoundKey)` -- This function adds the round key to state.
- `SubBytes` (function) [`aes.c:286`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L286) `static void SubBytes(state_t *state)` -- The SubBytes Function Substitutes the values in the state matrix with values in an S-box.
- `ShiftRows` (function) [`aes.c:301`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L301) `static void ShiftRows(state_t *state)` -- The ShiftRows() function shifts the rows in the state to the left.
- `xtime` (function) [`aes.c:329`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L329) `static uint8_t xtime(uint8_t x)`
- `MixColumns` (function) [`aes.c:335`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L335) `static void MixColumns(state_t *state)` -- MixColumns function mixes the columns of the state matrix
- `Multiply` (function) [`aes.c:363`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L363) `static uint8_t Multiply(uint8_t x, uint8_t y)` -- Multiply is used to multiply numbers in the field GF(2^8) Note: The last call to xtime() is unneeded, but often ends...
- `InvMixColumns` (function) [`aes.c:389`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L389) `static void InvMixColumns(state_t *state)` -- MixColumns function mixes the columns of the state matrix.
- `InvSubBytes` (function) [`aes.c:413`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L413) `static void InvSubBytes(state_t *state)` -- The SubBytes Function Substitutes the values in the state matrix with values in an S-box.
- `InvShiftRows` (function) [`aes.c:425`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L425) `static void InvShiftRows(state_t *state)`
- `Cipher` (function) [`aes.c:455`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L455) `static void Cipher(state_t *state, const uint8_t *RoundKey)` -- Cipher is the main function that encrypts the PlainText.
- `InvCipher` (function) [`aes.c:482`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L482) `static void InvCipher(state_t *state, const uint8_t *RoundKey)` -- if (defined(CBC) && CBC == 1) || (defined(ECB) && ECB == 1)
- `AES_ECB_encrypt` (function) [`aes.c:512`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L512) `void AES_ECB_encrypt(const struct AES_ctx *ctx, uint8_t *buf)`
- `AES_ECB_decrypt` (function) [`aes.c:518`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L518) `void AES_ECB_decrypt(const struct AES_ctx *ctx, uint8_t *buf)`
- `XorWithIv` (function) [`aes.c:528`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L528) `static void XorWithIv(uint8_t *buf, const uint8_t *Iv)`
- `AES_CBC_encrypt_buffer` (function) [`aes.c:537`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L537) `void AES_CBC_encrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length)`
- `AES_CBC_decrypt_buffer` (function) [`aes.c:552`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L552) `void AES_CBC_decrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length)`
- `AES_CTR_xcrypt_buffer` (function) [`aes.c:572`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c#L572) `void AES_CTR_xcrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length)` -- Symmetrical operation: same function for encrypting as for decrypting.

## aes.h
Imported by: [`aes.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.c), [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c), [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c), [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c), [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c), [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/gopher_beacon.c)
- `AES_init_ctx` (function) [`aes.h:41`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L41) `void AES_init_ctx(struct AES_ctx *ctx, const uint8_t *key);`
- `AES_init_ctx_iv` (function) [`aes.h:43`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L43) `void AES_init_ctx_iv(struct AES_ctx *ctx, const uint8_t *key, const uint8_t *iv);` -- if (defined(CBC) && (CBC == 1)) || (defined(CTR) && (CTR == 1))
- `AES_ctx_set_iv` (function) [`aes.h:44`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L44) `void AES_ctx_set_iv(struct AES_ctx *ctx, const uint8_t *iv);`
- `AES_ECB_encrypt` (function) [`aes.h:48`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L48) `void AES_ECB_encrypt(const struct AES_ctx *ctx, uint8_t *buf);` -- if defined(ECB) && (ECB == 1)
- `AES_ECB_decrypt` (function) [`aes.h:49`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L49) `void AES_ECB_decrypt(const struct AES_ctx *ctx, uint8_t *buf);`
- `AES_CBC_encrypt_buffer` (function) [`aes.h:53`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L53) `void AES_CBC_encrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length);` -- if defined(CBC) && (CBC == 1)
- `AES_CBC_decrypt_buffer` (function) [`aes.h:54`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L54) `void AES_CBC_decrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length);`
- `AES_CTR_xcrypt_buffer` (function) [`aes.h:58`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h#L58) `void AES_CTR_xcrypt_buffer(struct AES_ctx *ctx, uint8_t *buf, size_t length);` -- if defined(CTR) && (CTR == 1)

## beacon.h
Imported by: [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c), [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c), [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c), [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c), [`bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof.c), [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/gopher_beacon.c)
- `BeaconDataParse` (function) [`beacon.h:22`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L22) `void BeaconDataParse(datap *parser, char *buffer, int size);` -- === API para BOFs ===
- `BeaconDataPtr` (function) [`beacon.h:23`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L23) `char *BeaconDataPtr(datap *parser, int size);`
- `BeaconDataInt` (function) [`beacon.h:24`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L24) `int BeaconDataInt(datap *parser);`
- `BeaconDataShort` (function) [`beacon.h:25`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L25) `short BeaconDataShort(datap *parser);`
- `BeaconDataLength` (function) [`beacon.h:26`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L26) `int BeaconDataLength(datap *parser);`
- `BeaconDataExtract` (function) [`beacon.h:27`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L27) `char *BeaconDataExtract(datap *parser, int *size);`
- `BeaconPrintf` (function) [`beacon.h:28`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L28) `void BeaconPrintf(int type, const char *fmt, ...);`
- `BeaconOutput` (function) [`beacon.h:29`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h#L29) `void BeaconOutput(int type, const char *data, int len);`

## beacon3.c
Depends on: [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h), [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h), [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- `BeaconPrintf` (function) [`beacon3.c:196`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L196) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`beacon3.c:213`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L213) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`beacon3.c:227`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L227) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`beacon3.c:268`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L268) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`beacon3.c:286`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L286) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`beacon3.c:324`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L324) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`beacon3.c:342`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L342) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`beacon3.c:436`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L436) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`beacon3.c:454`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L454) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`beacon3.c:480`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L480) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`beacon3.c:514`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L514) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`beacon3.c:550`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L550) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`beacon3.c:576`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L576) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`beacon3.c:584`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L584) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`beacon3.c:1083`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1083) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`beacon3.c:1118`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1118) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`beacon3.c:1141`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1141) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`beacon3.c:1187`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c#L1187) `int main()` -- === MAIN ===

## beacon5.c
Depends on: [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h), [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h), [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- `BeaconPrintf` (function) [`beacon5.c:239`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L239) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`beacon5.c:256`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L256) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`beacon5.c:270`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L270) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`beacon5.c:311`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L311) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`beacon5.c:329`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L329) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`beacon5.c:367`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L367) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`beacon5.c:385`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L385) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`beacon5.c:479`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L479) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`beacon5.c:497`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L497) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`beacon5.c:523`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L523) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`beacon5.c:557`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L557) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`beacon5.c:593`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L593) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`beacon5.c:619`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L619) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`beacon5.c:627`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L627) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`beacon5.c:1126`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1126) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`beacon5.c:1161`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1161) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`beacon5.c:1184`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1184) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `mesh_mark_seen` (function) [`beacon5.c:1231`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1231) `void mesh_mark_seen(const char *msg_id)`
- `mesh_is_seen` (function) [`beacon5.c:1240`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1240) `int mesh_is_seen(const char *msg_id)`
- `mesh_add_peer` (function) [`beacon5.c:1255`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1255) `void mesh_add_peer(const char *ip, int port)`
- `mesh_cleanup_peers` (function) [`beacon5.c:1283`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1283) `void mesh_cleanup_peers()`
- `mesh_send_to_peer` (function) [`beacon5.c:1300`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1300) `int mesh_send_to_peer(const char *ip, int port, const mesh_msg_t *msg)`
- `mesh_propagate` (function) [`beacon5.c:1324`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1324) `void mesh_propagate(const char *command)`
- `mesh_discovery_thread` (function) [`beacon5.c:1356`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1356) `void *mesh_discovery_thread(void *arg)`
- `mesh_listener_thread` (function) [`beacon5.c:1447`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1447) `void *mesh_listener_thread(void *arg)`
- `mesh_send_message` (function) [`beacon5.c:1667`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1667) `void mesh_send_message(int type, const char *target, const char *payload)`
- `main` (function) [`beacon5.c:1702`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c#L1702) `int main(int argc, char **argv)` -- === MAIN ===

## beacon6.c
Depends on: [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h), [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h), [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- `delay_ms` (function) [`beacon6.c:197`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L197) `static void delay_ms(int ms)` -- sleep ofuscated using poll
- `is_prime` (function) [`beacon6.c:204`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L204) `static unsigned int is_prime(unsigned int x)` -- -- Lógica de números primos (sin cambios esenciales) ---
- `get_nth_prime_limited` (function) [`beacon6.c:224`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L224) `static unsigned int get_nth_prime_limited(unsigned int n)` -- if ((x & 1) == 0) return 0; /* even > 2 unsigned int d = 3; while (d * d <= x) { if (x % d == 0) return 0; d += 2; }...
- `portable_rand_19k_29k` (function) [`beacon6.c:253`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L253) `static unsigned int portable_rand_19k_29k(void)`
- `BeaconPrintf` (function) [`beacon6.c:266`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L266) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`beacon6.c:283`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L283) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`beacon6.c:297`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L297) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`beacon6.c:338`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L338) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`beacon6.c:356`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L356) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`beacon6.c:394`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L394) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`beacon6.c:412`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L412) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`beacon6.c:506`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L506) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`beacon6.c:524`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L524) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`beacon6.c:550`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L550) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`beacon6.c:584`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L584) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`beacon6.c:620`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L620) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`beacon6.c:646`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L646) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`beacon6.c:654`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L654) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`beacon6.c:1153`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L1153) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`beacon6.c:1188`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L1188) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`beacon6.c:1211`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L1211) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`beacon6.c:1257`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c#L1257) `int main()` -- === MAIN ===

## beacon_p2p.c
Depends on: [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/aes.h), [`beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon.h), [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- `BeaconDataParse` (function) [`beacon_p2p.c:93`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L93) `void BeaconDataParse(datap *parser, char *buffer, int size)`
- `BeaconDataPtr` (function) [`beacon_p2p.c:100`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L100) `char *BeaconDataPtr(datap *parser, int size)`
- `BeaconDataInt` (function) [`beacon_p2p.c:110`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L110) `int BeaconDataInt(datap *parser)`
- `BeaconDataShort` (function) [`beacon_p2p.c:118`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L118) `short BeaconDataShort(datap *parser)`
- `BeaconDataLength` (function) [`beacon_p2p.c:126`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L126) `int BeaconDataLength(datap *parser)`
- `BeaconDataExtract` (function) [`beacon_p2p.c:131`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L131) `char *BeaconDataExtract(datap *parser, int *size)`
- `BeaconPrintf` (function) [`beacon_p2p.c:142`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L142) `void BeaconPrintf(int type, const char *fmt, ...)`
- `BeaconOutput` (function) [`beacon_p2p.c:159`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L159) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`beacon_p2p.c:278`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L278) `static void *create_trampoline(void *target)`
- `cleanup_trampolines` (function) [`beacon_p2p.c:309`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L309) `static void cleanup_trampolines(void)`
- `get_or_create_trampoline` (function) [`beacon_p2p.c:323`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L323) `static void *get_or_create_trampoline(void *target)`
- `page_align` (function) [`beacon_p2p.c:350`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L350) `static size_t page_align(size_t size)`
- `RunELF` (function) [`beacon_p2p.c:358`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L358) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `WriteMemoryCallback` (function) [`beacon_p2p.c:683`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L683) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)`
- `https_request` (function) [`beacon_p2p.c:707`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L707) `char *https_request(const char *url, const char *method, const char *post_data)`
- `base64_encode` (function) [`beacon_p2p.c:763`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L763) `char *base64_encode(const unsigned char *input, int len)`
- `base64_decode` (function) [`beacon_p2p.c:780`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L780) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`beacon_p2p.c:802`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L802) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `aes256_cfb_decrypt` (function) [`beacon_p2p.c:832`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L832) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`beacon_p2p.c:866`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L866) `char *exec_cmd(const char *cmd, int *out_len)`
- `get_local_ips` (function) [`beacon_p2p.c:891`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L891) `char *get_local_ips()`
- `download_bof` (function) [`beacon_p2p.c:925`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L925) `unsigned char *download_bof(const char *url, size_t *out_size)`
- `run_bof_and_capture` (function) [`beacon_p2p.c:939`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L939) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...`
- `add_peer` (function) [`beacon_p2p.c:965`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L965) `void add_peer(struct in_addr ip, int port, const char *id)`
- `peer_discovery_thread` (function) [`beacon_p2p.c:992`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L992) `void *peer_discovery_thread(void *arg)`
- `handle_peer_connection` (function) [`beacon_p2p.c:1032`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1032) `void *handle_peer_connection(void *arg)`
- `peer_server_thread` (function) [`beacon_p2p.c:1130`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1130) `void *peer_server_thread(void *arg)`
- `send_to_peer` (function) [`beacon_p2p.c:1153`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1153) `char *send_to_peer(peer_t *peer, const char *data, int *out_len)`
- `send_to_c2_or_peer` (function) [`beacon_p2p.c:1197`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1197) `char *send_to_c2_or_peer(const char *url, const char *method, const char *data, int *out_len)`
- `execute_generic_command` (function) [`beacon_p2p.c:1231`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1231) `char *execute_generic_command(const char *cmd, int *out_len)`
- `main` (function) [`beacon_p2p.c:1276`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c#L1276) `int main()`

## beacons/v1/beacon.c
Depends on: [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.h)
- `report_result` (function) [`beacons/v1/beacon.c:24`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/beacon.c#L24) `static void report_result(const bsb_config_t *cfg, const char *command, const char *output)`
- `execute_command` (function) [`beacons/v1/beacon.c:104`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/beacon.c#L104) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function) [`beacons/v1/beacon.c:167`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/beacon.c#L167) `int main(void)`

## beacons/v1/gopher_beacon.c
- `BeaconPrintf` (function) [`beacons/v1/gopher_beacon.c:193`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L193) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`beacons/v1/gopher_beacon.c:210`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L210) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`beacons/v1/gopher_beacon.c:224`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L224) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`beacons/v1/gopher_beacon.c:265`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L265) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`beacons/v1/gopher_beacon.c:283`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L283) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`beacons/v1/gopher_beacon.c:321`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L321) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `gopher_request` (function) [`beacons/v1/gopher_beacon.c:339`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L339) `char *gopher_request(const char *host, int port, const char *selector, const char *method,
      ...` -- === GOPHER REQUEST () ===
- `base64_encode` (function) [`beacons/v1/gopher_beacon.c:422`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L422) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`beacons/v1/gopher_beacon.c:440`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L440) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`beacons/v1/gopher_beacon.c:466`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L466) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`beacons/v1/gopher_beacon.c:500`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L500) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`beacons/v1/gopher_beacon.c:536`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L536) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`beacons/v1/gopher_beacon.c:573`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L573) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`beacons/v1/gopher_beacon.c:581`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L581) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`beacons/v1/gopher_beacon.c:1080`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L1080) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`beacons/v1/gopher_beacon.c:1115`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L1115) `unsigned char *download_bof(const char *bof_selector, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`beacons/v1/gopher_beacon.c:1147`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L1147) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`beacons/v1/gopher_beacon.c:1193`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v1/gopher_beacon.c#L1193) `int main()` -- === MAIN ===

## beacons/v2/beacon.c
Depends on: [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.h)
- `report_result` (function) [`beacons/v2/beacon.c:69`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v2/beacon.c#L69) `static void report_result(const bsb_config_t *cfg, const char *command, const char *output)`
- `execute_command` (function) [`beacons/v2/beacon.c:149`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v2/beacon.c#L149) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function) [`beacons/v2/beacon.c:212`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v2/beacon.c#L212) `int main(void)`

## beacons/v3/beacon.c
Depends on: [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/beacon_common.h)
- `infrastructure` (function) [`beacons/v3/beacon.c:8`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L8) `*
 * All shared infrastructure (HTTP client, crypto, BOF loader)
 * lives in beacon_common.c. Thi...`
- `compute_primes` (function) [`beacons/v3/beacon.c:42`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L42) `static int compute_primes(int count)`
- `evasive_sleep` (function) [`beacons/v3/beacon.c:55`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L55) `static void evasive_sleep(int seconds)`
- `report_result` (function) [`beacons/v3/beacon.c:62`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L62) `static void report_result(const bsb_config_t *cfg, const char *command, const char *output)`
- `execute_command` (function) [`beacons/v3/beacon.c:142`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L142) `static char *execute_command(const bsb_config_t *cfg, const char *command)`
- `main` (function) [`beacons/v3/beacon.c:205`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacons/v3/beacon.c#L205) `int main(void)`

## bof/cat/bof.c
Depends on: [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h), [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h)
- `go` (function) [`bof/cat/bof.c:15`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/bof.c#L15) `void go(char *args, int alen)`

## bof/cat/cat.c
- `BeaconPrintf` (function) [`bof/cat/cat.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/cat.c#L11) `extern void BeaconPrintf(int, const char *, ...);` -- Símbolos del beacon
- `BeaconOutput` (function) [`bof/cat/cat.c:12`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/cat.c#L12) `extern void BeaconOutput(int, const char *, int);`
- `syscall3` (function) [`bof/cat/cat.c:21`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/cat.c#L21) `static inline long syscall3(long n, long a1, long a2, long a3)` -- Wrappers (copiados de tus ejemplos)
- `go` (function) [`bof/cat/cat.c:31`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/cat.c#L31) `void go(char *args, int alen)`

## bof/include/beacon_api.h
Imported by: [`bof/cat/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/bof.c), [`bof/is_sudo/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/bof.c), [`bof/suid_enum/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c), [`bof/userenum/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/bof.c), [`bof/whoami/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/bof.c)
- `go` (function) [`bof/include/beacon_api.h:10`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L10) `* * BOFs MUST export a function with this exact signature: * * void go(char *args, int alen);`
- `BeaconDataParse` (function) [`bof/include/beacon_api.h:37`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L37) `void BeaconDataParse(datap *parser, char *buffer, int size);`
- `BeaconDataPtr` (function) [`bof/include/beacon_api.h:38`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L38) `char *BeaconDataPtr(datap *parser, int size);`
- `BeaconDataInt` (function) [`bof/include/beacon_api.h:39`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L39) `int BeaconDataInt(datap *parser);`
- `BeaconDataShort` (function) [`bof/include/beacon_api.h:40`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L40) `short BeaconDataShort(datap *parser);`
- `BeaconDataLength` (function) [`bof/include/beacon_api.h:41`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L41) `int BeaconDataLength(datap *parser);`
- `BeaconDataExtract` (function) [`bof/include/beacon_api.h:42`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L42) `char *BeaconDataExtract(datap *parser, int *size);`
- `buffer` (function) [`bof/include/beacon_api.h:45`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L45) `* takes a raw byte buffer (len may be 0 for strlen-style strings * but the buffer must still be NUL-terminated). */...`
- `BeaconOutput` (function) [`bof/include/beacon_api.h:48`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h#L48) `void BeaconOutput(int type, const char *data, int len);`

## bof/include/syscalls.h
Imported by: [`bof/cat/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/cat/bof.c), [`bof/is_sudo/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/bof.c), [`bof/suid_enum/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c), [`bof/userenum/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/bof.c), [`bof/whoami/bof.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/bof.c)
- `syscall0` (function) [`bof/include/syscalls.h:49`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L49) `static inline long syscall0(long n)`
- `syscall1` (function) [`bof/include/syscalls.h:56`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L56) `static inline long syscall1(long n, long a1)`
- `syscall2` (function) [`bof/include/syscalls.h:63`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L63) `static inline long syscall2(long n, long a1, long a2)`
- `syscall3` (function) [`bof/include/syscalls.h:70`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L70) `static inline long syscall3(long n, long a1, long a2, long a3)`
- `syscall4` (function) [`bof/include/syscalls.h:80`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L80) `static inline long syscall4(long n, long a1, long a2, long a3, long a4)`
- `bsf_strlen` (function) [`bof/include/syscalls.h:92`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L92) `static inline size_t bsf_strlen(const char *s)` -- } static inline long syscall4(long n, long a1, long a2, long a3, long a4) { long ret; register long r10...
- `bsf_strcmp` (function) [`bof/include/syscalls.h:101`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L101) `static inline int bsf_strcmp(const char *a, const char *b)` -- : "rcx", "r11", "memory"); return ret; } /* strlen - libc is not linked. static inline size_t bsf_strlen(const char...
- `bsf_memcmp` (function) [`bof/include/syscalls.h:112`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h#L112) `static inline int bsf_memcmp(const void *p1, const void *p2, size_t n)` -- } /* strcmp - libc is not linked.

## bof/is_sudo/bof.c
Depends on: [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h), [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h)
- `user_in_group` (function) [`bof/is_sudo/bof.c:15`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/bof.c#L15) `static int user_in_group(const char *group, const char *username, char *filebuf, long filesize)`
- `go` (function) [`bof/is_sudo/bof.c:74`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/bof.c#L74) `void go(char *args, int alen)`

## bof/is_sudo/is_sudo.c
- `BeaconPrintf` (function) [`bof/is_sudo/is_sudo.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L11) `extern void BeaconPrintf(int, const char *, ...);` -- Símbolos del beacon
- `BeaconOutput` (function) [`bof/is_sudo/is_sudo.c:12`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L12) `extern void BeaconOutput(int, const char *, int);`
- `syscall3` (function) [`bof/is_sudo/is_sudo.c:23`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L23) `static inline long syscall3(long n, long a1, long a2, long a3)` -- Wrappers
- `syscall1` (function) [`bof/is_sudo/is_sudo.c:33`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L33) `static inline long syscall1(long n, long a1)`
- `strcmp` (function) [`bof/is_sudo/is_sudo.c:41`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L41) `static int strcmp(const char *s1, const char *s2)` -- strcmp mínimo (necesario para comparar strings)
- `get_username_from_uid` (function) [`bof/is_sudo/is_sudo.c:52`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L52) `static int get_username_from_uid(long uid, char *buf, int buf_size)` -- Obtener username desde /etc/passwd (sin libc)
- `go` (function) [`bof/is_sudo/is_sudo.c:122`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/is_sudo/is_sudo.c#L122) `void go(char *args, int alen)`

## bof/suid_enum/bof.c
Depends on: [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h), [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h)
- `flush_output` (function) [`bof/suid_enum/bof.c:78`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L78) `static void flush_output(void)`
- `emit` (function) [`bof/suid_enum/bof.c:87`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L87) `static void emit(const char *s)`
- `format_mode` (function) [`bof/suid_enum/bof.c:114`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L114) `static void format_mode(unsigned int mode, char *out)` -- Format `mode` (a st_mode value) into a 10-char permission * string, like ls -l does.
- `path_reset` (function) [`bof/suid_enum/bof.c:137`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L137) `static void path_reset(const char *root)`
- `path_append` (function) [`bof/suid_enum/bof.c:148`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L148) `static void path_append(const char *name)`
- `path_trim_to` (function) [`bof/suid_enum/bof.c:166`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L166) `static void path_trim_to(int len)`
- `walk` (function) [`bof/suid_enum/bof.c:178`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L178) `static void walk(int depth)` -- Walk one directory, recursing into subdirectories.
- `go` (function) [`bof/suid_enum/bof.c:298`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/suid_enum/bof.c#L298) `void go(char *args, int alen)`

## bof/userenum/bof.c
Depends on: [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h), [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h)
- `user_in_member_list` (function) [`bof/userenum/bof.c:67`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/bof.c#L67) `static int user_in_member_list(const char *username, const char *members)`
- `go` (function) [`bof/userenum/bof.c:89`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/bof.c#L89) `void go(char *args, int alen)`

## bof/userenum/userenum.c
- `BeaconPrintf` (function) [`bof/userenum/userenum.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/userenum.c#L11) `extern void BeaconPrintf(int, const char *, ...);` -- Símbolos del beacon
- `BeaconOutput` (function) [`bof/userenum/userenum.c:12`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/userenum.c#L12) `extern void BeaconOutput(int, const char *, int);`
- `syscall3` (function) [`bof/userenum/userenum.c:21`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/userenum.c#L21) `static inline long syscall3(long n, long a1, long a2, long a3)` -- Wrappers
- `strcmp` (function) [`bof/userenum/userenum.c:32`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/userenum.c#L32) `static int strcmp(const char *s1, const char *s2)` -- strcmp mínimo (necesario para comparar strings)
- `go` (function) [`bof/userenum/userenum.c:42`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/userenum/userenum.c#L42) `void go(char *args, int alen)`

## bof/whoami/bof.c
Depends on: [`bof/include/beacon_api.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/beacon_api.h), [`bof/include/syscalls.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/include/syscalls.h)
- `go` (function) [`bof/whoami/bof.c:19`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/bof.c#L19) `void go(char *args, int alen)`

## bof/whoami/whoami.c
- `BeaconPrintf` (function) [`bof/whoami/whoami.c:10`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/whoami.c#L10) `extern void BeaconPrintf(int, const char *, ...);` -- Símbolos del beacon
- `BeaconOutput` (function) [`bof/whoami/whoami.c:11`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/whoami.c#L11) `extern void BeaconOutput(int, const char *, int);`
- `syscall3` (function) [`bof/whoami/whoami.c:21`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/whoami.c#L21) `static inline long syscall3(long n, long a1, long a2, long a3)` -- Syscall wrappers
- `syscall1` (function) [`bof/whoami/whoami.c:31`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/whoami.c#L31) `static inline long syscall1(long n, long a1)`
- `go` (function) [`bof/whoami/whoami.c:38`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/bof/whoami/whoami.c#L38) `void go(char *args, int alen)`

## c2/server.py
Depends on: [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/include/config_py.py)
Imported by: [`mutants/tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/mutants/tests/test_c2_server.py), [`tests/test_bof_path_traversal.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_bof_path_traversal.py), [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_c2_beacon_bof_integration.py), [`tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_c2_http_e2e.py), [`tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_c2_server.py), [`tests/test_crypto.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_crypto.py), [`tests/test_iv_generation.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_iv_generation.py), [`tests/test_replay_protection.py`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/tests/test_replay_protection.py)
- `load_runtime_config` (function) [`c2/server.py:62`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L62) `def load_runtime_config()` -- Load configuration from JSON file or use defaults.
- `compute_hmac` (function) [`c2/server.py:110`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L110) `def compute_hmac(key, data)` -- Compute HMAC-SHA256 for message authentication.
- `verify_hmac` (function) [`c2/server.py:115`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L115) `def verify_hmac(key, data, signature)` -- Verify HMAC-SHA256 signature.
- `encrypt_data` (function) [`c2/server.py:121`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L121) `def encrypt_data(data, key, hmac_key, use_hmac)` -- Encrypt data with AES-256-CFB and optional HMAC (legacy format without replay protection).
- `encrypt_data_replay` (function) [`c2/server.py:144`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L144) `def encrypt_data_replay(data, key, counter, timestamp, hmac_key, use_hmac)` -- Encrypt data with AES-256-CFB and replay protection (counter + timestamp).
- `decrypt_data` (function) [`c2/server.py:178`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L178) `def decrypt_data(b64_data, key, hmac_key, use_hmac)` -- Decrypt AES-256-CFB data with optional HMAC verification.
- `decrypt_data_replay` (function) [`c2/server.py:201`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L201) `def decrypt_data_replay(b64_data, key, hmac_key, use_hmac, replay_window_seconds, last_seen_counter, client_id)` -- Decrypt AES-256-CFB data with replay protection (counter + timestamp).
- `C2State.__init__` (method) [`c2/server.py:274`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L274) `def __init__(self, cfg)`
- `handle_get_command` (function) [`c2/server.py:287`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L287) `def handle_get_command(state, selector)` -- Dispatch beacon's polling GET request.
- `handle_report` (function) [`c2/server.py:311`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L311) `def handle_report(state, b64_payload)` -- Process beacon result report.
- `handle_bof` (function) [`c2/server.py:401`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L401) `def handle_bof(state, name)` -- Serve BOF file from upload directory with path traversal protection.
- `handle_request` (function) [`c2/server.py:439`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L439) `def handle_request(state, selector)` -- Route request to appropriate handler.
- `serve_client` (function) [`c2/server.py:567`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L567) `def serve_client(state, conn, addr)` -- Handle individual client connection.
- `serve` (function) [`c2/server.py:595`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L595) `def serve(cfg, state)` -- Bind and accept loop.
- `command_injector` (function) [`c2/server.py:619`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L619) `def command_injector(state)` -- Interactive command injection REPL.
- `main` (function) [`c2/server.py:642`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/c2/server.py#L642) `def main()` -- Start C2 server.

## cJSON.c
Depends on: [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h)
- `CJSON_PUBLIC` (function) [`cJSON.c:96`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L96) `CJSON_PUBLIC(const char *) cJSON_GetErrorPtr(void)`
- `CJSON_PUBLIC` (function) [`cJSON.c:101`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L101) `CJSON_PUBLIC(char *) cJSON_GetStringValue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:111`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L111) `CJSON_PUBLIC(double) cJSON_GetNumberValue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:126`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L126) `CJSON_PUBLIC(const char *) cJSON_Version(void)`
- `case_insensitive_strcmp` (function) [`cJSON.c:135`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L135) `static int case_insensitive_strcmp(const unsigned char *string1, const unsigned char *string2)` -- /* This is a safeguard to prevent copy-pasters from using incompatible C and header files #if (CJSON_VERSION_MAJOR...
- `internal_malloc` (function) [`cJSON.c:167`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L167) `static void *CJSON_CDECL internal_malloc(size_t size)` -- } return tolower(*string1) - tolower(*string2); } typedef struct internal_hooks { void *(CJSON_CDECL...
- `internal_free` (function) [`cJSON.c:171`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L171) `static void CJSON_CDECL internal_free(void *pointer)`
- `internal_realloc` (function) [`cJSON.c:175`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L175) `static void *CJSON_CDECL internal_realloc(void *pointer, size_t size)`
- `cJSON_strdup` (function) [`cJSON.c:190`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L190) `static unsigned char *cJSON_strdup(const unsigned char *string, const internal_hooks *const hooks)`
- `CJSON_PUBLIC` (function) [`cJSON.c:211`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L211) `CJSON_PUBLIC(void) cJSON_InitHooks(cJSON_Hooks *hooks)`
- `cJSON_New_Item` (function) [`cJSON.c:243`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L243) `static cJSON *cJSON_New_Item(const internal_hooks *const hooks)` -- if (hooks->free_fn != NULL) { global_hooks.deallocate = hooks->free_fn; } /* use realloc only if both free and...
- `get_decimal_point` (function) [`cJSON.c:282`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L282) `static unsigned char get_decimal_point(void)` -- item->valuestring = NULL; } if (!(item->type & cJSON_StringIsConst) && (item->string != NULL)) {...
- `parse_number` (function) [`cJSON.c:311`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L311) `static cJSON_bool parse_number(cJSON *const item, parse_buffer *const input_buffer)` -- size_t depth; /* How deeply nested (in arrays/objects) is the input at the current offset. internal_hooks hooks; }...
- `ensure` (function) [`cJSON.c:497`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L497) `static unsigned char *ensure(printbuffer *const p, size_t needed)` -- } typedef struct { unsigned char *buffer; size_t length; size_t offset; size_t depth; /* current nesting depth (for...
- `update_offset` (function) [`cJSON.c:583`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L583) `static void update_offset(printbuffer *const buffer)` -- p->buffer = NULL; return NULL; } memcpy(newbuffer, p->buffer, p->offset + 1); p->hooks.deallocate(p->buffer); }...
- `compare_double` (function) [`cJSON.c:596`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L596) `static cJSON_bool compare_double(double a, double b)` -- /* calculate the new length of the string in a printbuffer and update the offset static void...
- `print_number` (function) [`cJSON.c:603`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L603) `static cJSON_bool print_number(const cJSON *const item, printbuffer *const output_buffer)` -- } buffer_pointer = buffer->buffer + buffer->offset; buffer->offset += strlen((const char *)buffer_pointer); } /*...
- `parse_hex4` (function) [`cJSON.c:673`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L673) `static unsigned parse_hex4(const unsigned char *const input)` -- output_pointer[i] = '.'; continue; } output_pointer[i] = number_buffer[i]; } output_pointer[i] = '\0'...
- `utf16_literal_to_utf8` (function) [`cJSON.c:710`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L710) `static unsigned char utf16_literal_to_utf8(const unsigned char *const input_pointer,
            ...` -- converts a UTF-16 literal to UTF-8 * A literal can be one or two sequences of the form \uXXXX
- `parse_string` (function) [`cJSON.c:832`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L832) `static cJSON_bool parse_string(cJSON *const item, parse_buffer *const input_buffer)` -- else { (*output_pointer)[0] = (unsigned char)(codepoint & 0x7F); } output_pointer += utf8_length; return...
- `print_string_ptr` (function) [`cJSON.c:964`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L964) `static cJSON_bool print_string_ptr(const unsigned char *const input,
                            ...` -- { input_buffer->hooks.deallocate(output); output = NULL; } if (input_pointer != NULL) { input_buffer->offset =...
- `print_string` (function) [`cJSON.c:1087`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1087) `static cJSON_bool print_string(const cJSON *const item, printbuffer *const p)` -- /* escape and print as unicode codepoint sprintf((char *)output_pointer, "u%04x", *input_pointer); output_pointer +=...
- `buffer_skip_whitespace` (function) [`cJSON.c:1101`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1101) `static parse_buffer *buffer_skip_whitespace(parse_buffer *const buffer)` -- static cJSON_bool print_string(const cJSON *const item, printbuffer *const p) { return print_string_ptr((unsigned...
- `skip_utf8_bom` (function) [`cJSON.c:1127`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1127) `static parse_buffer *skip_utf8_bom(parse_buffer *const buffer)` -- while (can_access_at_index(buffer, 0) && (buffer_at_offset(buffer)[0] <= 32)) { buffer->offset++; } if...
- `CJSON_PUBLIC` (function) [`cJSON.c:1143`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1143) `CJSON_PUBLIC(cJSON *)
cJSON_ParseWithOpts(const char *value, const char **return_parse_end,
     ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:1251`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1251) `CJSON_PUBLIC(cJSON *) cJSON_ParseWithLength(const char *value, size_t buffer_length)`
- `print` (function) [`cJSON.c:1258`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1258) `static unsigned char *print(const cJSON *const item, cJSON_bool format,
                         ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:1333`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1333) `CJSON_PUBLIC(char *) cJSON_PrintUnformatted(const cJSON *item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:1338`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1338) `CJSON_PUBLIC(char *) cJSON_PrintBuffered(const cJSON *item, int prebuffer, cJSON_bool fmt)`
- `CJSON_PUBLIC` (function) [`cJSON.c:1369`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1369) `CJSON_PUBLIC(cJSON_bool)
cJSON_PrintPreallocated(cJSON *item, char *buffer, const int length, con...`
- `parse_value` (function) [`cJSON.c:1390`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1390) `static cJSON_bool parse_value(cJSON *const item, parse_buffer *const input_buffer)` -- return false; } p.buffer = (unsigned char *)buffer; p.length = (size_t)length; p.offset = 0; p.noalloc = true...
- `print_value` (function) [`cJSON.c:1450`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1450) `static cJSON_bool print_value(const cJSON *const item, printbuffer *const output_buffer)` -- if (can_access_at_index(input_buffer, 0) && (buffer_at_offset(input_buffer)[0] == '[')) { return parse_array(item...
- `parse_array` (function) [`cJSON.c:1524`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1524) `static cJSON_bool parse_array(cJSON *const item, parse_buffer *const input_buffer)` -- return print_string(item, output_buffer); case cJSON_Array: return print_array(item, output_buffer); case...
- `print_array` (function) [`cJSON.c:1621`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1621) `static cJSON_bool print_array(const cJSON *const item, printbuffer *const output_buffer)` -- input_buffer->offset++; return true; fail: if (head != NULL) { cJSON_Delete(head); } return false; } /* Render an...
- `parse_object` (function) [`cJSON.c:1683`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1683) `static cJSON_bool parse_object(cJSON *const item, parse_buffer *const input_buffer)` -- output_pointer = ensure(output_buffer, 2); if (output_pointer == NULL) { return false; } output_pointer++ = ']'...
- `print_object` (function) [`cJSON.c:1801`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1801) `static cJSON_bool print_object(const cJSON *const item, printbuffer *const output_buffer)` -- input_buffer->offset++; return true; fail: if (head != NULL) { cJSON_Delete(head); } return false; } /* Render an...
- `get_array_item` (function) [`cJSON.c:1937`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1937) `static cJSON *get_array_item(const cJSON *array, size_t index)`
- `CJSON_PUBLIC` (function) [`cJSON.c:1956`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1956) `CJSON_PUBLIC(cJSON *) cJSON_GetArrayItem(const cJSON *array, int index)`
- `get_object_item` (function) [`cJSON.c:1966`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L1966) `static cJSON *get_object_item(const cJSON *const object, const char *const name,
                ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2003`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2003) `CJSON_PUBLIC(cJSON *) cJSON_GetObjectItem(const cJSON *const object, const char *const string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2008`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2008) `CJSON_PUBLIC(cJSON *)
cJSON_GetObjectItemCaseSensitive(const cJSON *const object, const char *con...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2014`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2014) `CJSON_PUBLIC(cJSON_bool) cJSON_HasObjectItem(const cJSON *object, const char *string)`
- `suffix_object` (function) [`cJSON.c:2020`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2020) `static void suffix_object(cJSON *prev, cJSON *item)` -- } CJSON_PUBLIC(cJSON *) cJSON_GetObjectItemCaseSensitive(const cJSON *const object, const char *const string) {...
- `create_reference` (function) [`cJSON.c:2027`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2027) `static cJSON *create_reference(const cJSON *item, const internal_hooks *const hooks)` -- CJSON_PUBLIC(cJSON_bool) cJSON_HasObjectItem(const cJSON *object, const char *string) { return...
- `add_item_to_array` (function) [`cJSON.c:2048`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2048) `static cJSON_bool add_item_to_array(cJSON *array, cJSON *item)`
- `cast_away_const` (function) [`cJSON.c:2095`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2095) `static void *cast_away_const(const void *string)` -- /* Add item to array/object.
- `add_item_to_object` (function) [`cJSON.c:2104`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2104) `static cJSON_bool add_item_to_object(cJSON *const object, const char *const string,
             ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2143`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2143) `CJSON_PUBLIC(cJSON_bool) cJSON_AddItemToObject(cJSON *object, const char *string, cJSON *item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2154`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2154) `CJSON_PUBLIC(cJSON_bool) cJSON_AddItemReferenceToArray(cJSON *array, cJSON *item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2164`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2164) `CJSON_PUBLIC(cJSON_bool)
cJSON_AddItemReferenceToObject(cJSON *object, const char *string, cJSON ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2176`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2176) `CJSON_PUBLIC(cJSON *) cJSON_AddNullToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2188`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2188) `CJSON_PUBLIC(cJSON *) cJSON_AddTrueToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2200`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2200) `CJSON_PUBLIC(cJSON *) cJSON_AddFalseToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2212`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2212) `CJSON_PUBLIC(cJSON *)
cJSON_AddBoolToObject(cJSON *const object, const char *const name, const cJ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2225`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2225) `CJSON_PUBLIC(cJSON *)
cJSON_AddNumberToObject(cJSON *const object, const char *const name, const ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2238`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2238) `CJSON_PUBLIC(cJSON *)
cJSON_AddStringToObject(cJSON *const object, const char *const name, const ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2251`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2251) `CJSON_PUBLIC(cJSON *)
cJSON_AddRawToObject(cJSON *const object, const char *const name, const cha...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2264`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2264) `CJSON_PUBLIC(cJSON *) cJSON_AddObjectToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2276`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2276) `CJSON_PUBLIC(cJSON *) cJSON_AddArrayToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2288`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2288) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemViaPointer(cJSON *parent, cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2324`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2324) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromArray(cJSON *array, int which)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2334`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2334) `CJSON_PUBLIC(void) cJSON_DeleteItemFromArray(cJSON *array, int which)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2339`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2339) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromObject(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2346`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2346) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromObjectCaseSensitive(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2353`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2353) `CJSON_PUBLIC(void) cJSON_DeleteItemFromObject(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2358`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2358) `CJSON_PUBLIC(void) cJSON_DeleteItemFromObjectCaseSensitive(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2400`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2400) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemViaPointer(cJSON *const parent, cJSON *const item, cJSO...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2451`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2451) `CJSON_PUBLIC(cJSON_bool) cJSON_ReplaceItemInArray(cJSON *array, int which, cJSON *newitem)`
- `replace_item_in_object` (function) [`cJSON.c:2461`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2461) `static cJSON_bool replace_item_in_object(cJSON *object, const char *string, cJSON *replacement,
 ...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2486`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2486) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemInObject(cJSON *object, const char *string, cJSON *newi...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2492`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2492) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemInObjectCaseSensitive(cJSON *object, const char *string...`
- `CJSON_PUBLIC` (function) [`cJSON.c:2510`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2510) `CJSON_PUBLIC(cJSON *) cJSON_CreateTrue(void)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2521`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2521) `CJSON_PUBLIC(cJSON *) cJSON_CreateFalse(void)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2532`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2532) `CJSON_PUBLIC(cJSON *) cJSON_CreateBool(cJSON_bool boolean)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2543`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2543) `CJSON_PUBLIC(cJSON *) cJSON_CreateNumber(double num)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2568`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2568) `CJSON_PUBLIC(cJSON *) cJSON_CreateString(const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2585`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2585) `CJSON_PUBLIC(cJSON *) cJSON_CreateStringReference(const char *string)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2597`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2597) `CJSON_PUBLIC(cJSON *) cJSON_CreateObjectReference(const cJSON *child)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2609`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2609) `CJSON_PUBLIC(cJSON *) cJSON_CreateArrayReference(const cJSON *child)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2621`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2621) `CJSON_PUBLIC(cJSON *) cJSON_CreateRaw(const char *raw)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2638`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2638) `CJSON_PUBLIC(cJSON *) cJSON_CreateArray(void)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2649`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2649) `CJSON_PUBLIC(cJSON *) cJSON_CreateObject(void)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2702`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2702) `CJSON_PUBLIC(cJSON *) cJSON_CreateFloatArray(const float *numbers, int count)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2743`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2743) `CJSON_PUBLIC(cJSON *) cJSON_CreateDoubleArray(const double *numbers, int count)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2784`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2784) `CJSON_PUBLIC(cJSON *) cJSON_CreateStringArray(const char *const *strings, int count)`
- `cJSON_Duplicate_rec` (function) [`cJSON.c:2832`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2832) `cJSON *cJSON_Duplicate_rec(const cJSON *item, size_t depth, cJSON_bool recurse)`
- `skip_oneline_comment` (function) [`cJSON.c:2923`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2923) `static void skip_oneline_comment(char **input)`
- `skip_multiline_comment` (function) [`cJSON.c:2937`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2937) `static void skip_multiline_comment(char **input)`
- `minify_string` (function) [`cJSON.c:2951`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2951) `static void minify_string(char **input, char **output)`
- `CJSON_PUBLIC` (function) [`cJSON.c:2977`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L2977) `CJSON_PUBLIC(void) cJSON_Minify(char *json)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3027`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3027) `CJSON_PUBLIC(cJSON_bool) cJSON_IsInvalid(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3037`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3037) `CJSON_PUBLIC(cJSON_bool) cJSON_IsFalse(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3047`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3047) `CJSON_PUBLIC(cJSON_bool) cJSON_IsTrue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3057`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3057) `CJSON_PUBLIC(cJSON_bool) cJSON_IsBool(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3067`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3067) `CJSON_PUBLIC(cJSON_bool) cJSON_IsNull(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3077`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3077) `CJSON_PUBLIC(cJSON_bool) cJSON_IsNumber(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3087`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3087) `CJSON_PUBLIC(cJSON_bool) cJSON_IsString(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3097`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3097) `CJSON_PUBLIC(cJSON_bool) cJSON_IsArray(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3107`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3107) `CJSON_PUBLIC(cJSON_bool) cJSON_IsObject(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3117`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3117) `CJSON_PUBLIC(cJSON_bool) cJSON_IsRaw(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3127`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3127) `CJSON_PUBLIC(cJSON_bool)
cJSON_Compare(const cJSON *const a, const cJSON *const b, const cJSON_bo...`
- `cJSON_ArrayForEach` (function) [`cJSON.c:3214`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3214) `cJSON_ArrayForEach(a_element, a)`
- `cJSON_ArrayForEach` (function) [`cJSON.c:3230`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3230) `cJSON_ArrayForEach(b_element, b)` -- doing this twice, once on a and b to prevent true comparison if a subset of b * TODO: Do this the proper way, this...
- `CJSON_PUBLIC` (function) [`cJSON.c:3251`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3251) `CJSON_PUBLIC(void *) cJSON_malloc(size_t size)`
- `CJSON_PUBLIC` (function) [`cJSON.c:3256`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c#L3256) `CJSON_PUBLIC(void) cJSON_free(void *object)`

## cJSON.h
Imported by: [`beacon3.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon3.c), [`beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon5.c), [`beacon6.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon6.c), [`beacon_p2p.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/beacon_p2p.c), [`cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.c), [`gopher_beacon.c`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/gopher_beacon.c)
- `cJSON_Parse` (function) [`cJSON.h:152`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h#L152) `* cJSON_Parse (with cJSON_Delete) and cJSON_Print (with stdlib free, cJSON_Hooks.free_fn, or * cJSON_free as...`
- `cJSON_GetErrorPtr` (function) [`cJSON.h:161`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h#L161) `* a pointer to the error so will match cJSON_GetErrorPtr(). */ CJSON_PUBLIC(cJSON *) cJSON_ParseWithOpts(const char...`
- `that` (function) [`cJSON.h:247`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h#L247) `* that (item->type & cJSON_StringIsConst) is zero before writing to `item->string` */ CJSON_PUBLIC(cJSON_bool)...`
- `sensitive` (function) [`cJSON.h:286`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/cJSON.h#L286) `* sensitive (1) or case insensitive (0) */ CJSON_PUBLIC(cJSON_bool) cJSON_Compare(const cJSON *const a, const cJSON...`

## config/generate_parsers.py
- `load_schema` (function) [`config/generate_parsers.py:25`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L25) `def load_schema()`
- `c_type_from_schema` (function) [`config/generate_parsers.py:30`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L30) `def c_type_from_schema(prop, required)` -- Map JSON Schema type to C type.
- `c_field_name` (function) [`config/generate_parsers.py:48`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L48) `def c_field_name(json_name)` -- Convert JSON field name to C field name (snake_case).
- `generate_c_structs` (function) [`config/generate_parsers.py:53`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L53) `def generate_c_structs(schema)` -- Generate C struct definitions from schema.
- `generate_c_parser` (function) [`config/generate_parsers.py:136`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L136) `def generate_c_parser(schema)` -- Generate C parser implementation from schema.
- `generate_python_loader` (function) [`config/generate_parsers.py:465`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L465) `def generate_python_loader(schema)` -- Generate Python config loader from schema.
- `main` (function) [`config/generate_parsers.py:615`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/config/generate_parsers.py#L615) `def main()`

## contract_agent.py
- `run_cmd` (function) [`contract_agent.py:23`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L23) `def run_cmd(cmd, cwd)` -- Run a command and return (exit_code, stdout, stderr).
- `ensure_dir` (function) [`contract_agent.py:29`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L29) `def ensure_dir(path)`
- `git` (function) [`contract_agent.py:33`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L33) `def git()`
- `make_target` (function) [`contract_agent.py:37`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L37) `def make_target(target)`
- `extract_contracts` (function) [`contract_agent.py:41`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L41) `def extract_contracts(claude_content)` -- Extract contracts from CLAUDE.md (## Contract: Name headings).
- `write_spec` (function) [`contract_agent.py:62`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L62) `def write_spec(contract_name, body)` -- Write spec/<contract_name>.md with SDD template.
- `write_python_test` (function) [`contract_agent.py:96`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L96) `def write_python_test(contract_name, body)` -- Write a failing pytest test for the contract.
- `write_c_test` (function) [`contract_agent.py:141`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L141) `def write_c_test(contract_name, body)` -- Write a failing CMocka test for C components.
- `write_implementation_stub` (function) [`contract_agent.py:179`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L179) `def write_implementation_stub(contract_name)` -- Write minimal C implementation stub.
- `run_python_tests` (function) [`contract_agent.py:213`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L213) `def run_python_tests()` -- Run pytest and return True if all pass.
- `run_c_tests` (function) [`contract_agent.py:223`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L223) `def run_c_tests()` -- Run C tests via make test (assumes Makefile has C test targets).
- `run_mutation_testing` (function) [`contract_agent.py:233`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L233) `def run_mutation_testing()` -- Run mutation testing with mutmut (Python) and custom (C).
- `run_asan` (function) [`contract_agent.py:256`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L256) `def run_asan()` -- Run AddressSanitizer build and tests.
- `run_qa` (function) [`contract_agent.py:266`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L266) `def run_qa()` -- Run static analysis (cppcheck).
- `git_commit_and_branch` (function) [`contract_agent.py:275`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L275) `def git_commit_and_branch(contract_name)` -- Create a new branch, add changes, commit.
- `process_contract` (function) [`contract_agent.py:289`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L289) `def process_contract(contract_name, body)` -- Execute the full SDD+TDD+BDD workflow for a single contract.
- `main` (function) [`contract_agent.py:316`](https://github.com/grisuno/blacksandbeacon/blob/069cd0c48de9caa72cd07e2713d4a11577a51f07/contract_agent.py#L316) `def main()`


Next: [API_p2.md](Agent-API_p2)
