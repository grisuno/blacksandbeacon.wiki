# API (page 2 of 3)
Previous: [API.md](Agent-API)

## include/bof_api_versioning.h
Imported by: [`mutants/src/bof_api_versioning.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/bof_api_versioning.c), [`src/bof_api_versioning.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/bof_api_versioning.c)
- `bof_api_versioning_process` (function) [`include/bof_api_versioning.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_api_versioning.h#L4) `bool bof_api_versioning_process(void);`

## include/bof_path_traversal_hardening.h
Imported by: [`mutants/src/bof_path_traversal_hardening.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/bof_path_traversal_hardening.c), [`src/bof_path_traversal_hardening.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/bof_path_traversal_hardening.c)
- `bof_path_traversal_hardening_process` (function) [`include/bof_path_traversal_hardening.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_path_traversal_hardening.h#L4) `bool bof_path_traversal_hardening_process(void);`

## include/bof_streaming_(large_outputs).h
Imported by: `mutants/src/bof_streaming_(large_outputs).c`, `src/bof_streaming_(large_outputs).c`
- `bof_streaming_` (function) `include/bof_streaming_(large_outputs).h:4` `bool bof_streaming_(large_outputs)_process(void);`

## include/c2_rest_api.h
Imported by: [`mutants/src/c2_rest_api.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/c2_rest_api.c), [`src/c2_rest_api.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/c2_rest_api.c)
- `c2_rest_api_process` (function) [`include/c2_rest_api.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/c2_rest_api.h#L4) `bool c2_rest_api_process(void);`

## include/cJSON.c
Depends on: [`include/cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.h)
- `CJSON_PUBLIC` (function) [`include/cJSON.c:96`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L96) `CJSON_PUBLIC(const char *) cJSON_GetErrorPtr(void)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:101`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L101) `CJSON_PUBLIC(char *) cJSON_GetStringValue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:111`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L111) `CJSON_PUBLIC(double) cJSON_GetNumberValue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:126`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L126) `CJSON_PUBLIC(const char *) cJSON_Version(void)`
- `case_insensitive_strcmp` (function) [`include/cJSON.c:135`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L135) `static int case_insensitive_strcmp(const unsigned char *string1, const unsigned char *string2)` -- /* This is a safeguard to prevent copy-pasters from using incompatible C and header files #if (CJSON_VERSION_MAJOR...
- `internal_malloc` (function) [`include/cJSON.c:167`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L167) `static void *CJSON_CDECL internal_malloc(size_t size)` -- } return tolower(*string1) - tolower(*string2); } typedef struct internal_hooks { void *(CJSON_CDECL...
- `internal_free` (function) [`include/cJSON.c:171`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L171) `static void CJSON_CDECL internal_free(void *pointer)`
- `internal_realloc` (function) [`include/cJSON.c:175`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L175) `static void *CJSON_CDECL internal_realloc(void *pointer, size_t size)`
- `cJSON_strdup` (function) [`include/cJSON.c:190`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L190) `static unsigned char *cJSON_strdup(const unsigned char *string, const internal_hooks *const hooks)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:211`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L211) `CJSON_PUBLIC(void) cJSON_InitHooks(cJSON_Hooks *hooks)`
- `cJSON_New_Item` (function) [`include/cJSON.c:243`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L243) `static cJSON *cJSON_New_Item(const internal_hooks *const hooks)` -- if (hooks->free_fn != NULL) { global_hooks.deallocate = hooks->free_fn; } /* use realloc only if both free and...
- `get_decimal_point` (function) [`include/cJSON.c:282`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L282) `static unsigned char get_decimal_point(void)` -- item->valuestring = NULL; } if (!(item->type & cJSON_StringIsConst) && (item->string != NULL)) {...
- `parse_number` (function) [`include/cJSON.c:311`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L311) `static cJSON_bool parse_number(cJSON *const item, parse_buffer *const input_buffer)` -- size_t depth; /* How deeply nested (in arrays/objects) is the input at the current offset. internal_hooks hooks; }...
- `ensure` (function) [`include/cJSON.c:497`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L497) `static unsigned char *ensure(printbuffer *const p, size_t needed)` -- } typedef struct { unsigned char *buffer; size_t length; size_t offset; size_t depth; /* current nesting depth (for...
- `update_offset` (function) [`include/cJSON.c:583`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L583) `static void update_offset(printbuffer *const buffer)` -- p->buffer = NULL; return NULL; } memcpy(newbuffer, p->buffer, p->offset + 1); p->hooks.deallocate(p->buffer); }...
- `compare_double` (function) [`include/cJSON.c:596`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L596) `static cJSON_bool compare_double(double a, double b)` -- /* calculate the new length of the string in a printbuffer and update the offset static void...
- `print_number` (function) [`include/cJSON.c:603`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L603) `static cJSON_bool print_number(const cJSON *const item, printbuffer *const output_buffer)` -- } buffer_pointer = buffer->buffer + buffer->offset; buffer->offset += strlen((const char *)buffer_pointer); } /*...
- `parse_hex4` (function) [`include/cJSON.c:673`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L673) `static unsigned parse_hex4(const unsigned char *const input)` -- output_pointer[i] = '.'; continue; } output_pointer[i] = number_buffer[i]; } output_pointer[i] = '\0'...
- `utf16_literal_to_utf8` (function) [`include/cJSON.c:710`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L710) `static unsigned char utf16_literal_to_utf8(const unsigned char *const input_pointer,
            ...` -- converts a UTF-16 literal to UTF-8 * A literal can be one or two sequences of the form \uXXXX
- `parse_string` (function) [`include/cJSON.c:832`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L832) `static cJSON_bool parse_string(cJSON *const item, parse_buffer *const input_buffer)` -- else { (*output_pointer)[0] = (unsigned char)(codepoint & 0x7F); } output_pointer += utf8_length; return...
- `print_string_ptr` (function) [`include/cJSON.c:964`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L964) `static cJSON_bool print_string_ptr(const unsigned char *const input,
                            ...` -- { input_buffer->hooks.deallocate(output); output = NULL; } if (input_pointer != NULL) { input_buffer->offset =...
- `print_string` (function) [`include/cJSON.c:1087`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1087) `static cJSON_bool print_string(const cJSON *const item, printbuffer *const p)` -- /* escape and print as unicode codepoint sprintf((char *)output_pointer, "u%04x", *input_pointer); output_pointer +=...
- `buffer_skip_whitespace` (function) [`include/cJSON.c:1101`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1101) `static parse_buffer *buffer_skip_whitespace(parse_buffer *const buffer)` -- static cJSON_bool print_string(const cJSON *const item, printbuffer *const p) { return print_string_ptr((unsigned...
- `skip_utf8_bom` (function) [`include/cJSON.c:1127`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1127) `static parse_buffer *skip_utf8_bom(parse_buffer *const buffer)` -- while (can_access_at_index(buffer, 0) && (buffer_at_offset(buffer)[0] <= 32)) { buffer->offset++; } if...
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1143`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1143) `CJSON_PUBLIC(cJSON *)
cJSON_ParseWithOpts(const char *value, const char **return_parse_end,
     ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1251`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1251) `CJSON_PUBLIC(cJSON *) cJSON_ParseWithLength(const char *value, size_t buffer_length)`
- `print` (function) [`include/cJSON.c:1258`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1258) `static unsigned char *print(const cJSON *const item, cJSON_bool format,
                         ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1333`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1333) `CJSON_PUBLIC(char *) cJSON_PrintUnformatted(const cJSON *item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1338`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1338) `CJSON_PUBLIC(char *) cJSON_PrintBuffered(const cJSON *item, int prebuffer, cJSON_bool fmt)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1369`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1369) `CJSON_PUBLIC(cJSON_bool)
cJSON_PrintPreallocated(cJSON *item, char *buffer, const int length, con...`
- `parse_value` (function) [`include/cJSON.c:1390`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1390) `static cJSON_bool parse_value(cJSON *const item, parse_buffer *const input_buffer)` -- return false; } p.buffer = (unsigned char *)buffer; p.length = (size_t)length; p.offset = 0; p.noalloc = true...
- `print_value` (function) [`include/cJSON.c:1450`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1450) `static cJSON_bool print_value(const cJSON *const item, printbuffer *const output_buffer)` -- if (can_access_at_index(input_buffer, 0) && (buffer_at_offset(input_buffer)[0] == '[')) { return parse_array(item...
- `parse_array` (function) [`include/cJSON.c:1524`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1524) `static cJSON_bool parse_array(cJSON *const item, parse_buffer *const input_buffer)` -- return print_string(item, output_buffer); case cJSON_Array: return print_array(item, output_buffer); case...
- `print_array` (function) [`include/cJSON.c:1621`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1621) `static cJSON_bool print_array(const cJSON *const item, printbuffer *const output_buffer)` -- input_buffer->offset++; return true; fail: if (head != NULL) { cJSON_Delete(head); } return false; } /* Render an...
- `parse_object` (function) [`include/cJSON.c:1683`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1683) `static cJSON_bool parse_object(cJSON *const item, parse_buffer *const input_buffer)` -- output_pointer = ensure(output_buffer, 2); if (output_pointer == NULL) { return false; } output_pointer++ = ']'...
- `print_object` (function) [`include/cJSON.c:1801`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1801) `static cJSON_bool print_object(const cJSON *const item, printbuffer *const output_buffer)` -- input_buffer->offset++; return true; fail: if (head != NULL) { cJSON_Delete(head); } return false; } /* Render an...
- `get_array_item` (function) [`include/cJSON.c:1937`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1937) `static cJSON *get_array_item(const cJSON *array, size_t index)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:1956`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1956) `CJSON_PUBLIC(cJSON *) cJSON_GetArrayItem(const cJSON *array, int index)`
- `get_object_item` (function) [`include/cJSON.c:1966`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L1966) `static cJSON *get_object_item(const cJSON *const object, const char *const name,
                ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2003`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2003) `CJSON_PUBLIC(cJSON *) cJSON_GetObjectItem(const cJSON *const object, const char *const string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2008`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2008) `CJSON_PUBLIC(cJSON *)
cJSON_GetObjectItemCaseSensitive(const cJSON *const object, const char *con...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2014`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2014) `CJSON_PUBLIC(cJSON_bool) cJSON_HasObjectItem(const cJSON *object, const char *string)`
- `suffix_object` (function) [`include/cJSON.c:2020`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2020) `static void suffix_object(cJSON *prev, cJSON *item)` -- } CJSON_PUBLIC(cJSON *) cJSON_GetObjectItemCaseSensitive(const cJSON *const object, const char *const string) {...
- `create_reference` (function) [`include/cJSON.c:2027`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2027) `static cJSON *create_reference(const cJSON *item, const internal_hooks *const hooks)` -- CJSON_PUBLIC(cJSON_bool) cJSON_HasObjectItem(const cJSON *object, const char *string) { return...
- `add_item_to_array` (function) [`include/cJSON.c:2048`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2048) `static cJSON_bool add_item_to_array(cJSON *array, cJSON *item)`
- `cast_away_const` (function) [`include/cJSON.c:2095`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2095) `static void *cast_away_const(const void *string)` -- /* Add item to array/object.
- `add_item_to_object` (function) [`include/cJSON.c:2104`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2104) `static cJSON_bool add_item_to_object(cJSON *const object, const char *const string,
             ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2143`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2143) `CJSON_PUBLIC(cJSON_bool) cJSON_AddItemToObject(cJSON *object, const char *string, cJSON *item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2154`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2154) `CJSON_PUBLIC(cJSON_bool) cJSON_AddItemReferenceToArray(cJSON *array, cJSON *item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2164`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2164) `CJSON_PUBLIC(cJSON_bool)
cJSON_AddItemReferenceToObject(cJSON *object, const char *string, cJSON ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2176`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2176) `CJSON_PUBLIC(cJSON *) cJSON_AddNullToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2188`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2188) `CJSON_PUBLIC(cJSON *) cJSON_AddTrueToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2200`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2200) `CJSON_PUBLIC(cJSON *) cJSON_AddFalseToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2212`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2212) `CJSON_PUBLIC(cJSON *)
cJSON_AddBoolToObject(cJSON *const object, const char *const name, const cJ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2225`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2225) `CJSON_PUBLIC(cJSON *)
cJSON_AddNumberToObject(cJSON *const object, const char *const name, const ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2238`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2238) `CJSON_PUBLIC(cJSON *)
cJSON_AddStringToObject(cJSON *const object, const char *const name, const ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2251`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2251) `CJSON_PUBLIC(cJSON *)
cJSON_AddRawToObject(cJSON *const object, const char *const name, const cha...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2264`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2264) `CJSON_PUBLIC(cJSON *) cJSON_AddObjectToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2276`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2276) `CJSON_PUBLIC(cJSON *) cJSON_AddArrayToObject(cJSON *const object, const char *const name)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2288`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2288) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemViaPointer(cJSON *parent, cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2324`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2324) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromArray(cJSON *array, int which)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2334`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2334) `CJSON_PUBLIC(void) cJSON_DeleteItemFromArray(cJSON *array, int which)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2339`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2339) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromObject(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2346`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2346) `CJSON_PUBLIC(cJSON *) cJSON_DetachItemFromObjectCaseSensitive(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2353`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2353) `CJSON_PUBLIC(void) cJSON_DeleteItemFromObject(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2358`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2358) `CJSON_PUBLIC(void) cJSON_DeleteItemFromObjectCaseSensitive(cJSON *object, const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2400`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2400) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemViaPointer(cJSON *const parent, cJSON *const item, cJSO...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2451`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2451) `CJSON_PUBLIC(cJSON_bool) cJSON_ReplaceItemInArray(cJSON *array, int which, cJSON *newitem)`
- `replace_item_in_object` (function) [`include/cJSON.c:2461`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2461) `static cJSON_bool replace_item_in_object(cJSON *object, const char *string, cJSON *replacement,
 ...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2486`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2486) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemInObject(cJSON *object, const char *string, cJSON *newi...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2492`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2492) `CJSON_PUBLIC(cJSON_bool)
cJSON_ReplaceItemInObjectCaseSensitive(cJSON *object, const char *string...`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2510`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2510) `CJSON_PUBLIC(cJSON *) cJSON_CreateTrue(void)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2521`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2521) `CJSON_PUBLIC(cJSON *) cJSON_CreateFalse(void)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2532`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2532) `CJSON_PUBLIC(cJSON *) cJSON_CreateBool(cJSON_bool boolean)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2543`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2543) `CJSON_PUBLIC(cJSON *) cJSON_CreateNumber(double num)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2568`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2568) `CJSON_PUBLIC(cJSON *) cJSON_CreateString(const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2585`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2585) `CJSON_PUBLIC(cJSON *) cJSON_CreateStringReference(const char *string)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2597`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2597) `CJSON_PUBLIC(cJSON *) cJSON_CreateObjectReference(const cJSON *child)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2609`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2609) `CJSON_PUBLIC(cJSON *) cJSON_CreateArrayReference(const cJSON *child)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2621`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2621) `CJSON_PUBLIC(cJSON *) cJSON_CreateRaw(const char *raw)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2638`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2638) `CJSON_PUBLIC(cJSON *) cJSON_CreateArray(void)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2649`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2649) `CJSON_PUBLIC(cJSON *) cJSON_CreateObject(void)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2702`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2702) `CJSON_PUBLIC(cJSON *) cJSON_CreateFloatArray(const float *numbers, int count)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2743`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2743) `CJSON_PUBLIC(cJSON *) cJSON_CreateDoubleArray(const double *numbers, int count)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2784`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2784) `CJSON_PUBLIC(cJSON *) cJSON_CreateStringArray(const char *const *strings, int count)`
- `cJSON_Duplicate_rec` (function) [`include/cJSON.c:2832`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2832) `cJSON *cJSON_Duplicate_rec(const cJSON *item, size_t depth, cJSON_bool recurse)`
- `skip_oneline_comment` (function) [`include/cJSON.c:2923`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2923) `static void skip_oneline_comment(char **input)`
- `skip_multiline_comment` (function) [`include/cJSON.c:2937`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2937) `static void skip_multiline_comment(char **input)`
- `minify_string` (function) [`include/cJSON.c:2951`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2951) `static void minify_string(char **input, char **output)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:2977`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L2977) `CJSON_PUBLIC(void) cJSON_Minify(char *json)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3027`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3027) `CJSON_PUBLIC(cJSON_bool) cJSON_IsInvalid(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3037`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3037) `CJSON_PUBLIC(cJSON_bool) cJSON_IsFalse(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3047`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3047) `CJSON_PUBLIC(cJSON_bool) cJSON_IsTrue(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3057`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3057) `CJSON_PUBLIC(cJSON_bool) cJSON_IsBool(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3067`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3067) `CJSON_PUBLIC(cJSON_bool) cJSON_IsNull(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3077`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3077) `CJSON_PUBLIC(cJSON_bool) cJSON_IsNumber(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3087`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3087) `CJSON_PUBLIC(cJSON_bool) cJSON_IsString(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3097`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3097) `CJSON_PUBLIC(cJSON_bool) cJSON_IsArray(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3107`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3107) `CJSON_PUBLIC(cJSON_bool) cJSON_IsObject(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3117`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3117) `CJSON_PUBLIC(cJSON_bool) cJSON_IsRaw(const cJSON *const item)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3127`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3127) `CJSON_PUBLIC(cJSON_bool)
cJSON_Compare(const cJSON *const a, const cJSON *const b, const cJSON_bo...`
- `cJSON_ArrayForEach` (function) [`include/cJSON.c:3214`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3214) `cJSON_ArrayForEach(a_element, a)`
- `cJSON_ArrayForEach` (function) [`include/cJSON.c:3230`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3230) `cJSON_ArrayForEach(b_element, b)` -- doing this twice, once on a and b to prevent true comparison if a subset of b * TODO: Do this the proper way, this...
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3251`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3251) `CJSON_PUBLIC(void *) cJSON_malloc(size_t size)`
- `CJSON_PUBLIC` (function) [`include/cJSON.c:3256`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c#L3256) `CJSON_PUBLIC(void) cJSON_free(void *object)`

## include/cJSON.h
Imported by: [`include/beacon_common.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/beacon_common.c), [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.c)
- `cJSON_Parse` (function) [`include/cJSON.h:152`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.h#L152) `* cJSON_Parse (with cJSON_Delete) and cJSON_Print (with stdlib free, cJSON_Hooks.free_fn, or * cJSON_free as...`
- `cJSON_GetErrorPtr` (function) [`include/cJSON.h:161`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.h#L161) `* a pointer to the error so will match cJSON_GetErrorPtr(). */ CJSON_PUBLIC(cJSON *) cJSON_ParseWithOpts(const char...`
- `that` (function) [`include/cJSON.h:247`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.h#L247) `* that (item->type & cJSON_StringIsConst) is zero before writing to `item->string` */ CJSON_PUBLIC(cJSON_bool)...`
- `sensitive` (function) [`include/cJSON.h:286`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/cJSON.h#L286) `* sensitive (1) or case insensitive (0) */ CJSON_PUBLIC(cJSON_bool) cJSON_Compare(const cJSON *const a, const cJSON...`

## include/certificate_pinning___tofu.h
Imported by: [`mutants/src/certificate_pinning___tofu.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/certificate_pinning___tofu.c), [`src/certificate_pinning___tofu.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/certificate_pinning___tofu.c)
- `certificate_pinning___tofu_process` (function) [`include/certificate_pinning___tofu.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/certificate_pinning___tofu.h#L4) `bool certificate_pinning___tofu_process(void);`

## include/command_execution_via_execve.h
Imported by: [`mutants/src/command_execution_via_execve.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/command_execution_via_execve.c), [`src/command_execution_via_execve.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/command_execution_via_execve.c)
- `command_execution_via_execve_process` (function) [`include/command_execution_via_execve.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/command_execution_via_execve.h#L4) `bool command_execution_via_execve_process(void);`

## include/config.c
Depends on: [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h)
- `slurp` (function) [`include/config.c:24`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L24) `static char *slurp(const char *path, size_t *out_len)` -- declared in the schema.
- `skip_ws` (function) [`include/config.c:56`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L56) `static const char *skip_ws(const char *p, const char *end)` -- } if (fread(buf, 1, (size_t)n, f) != (size_t)n) { fclose(f); free(buf); return NULL; } buf[n] = '\0'; fclose(f)...
- `read_string` (function) [`include/config.c:66`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L66) `static int read_string(const char **pp, const char *end, char *out, size_t outsz)` -- Read a JSON string starting at *pp (which must point at ").
- `read_int` (function) [`include/config.c:113`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L113) `static int read_int(const char **pp, const char *end, int *out)`
- `read_bool` (function) [`include/config.c:137`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L137) `static int read_bool(const char **pp, const char *end, int *out)`
- `expect` (function) [`include/config.c:156`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L156) `static int expect(const char **pp, const char *end, char c)` -- out = 1; pp = p + 4; return 1; } if ((end - p) >= 5 && !memcmp(p, "false", 5)) { out = 0; pp = p + 5; return 1; }...
- `find_matching_brace` (function) [`include/config.c:167`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L167) `static const char *find_matching_brace(const char *p, const char *end)` -- Find the byte position of the matching closing brace for the * opening { at *pp.
- `skip_value` (function) [`include/config.c:203`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L203) `static const char *skip_value(const char *p, const char *end)` -- Skip the next value at p (string, number, bool, null, object, array). * Returns the position just past the value, or...
- `hex_to_bytes` (function) [`include/config.c:269`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L269) `static int hex_to_bytes(const char *hex, uint8_t *out, size_t outlen)` -- if (c == 't') return p + 4; if (c == 'f') return p + 5; if (c == 'n') return p + 4; /* number while (p < end && (*p...
- `hmac_sha256` (function) [`include/config.c:292`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L292) `static void hmac_sha256(const uint8_t *key, size_t key_len, const uint8_t *data, size_t data_len,...`
- `hkdf_extract` (function) [`include/config.c:299`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L299) `static void hkdf_extract(const uint8_t *salt, size_t salt_len, const uint8_t *ikm, size_t ikm_len...`
- `hkdf_expand` (function) [`include/config.c:305`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L305) `static void hkdf_expand(const uint8_t *prk, size_t prk_len, const uint8_t *info, size_t info_len,...`
- `hkdf_sha256` (function) [`include/config.c:337`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L337) `static void hkdf_sha256(const uint8_t *ikm, size_t ikm_len, const uint8_t *salt, size_t salt_len,...`
- `derive_keys_from_master` (function) [`include/config.c:345`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L345) `static void derive_keys_from_master(bsb_config_t *cfg)`
- `parse_c2` (function) [`include/config.c:375`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L375) `static void parse_c2(const char *p, const char *end, bsb_config_t *cfg)` -- } uint8_t salt[] = HKDF_SALT; uint8_t info_enc[] = HKDF_INFO_ENC; uint8_t info_hmac[] = HKDF_INFO_HMAC...
- `parse_crypto` (function) [`include/config.c:419`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L419) `static void parse_crypto(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_timing` (function) [`include/config.c:474`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L474) `static void parse_timing(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_network` (function) [`include/config.c:518`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L518) `static void parse_network(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_bof` (function) [`include/config.c:586`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L586) `static void parse_bof(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_backoff` (function) [`include/config.c:620`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L620) `static void parse_backoff(const char *p, const char *end, bsb_config_t *cfg)`
- `bsb_config_load` (function) [`include/config.c:655`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L655) `int bsb_config_load(const char *path, bsb_config_t *cfg, char *err, size_t errlen)` -- } else { p = skip_value(p, end); if (!p) return; } p = skip_ws(p, end); if (p < end && *p == ',') p++; } } /*...
- `binary_dir` (function) [`include/config.c:798`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L798) `static const char *binary_dir(char *out, size_t outsz)` -- Return the directory the running binary lives in, or NULL if we cannot resolve it (e.g. on platforms without...
- `bsb_config_load_default` (function) [`include/config.c:820`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L820) `int bsb_config_load_default(bsb_config_t *cfg, char *err, size_t errlen)`
- `bsb_config_sleep_seconds` (function) [`include/config.c:853`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c#L853) `int bsb_config_sleep_seconds(const bsb_config_t *cfg)`

## include/config.h
Imported by: [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/beacon_common.h), [`include/config.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.c), [`mutants/tests/config_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/config_harness.c), [`tests/config_harness.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/config_harness.c), [`tests/test_certificate_pinning_c.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning_c.c), [`tests/test_hkdf_key_derivation_c.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_hkdf_key_derivation_c.c)
- `bsb_config_load` (function) [`include/config.h:89`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h#L89) `int bsb_config_load(const char *path, bsb_config_t *cfg, char *err, size_t errlen);` -- Load config from path.
- `bsb_config_load_default` (function) [`include/config.h:92`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h#L92) `int bsb_config_load_default(bsb_config_t *cfg, char *err, size_t errlen);` -- Load config from path.
- `bsb_config_sleep_seconds` (function) [`include/config.h:95`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h#L95) `int bsb_config_sleep_seconds(const bsb_config_t *cfg);` -- Load config from path.

## include/config_autogen.c
Depends on: [`include/config_autogen.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.h)
- `slurp` (function) [`include/config_autogen.c:16`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L16) `static char *slurp(const char *path, size_t *out_len)` -- Auto-generated C config parser from config/schema.json DO NOT EDIT MANUALLY - run config/generate_parsers.py to...
- `skip_ws` (function) [`include/config_autogen.c:34`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L34) `static const char *skip_ws(const char *p, const char *end)` -- fseek(f, 0, SEEK_END); long n = ftell(f); fseek(f, 0, SEEK_SET); if (n < 0) { fclose(f); return NULL; } char *buf =...
- `read_string` (function) [`include/config_autogen.c:40`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L40) `static int read_string(const char **pp, const char *end, char *out, size_t outsz)`
- `read_int` (function) [`include/config_autogen.c:68`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L68) `static int read_int(const char **pp, const char *end, int *out)`
- `read_bool` (function) [`include/config_autogen.c:85`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L85) `static int read_bool(const char **pp, const char *end, int *out)`
- `expect` (function) [`include/config_autogen.c:93`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L93) `static int expect(const char **pp, const char *end, char c)`
- `find_matching_brace` (function) [`include/config_autogen.c:101`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L101) `static const char *find_matching_brace(const char *p, const char *end)`
- `skip_value` (function) [`include/config_autogen.c:123`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L123) `static const char *skip_value(const char *p, const char *end)`
- `hex_to_bytes` (function) [`include/config_autogen.c:165`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L165) `static int hex_to_bytes(const char *hex, uint8_t *out, size_t outlen)` -- if (ch == '[') depth++; else if (ch == ']') { depth--; if (depth == 0) return p + 1; } p++; } return NULL; } if (c...
- `parse_c2` (function) [`include/config_autogen.c:177`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L177) `static void parse_c2(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_crypto` (function) [`include/config_autogen.c:206`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L206) `static void parse_crypto(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_timing` (function) [`include/config_autogen.c:227`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L227) `static void parse_timing(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_network` (function) [`include/config_autogen.c:260`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L260) `static void parse_network(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_bof` (function) [`include/config_autogen.c:300`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L300) `static void parse_bof(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_backoff` (function) [`include/config_autogen.c:325`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L325) `static void parse_backoff(const char *p, const char *end, bsb_config_t *cfg)`
- `parse_server` (function) [`include/config_autogen.c:350`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L350) `static void parse_server(const char *p, const char *end, bsb_config_t *cfg)`
- `bsb_config_load` (function) [`include/config_autogen.c:375`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c#L375) `int bsb_config_load(const char *path, bsb_config_t *cfg, char *err, size_t errlen)`

## include/config_autogen.h
Imported by: [`include/config_autogen.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.c)
- `bsb_config_load` (function) [`include/config_autogen.h:69`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.h#L69) `int bsb_config_load(const char *path, bsb_config_t *cfg, char *err, size_t errlen);` -- } bsb_server_t; typedef struct { bsb_c2_t c2; bsb_crypto_t crypto; bsb_timing_t timing; bsb_network_t network...
- `bsb_config_load_default` (function) [`include/config_autogen.h:72`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.h#L72) `int bsb_config_load_default(bsb_config_t *cfg, char *err, size_t errlen);` -- bsb_c2_t c2; bsb_crypto_t crypto; bsb_timing_t timing; bsb_network_t network; bsb_bof_t bof; bsb_backoff_t backoff...
- `bsb_config_sleep_seconds` (function) [`include/config_autogen.h:75`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_autogen.h#L75) `int bsb_config_sleep_seconds(const bsb_config_t *cfg);` -- bsb_network_t network; bsb_bof_t bof; bsb_backoff_t backoff; bsb_server_t server; char path[512]; } bsb_config_t; /*...

## include/config_py.py
Imported by: [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py), [`mutants/tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_certificate_pinning.py), [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py), [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py), [`tests/test_hkdf_key_derivation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_hkdf_key_derivation.py), [`tests/test_iv_generation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_iv_generation.py), [`tests/test_replay_protection.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_replay_protection.py), [`tests/test_runtime_random.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_runtime_random.py)
- `load_config` (function) [`include/config_py.py:94`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py#L94) `def load_config(path)` -- Load and validate a BSB config file.

## include/config_py_autogen.py
- `load_config` (function) [`include/config_py_autogen.py:89`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py_autogen.py#L89) `def load_config(path)` -- Load and validate a BSB config file.

## include/hkdf_key_derivation.h
Imported by: [`mutants/src/hkdf_key_derivation.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/hkdf_key_derivation.c), [`src/hkdf_key_derivation.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/hkdf_key_derivation.c)
- `hkdf_key_derivation_process` (function) [`include/hkdf_key_derivation.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/hkdf_key_derivation.h#L4) `bool hkdf_key_derivation_process(void);`

## include/iv_generation_with_entropy_verification.h
Imported by: [`mutants/src/iv_generation_with_entropy_verification.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/iv_generation_with_entropy_verification.c), [`src/iv_generation_with_entropy_verification.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/iv_generation_with_entropy_verification.c)
- `iv_generation_with_entropy_verification_process` (function) [`include/iv_generation_with_entropy_verification.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/iv_generation_with_entropy_verification.h#L4) `bool iv_generation_with_entropy_verification_process(void);`

## include/replay_protection.h
Imported by: [`mutants/src/replay_protection.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/replay_protection.c), [`src/replay_protection.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/replay_protection.c)
- `replay_protection_process` (function) [`include/replay_protection.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/replay_protection.h#L4) `bool replay_protection_process(void);`

## include/socks5___http_proxy_support.h
Imported by: [`mutants/src/socks5___http_proxy_support.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/socks5___http_proxy_support.c), [`src/socks5___http_proxy_support.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/socks5___http_proxy_support.c)
- `socks5___http_proxy_support_process` (function) [`include/socks5___http_proxy_support.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/socks5___http_proxy_support.h#L4) `bool socks5___http_proxy_support_process(void);`

## include/structured_jsonl_logging.h
Imported by: [`mutants/src/structured_jsonl_logging.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/structured_jsonl_logging.c), [`src/structured_jsonl_logging.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/structured_jsonl_logging.c)
- `structured_jsonl_logging_process` (function) [`include/structured_jsonl_logging.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/structured_jsonl_logging.h#L4) `bool structured_jsonl_logging_process(void);`

## include/tls_client_certificate_authentication.h
Imported by: [`mutants/src/tls_client_certificate_authentication.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/tls_client_certificate_authentication.c), [`src/tls_client_certificate_authentication.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/tls_client_certificate_authentication.c)
- `tls_client_certificate_authentication_process` (function) [`include/tls_client_certificate_authentication.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/tls_client_certificate_authentication.h#L4) `bool tls_client_certificate_authentication_process(void);`

## include/unified_config_schema.h
Imported by: [`mutants/src/unified_config_schema.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/unified_config_schema.c), [`src/unified_config_schema.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/unified_config_schema.c)
- `unified_config_schema_process` (function) [`include/unified_config_schema.h:4`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/unified_config_schema.h#L4) `bool unified_config_schema_process(void);`

## issudo.c
- `BeaconPrintf` (function) [`issudo.c:10`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L10) `extern void BeaconPrintf(int, const char *, ...);` -- Símbolos del beacon
- `BeaconOutput` (function) [`issudo.c:11`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L11) `extern void BeaconOutput(int, const char *, int);`
- `syscall3` (function) [`issudo.c:22`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L22) `static inline long syscall3(long n, long a1, long a2, long a3)` -- Wrappers
- `syscall1` (function) [`issudo.c:32`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L32) `static inline long syscall1(long n, long a1)`
- `strcmp` (function) [`issudo.c:40`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L40) `static int strcmp(const char *s1, const char *s2)` -- strcmp mínimo (necesario para comparar strings)
- `get_username_from_uid` (function) [`issudo.c:51`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L51) `static int get_username_from_uid(long uid, char *buf, int buf_size)` -- Obtener username desde /etc/passwd (sin libc)
- `go` (function) [`issudo.c:121`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/issudo.c#L121) `void go(char *args, int alen)`

## legacy/beacon3.c
- `BeaconPrintf` (function) [`legacy/beacon3.c:196`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L196) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`legacy/beacon3.c:213`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L213) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/beacon3.c:227`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L227) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`legacy/beacon3.c:268`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L268) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`legacy/beacon3.c:286`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L286) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`legacy/beacon3.c:324`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L324) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`legacy/beacon3.c:342`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L342) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`legacy/beacon3.c:436`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L436) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`legacy/beacon3.c:454`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L454) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/beacon3.c:480`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L480) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`legacy/beacon3.c:514`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L514) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/beacon3.c:550`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L550) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`legacy/beacon3.c:576`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L576) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`legacy/beacon3.c:584`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L584) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`legacy/beacon3.c:1083`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L1083) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`legacy/beacon3.c:1118`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L1118) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`legacy/beacon3.c:1141`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L1141) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`legacy/beacon3.c:1187`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon3.c#L1187) `int main()` -- === MAIN ===

## legacy/beacon5.c
- `BeaconPrintf` (function) [`legacy/beacon5.c:239`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L239) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`legacy/beacon5.c:256`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L256) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/beacon5.c:270`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L270) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`legacy/beacon5.c:311`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L311) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`legacy/beacon5.c:329`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L329) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`legacy/beacon5.c:367`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L367) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`legacy/beacon5.c:385`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L385) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`legacy/beacon5.c:479`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L479) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`legacy/beacon5.c:497`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L497) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/beacon5.c:523`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L523) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`legacy/beacon5.c:557`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L557) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/beacon5.c:593`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L593) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`legacy/beacon5.c:619`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L619) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`legacy/beacon5.c:627`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L627) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`legacy/beacon5.c:1126`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1126) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`legacy/beacon5.c:1161`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1161) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`legacy/beacon5.c:1184`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1184) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `mesh_mark_seen` (function) [`legacy/beacon5.c:1231`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1231) `void mesh_mark_seen(const char *msg_id)`
- `mesh_is_seen` (function) [`legacy/beacon5.c:1240`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1240) `int mesh_is_seen(const char *msg_id)`
- `mesh_add_peer` (function) [`legacy/beacon5.c:1255`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1255) `void mesh_add_peer(const char *ip, int port)`
- `mesh_cleanup_peers` (function) [`legacy/beacon5.c:1283`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1283) `void mesh_cleanup_peers()`
- `mesh_send_to_peer` (function) [`legacy/beacon5.c:1300`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1300) `int mesh_send_to_peer(const char *ip, int port, const mesh_msg_t *msg)`
- `mesh_propagate` (function) [`legacy/beacon5.c:1324`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1324) `void mesh_propagate(const char *command)`
- `mesh_discovery_thread` (function) [`legacy/beacon5.c:1356`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1356) `void *mesh_discovery_thread(void *arg)`
- `mesh_listener_thread` (function) [`legacy/beacon5.c:1447`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1447) `void *mesh_listener_thread(void *arg)`
- `mesh_send_message` (function) [`legacy/beacon5.c:1667`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1667) `void mesh_send_message(int type, const char *target, const char *payload)`
- `main` (function) [`legacy/beacon5.c:1702`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c#L1702) `int main(int argc, char **argv)` -- === MAIN ===

## legacy/beacon6.c
- `delay_ms` (function) [`legacy/beacon6.c:197`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L197) `static void delay_ms(int ms)` -- sleep ofuscated using poll
- `is_prime` (function) [`legacy/beacon6.c:204`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L204) `static unsigned int is_prime(unsigned int x)` -- -- Lógica de números primos (sin cambios esenciales) ---
- `get_nth_prime_limited` (function) [`legacy/beacon6.c:224`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L224) `static unsigned int get_nth_prime_limited(unsigned int n)` -- if ((x & 1) == 0) return 0; /* even > 2 unsigned int d = 3; while (d * d <= x) { if (x % d == 0) return 0; d += 2; }...
- `portable_rand_19k_29k` (function) [`legacy/beacon6.c:253`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L253) `static unsigned int portable_rand_19k_29k(void)`
- `BeaconPrintf` (function) [`legacy/beacon6.c:266`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L266) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`legacy/beacon6.c:283`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L283) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/beacon6.c:297`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L297) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`legacy/beacon6.c:338`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L338) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`legacy/beacon6.c:356`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L356) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`legacy/beacon6.c:394`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L394) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `https_request` (function) [`legacy/beacon6.c:412`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L412) `char *https_request(const char *url, const char *method, const char *post_data)` -- === HTTPS REQUEST ===
- `base64_encode` (function) [`legacy/beacon6.c:506`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L506) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`legacy/beacon6.c:524`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L524) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/beacon6.c:550`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L550) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`legacy/beacon6.c:584`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L584) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/beacon6.c:620`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L620) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`legacy/beacon6.c:646`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L646) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`legacy/beacon6.c:654`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L654) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`legacy/beacon6.c:1153`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L1153) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`legacy/beacon6.c:1188`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L1188) `unsigned char *download_bof(const char *url, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`legacy/beacon6.c:1211`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L1211) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`legacy/beacon6.c:1257`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon6.c#L1257) `int main()` -- === MAIN ===

## legacy/beacon_p2p.c
- `BeaconDataParse` (function) [`legacy/beacon_p2p.c:93`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L93) `void BeaconDataParse(datap *parser, char *buffer, int size)`
- `BeaconDataPtr` (function) [`legacy/beacon_p2p.c:100`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L100) `char *BeaconDataPtr(datap *parser, int size)`
- `BeaconDataInt` (function) [`legacy/beacon_p2p.c:110`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L110) `int BeaconDataInt(datap *parser)`
- `BeaconDataShort` (function) [`legacy/beacon_p2p.c:118`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L118) `short BeaconDataShort(datap *parser)`
- `BeaconDataLength` (function) [`legacy/beacon_p2p.c:126`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L126) `int BeaconDataLength(datap *parser)`
- `BeaconDataExtract` (function) [`legacy/beacon_p2p.c:131`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L131) `char *BeaconDataExtract(datap *parser, int *size)`
- `BeaconPrintf` (function) [`legacy/beacon_p2p.c:142`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L142) `void BeaconPrintf(int type, const char *fmt, ...)`
- `BeaconOutput` (function) [`legacy/beacon_p2p.c:159`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L159) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/beacon_p2p.c:278`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L278) `static void *create_trampoline(void *target)`
- `cleanup_trampolines` (function) [`legacy/beacon_p2p.c:309`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L309) `static void cleanup_trampolines(void)`
- `get_or_create_trampoline` (function) [`legacy/beacon_p2p.c:323`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L323) `static void *get_or_create_trampoline(void *target)`
- `page_align` (function) [`legacy/beacon_p2p.c:350`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L350) `static size_t page_align(size_t size)`
- `RunELF` (function) [`legacy/beacon_p2p.c:358`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L358) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `WriteMemoryCallback` (function) [`legacy/beacon_p2p.c:683`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L683) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)`
- `https_request` (function) [`legacy/beacon_p2p.c:707`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L707) `char *https_request(const char *url, const char *method, const char *post_data)`
- `base64_encode` (function) [`legacy/beacon_p2p.c:763`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L763) `char *base64_encode(const unsigned char *input, int len)`
- `base64_decode` (function) [`legacy/beacon_p2p.c:780`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L780) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/beacon_p2p.c:802`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L802) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `aes256_cfb_decrypt` (function) [`legacy/beacon_p2p.c:832`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L832) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/beacon_p2p.c:866`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L866) `char *exec_cmd(const char *cmd, int *out_len)`
- `get_local_ips` (function) [`legacy/beacon_p2p.c:891`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L891) `char *get_local_ips()`
- `download_bof` (function) [`legacy/beacon_p2p.c:925`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L925) `unsigned char *download_bof(const char *url, size_t *out_size)`
- `run_bof_and_capture` (function) [`legacy/beacon_p2p.c:939`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L939) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...`
- `add_peer` (function) [`legacy/beacon_p2p.c:965`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L965) `void add_peer(struct in_addr ip, int port, const char *id)`
- `peer_discovery_thread` (function) [`legacy/beacon_p2p.c:992`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L992) `void *peer_discovery_thread(void *arg)`
- `handle_peer_connection` (function) [`legacy/beacon_p2p.c:1032`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1032) `void *handle_peer_connection(void *arg)`
- `peer_server_thread` (function) [`legacy/beacon_p2p.c:1130`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1130) `void *peer_server_thread(void *arg)`
- `send_to_peer` (function) [`legacy/beacon_p2p.c:1153`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1153) `char *send_to_peer(peer_t *peer, const char *data, int *out_len)`
- `send_to_c2_or_peer` (function) [`legacy/beacon_p2p.c:1197`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1197) `char *send_to_c2_or_peer(const char *url, const char *method, const char *data, int *out_len)`
- `execute_generic_command` (function) [`legacy/beacon_p2p.c:1231`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1231) `char *execute_generic_command(const char *cmd, int *out_len)`
- `main` (function) [`legacy/beacon_p2p.c:1276`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon_p2p.c#L1276) `int main()`

## legacy/gopher_beacon.c
- `BeaconPrintf` (function) [`legacy/gopher_beacon.c:193`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L193) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`legacy/gopher_beacon.c:210`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L210) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/gopher_beacon.c:224`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L224) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`legacy/gopher_beacon.c:265`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L265) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`legacy/gopher_beacon.c:283`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L283) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`legacy/gopher_beacon.c:321`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L321) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `gopher_request` (function) [`legacy/gopher_beacon.c:339`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L339) `char *gopher_request(const char *host, int port, const char *selector, const char *method,
      ...` -- === GOPHER REQUEST () ===
- `base64_encode` (function) [`legacy/gopher_beacon.c:422`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L422) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`legacy/gopher_beacon.c:440`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L440) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/gopher_beacon.c:466`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L466) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`legacy/gopher_beacon.c:500`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L500) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/gopher_beacon.c:536`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L536) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`legacy/gopher_beacon.c:573`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L573) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`legacy/gopher_beacon.c:581`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L581) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`legacy/gopher_beacon.c:1080`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L1080) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`legacy/gopher_beacon.c:1115`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L1115) `unsigned char *download_bof(const char *bof_selector, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`legacy/gopher_beacon.c:1147`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L1147) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`legacy/gopher_beacon.c:1193`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/gopher_beacon.c#L1193) `int main()` -- === MAIN ===

