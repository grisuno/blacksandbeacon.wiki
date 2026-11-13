# Subsystem: c2

## c2/__init__.py
- Layer: utility
- Language: py
- Imported by: [`mutants/tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_http_e2e.py), [`tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_http_e2e.py)

## c2/server.py
- Doc: Black Sand Beacon C2 Server  Gopher-style command and control server for Black Sand Beacon agents.
- Layer: utility
- Language: py
- Symbols:
  - `load_runtime_config` (function, line 68) `def load_runtime_config()`
  - `compute_hmac` (function, line 132) `def compute_hmac(key, data)`
  - `verify_hmac` (function, line 137) `def verify_hmac(key, data, signature)`
  - `encrypt_data` (function, line 143) `def encrypt_data(data, key, hmac_key, use_hmac)`
  - `encrypt_data_replay` (function, line 166) `def encrypt_data_replay(data, key, counter, timestamp, hmac_key, use_hmac)`
  - `decrypt_data` (function, line 200) `def decrypt_data(b64_data, key, hmac_key, use_hmac)`
  - `decrypt_data_replay` (function, line 223) `def decrypt_data_replay(b64_data, key, hmac_key, use_hmac, replay_window_seconds, last_seen_counter, client_id)`
  - `hkdf_sha256` (function, line 320) `def hkdf_sha256(ikm, salt, info, length)`
  - `stage_keys` (function, line 332) `def stage_keys(token)`
  - `xor_layer` (function, line 338) `def xor_layer(data, key)`
  - `stage_encode` (function, line 344) `def stage_encode(payload, token)`
  - `stage_decode` (function, line 352) `def stage_decode(body, token)`
  - `stage_token_ok` (function, line 363) `def stage_token_ok(state, token)`
  - `handle_stage` (function, line 371) `def handle_stage(state, kind, token)`
  - `build_stage_oneliner` (function, line 404) `def build_stage_oneliner(cfg)`
  - `copy_to_clipboard` (function, line 421) `def copy_to_clipboard(text)`
  - `C2State` (class, line 444) `class C2State`
  - `handle_get_command` (function, line 460) `def handle_get_command(state, selector)`
  - `handle_report` (function, line 484) `def handle_report(state, b64_payload)`
  - `handle_bof` (function, line 574) `def handle_bof(state, name)`
  - `handle_request` (function, line 612) `def handle_request(state, selector)`
  - `_is_http_line` (function, line 675) `def _is_http_line(line)`
  - `_is_http_request` (function, line 681) `def _is_http_request(raw)`
  - `_read_request` (function, line 692) `def _read_request(conn)`
  - `_http_response` (function, line 740) `def _http_response(body, status)`
  - `serve_client` (function, line 752) `def serve_client(state, conn, addr)`
  - `serve` (function, line 782) `def serve(cfg, state)`
  - `command_injector` (function, line 824) `def command_injector(state)`
  - `main` (function, line 847) `def main()`
  - `__init__` (method, line 447) `def __init__(self, cfg)`
- Depends on: [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py)
- Imported by: [`mutants/tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_server.py), [`tests/test_bof_path_traversal.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_bof_path_traversal.py), [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py), [`tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_http_e2e.py), [`tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_server.py), [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py), [`tests/test_crypto.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_crypto.py), [`tests/test_iv_generation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_iv_generation.py), [`tests/test_replay_protection.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_replay_protection.py), [`tests/test_stage.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_stage.py)

## c2/stage_oneliner.sh
- Doc: Black Sand Beacon diskless stager (Stage-0 one-liner).
- Layer: utility
- Language: sh

## c2/stage_payload.py
- Doc: Black Sand Beacon diskless stager.
- Layer: utility
- Language: py
- Symbols:
  - `hkdf_sha256` (function, line 37) `def hkdf_sha256(ikm, salt, info, length)`
  - `_fetch_and_decode` (function, line 48) `def _fetch_and_decode(url, token, path, tls_ctx)`
  - `main` (function, line 67) `def main()`