## legacy/v1_gopher_beacon.c
- `BeaconPrintf` (function) [`legacy/v1_gopher_beacon.c:193`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L193) `void BeaconPrintf(int type, const char *fmt, ...)` -- === BEACON API ===
- `BeaconOutput` (function) [`legacy/v1_gopher_beacon.c:210`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L210) `void BeaconOutput(int type, const char *data, int len)`
- `create_trampoline` (function) [`legacy/v1_gopher_beacon.c:224`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L224) `static void *create_trampoline(void *target)` -- === CRATE TRAPOLINE ===
- `cleanup_trampolines` (function) [`legacy/v1_gopher_beacon.c:265`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L265) `static void cleanup_trampolines(void)` -- === CLEAN TRAMPOLINE ===
- `get_or_create_trampoline` (function) [`legacy/v1_gopher_beacon.c:283`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L283) `static void *get_or_create_trampoline(void *target)`
- `WriteMemoryCallback` (function) [`legacy/v1_gopher_beacon.c:321`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L321) `static size_t WriteMemoryCallback(void *contents, size_t size, size_t nmemb, void *userp)` -- === CURL WRITE CALLBACK ===
- `gopher_request` (function) [`legacy/v1_gopher_beacon.c:339`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L339) `char *gopher_request(const char *host, int port, const char *selector, const char *method,
      ...` -- === GOPHER REQUEST () ===
- `base64_encode` (function) [`legacy/v1_gopher_beacon.c:422`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L422) `char *base64_encode(const unsigned char *input, int len)` -- === BASE64 ===
- `base64_decode` (function) [`legacy/v1_gopher_beacon.c:440`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L440) `unsigned char *base64_decode(const char *input, int *len)`
- `aes256_cfb_encrypt` (function) [`legacy/v1_gopher_beacon.c:466`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L466) `unsigned char *aes256_cfb_encrypt(const unsigned char *key, const unsigned char *iv,
            ...` -- === AES CFB ===
- `aes256_cfb_decrypt` (function) [`legacy/v1_gopher_beacon.c:500`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L500) `unsigned char *aes256_cfb_decrypt(const unsigned char *key, const unsigned char *iv,
            ...`
- `exec_cmd` (function) [`legacy/v1_gopher_beacon.c:536`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L536) `char *exec_cmd(const char *cmd, int *out_len)` -- === EXEC CMD ===
- `page_align` (function) [`legacy/v1_gopher_beacon.c:573`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L573) `static size_t page_align(size_t size)` -- === Función auxiliar: alinear al tamaño de página ===
- `RunELF` (function) [`legacy/v1_gopher_beacon.c:581`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L581) `int RunELF(const char *functionname, unsigned char *elf_data, uint32_t filesize,
           unsig...`
- `get_local_ips` (function) [`legacy/v1_gopher_beacon.c:1080`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L1080) `char *get_local_ips()` -- === GET LOCAL IPs ===
- `download_bof` (function) [`legacy/v1_gopher_beacon.c:1115`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L1115) `unsigned char *download_bof(const char *bof_selector, size_t *out_size)` -- === DOWNLOAD BOF ===
- `run_bof_and_capture` (function) [`legacy/v1_gopher_beacon.c:1147`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L1147) `char *run_bof_and_capture(unsigned char *elf_data, uint32_t filesize, char *args, int arglen,
   ...` -- === RUN BOF AND CAPTURE ===
- `main` (function) [`legacy/v1_gopher_beacon.c:1193`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/v1_gopher_beacon.c#L1193) `int main()` -- === MAIN ===

## mutants/src/async_i_o_for_beacon.c
Depends on: [`include/async_i_o_for_beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/async_i_o_for_beacon.h)
- `async_i_o_for_beacon_process` (function) [`mutants/src/async_i_o_for_beacon.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/async_i_o_for_beacon.c#L6) `bool async_i_o_for_beacon_process(void)`

## mutants/src/beacon_heartbeat___health_endpoint.c
Depends on: [`include/beacon_heartbeat___health_endpoint.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/beacon_heartbeat___health_endpoint.h)
- `beacon_heartbeat___health_endpoint_process` (function) [`mutants/src/beacon_heartbeat___health_endpoint.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/beacon_heartbeat___health_endpoint.c#L6) `bool beacon_heartbeat___health_endpoint_process(void)`

## mutants/src/bof_api_versioning.c
Depends on: [`include/bof_api_versioning.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_api_versioning.h)
- `bof_api_versioning_process` (function) [`mutants/src/bof_api_versioning.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/bof_api_versioning.c#L6) `bool bof_api_versioning_process(void)`

## mutants/src/bof_path_traversal_hardening.c
Depends on: [`include/bof_path_traversal_hardening.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_path_traversal_hardening.h)
- `bof_path_traversal_hardening_process` (function) [`mutants/src/bof_path_traversal_hardening.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/bof_path_traversal_hardening.c#L6) `bool bof_path_traversal_hardening_process(void)`

## mutants/src/bof_streaming_(large_outputs).c
Depends on: `include/bof_streaming_(large_outputs).h`
- `bof_streaming_` (function) `mutants/src/bof_streaming_(large_outputs).c:6` `bool bof_streaming_(large_outputs)_process(void)`

## mutants/src/c2_rest_api.c
Depends on: [`include/c2_rest_api.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/c2_rest_api.h)
- `c2_rest_api_process` (function) [`mutants/src/c2_rest_api.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/c2_rest_api.c#L6) `bool c2_rest_api_process(void)`

## mutants/src/certificate_pinning___tofu.c
Depends on: [`include/certificate_pinning___tofu.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/certificate_pinning___tofu.h)
- `certificate_pinning___tofu_process` (function) [`mutants/src/certificate_pinning___tofu.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/certificate_pinning___tofu.c#L6) `bool certificate_pinning___tofu_process(void)`

## mutants/src/command_execution_via_execve.c
Depends on: [`include/command_execution_via_execve.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/command_execution_via_execve.h)
- `command_execution_via_execve_process` (function) [`mutants/src/command_execution_via_execve.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/command_execution_via_execve.c#L6) `bool command_execution_via_execve_process(void)`

## mutants/src/hkdf_key_derivation.c
Depends on: [`include/hkdf_key_derivation.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/hkdf_key_derivation.h)
- `hkdf_key_derivation_process` (function) [`mutants/src/hkdf_key_derivation.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/hkdf_key_derivation.c#L6) `bool hkdf_key_derivation_process(void)`

## mutants/src/iv_generation_with_entropy_verification.c
Depends on: [`include/iv_generation_with_entropy_verification.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/iv_generation_with_entropy_verification.h)
- `iv_generation_with_entropy_verification_process` (function) [`mutants/src/iv_generation_with_entropy_verification.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/iv_generation_with_entropy_verification.c#L6) `bool iv_generation_with_entropy_verification_process(void)`

## mutants/src/replay_protection.c
Depends on: [`include/replay_protection.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/replay_protection.h)
- `replay_protection_process` (function) [`mutants/src/replay_protection.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/replay_protection.c#L6) `bool replay_protection_process(void)`

## mutants/src/socks5___http_proxy_support.c
Depends on: [`include/socks5___http_proxy_support.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/socks5___http_proxy_support.h)
- `socks5___http_proxy_support_process` (function) [`mutants/src/socks5___http_proxy_support.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/socks5___http_proxy_support.c#L6) `bool socks5___http_proxy_support_process(void)`

## mutants/src/structured_jsonl_logging.c
Depends on: [`include/structured_jsonl_logging.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/structured_jsonl_logging.h)
- `structured_jsonl_logging_process` (function) [`mutants/src/structured_jsonl_logging.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/structured_jsonl_logging.c#L6) `bool structured_jsonl_logging_process(void)`

## mutants/src/tls_client_certificate_authentication.c
Depends on: [`include/tls_client_certificate_authentication.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/tls_client_certificate_authentication.h)
- `tls_client_certificate_authentication_process` (function) [`mutants/src/tls_client_certificate_authentication.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/tls_client_certificate_authentication.c#L6) `bool tls_client_certificate_authentication_process(void)`

## mutants/src/unified_config_schema.c
Depends on: [`include/unified_config_schema.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/unified_config_schema.h)
- `unified_config_schema_process` (function) [`mutants/src/unified_config_schema.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/src/unified_config_schema.c#L6) `bool unified_config_schema_process(void)`


Next: [API_p3.md](Agent-API_p3)
