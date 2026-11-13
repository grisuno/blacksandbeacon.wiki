# c2

*Community 1 | 16 files | cohesion 1.00*

## Definition

This community groups 16 file(s) rooted at `tests` with dominant language py (cohesion 1.00). Central symbols: `C2State`, `Handler`, `TestBOFPathTraversalConfig`, `TestBOFPathTraversalMutationResistance`, `TestBOFPathTraversalServer`, `TestC2BeaconBOFIntegration`, `TestCertificatePinningCConfig`, `TestCertificatePinningConfig`. Core file: [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) (30 symbols). Documented purpose: Black Sand Beacon C2 Server  Gopher-style command and control server for Black Sand Beacon agents. Handles command queuing, result collection, and BOF distribut.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`c2/__init__.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/__init__.py) | py | utility | 0 | no |
| [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) | py | utility | 30 | yes |
| [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py) | py | infrastructure | 3 | yes |
| [`mutants/tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_http_e2e.py) | py | testing | 9 | yes |
| [`mutants/tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_server.py) | py | testing | 11 | yes |
| [`mutants/tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_certificate_pinning.py) | py | testing | 16 | yes |
| [`tests/test_bof_path_traversal.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_bof_path_traversal.py) | py | testing | 18 | yes |
| [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py) | py | testing | 10 | yes |
| [`tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_http_e2e.py) | py | testing | 9 | yes |
| [`tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_server.py) | py | testing | 11 | yes |
| [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py) | py | testing | 24 | yes |
| [`tests/test_crypto.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_crypto.py) | py | testing | 9 | yes |
| [`tests/test_hkdf_key_derivation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_hkdf_key_derivation.py) | py | testing | 19 | yes |
| [`tests/test_iv_generation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_iv_generation.py) | py | testing | 17 | yes |
| [`tests/test_replay_protection.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_replay_protection.py) | py | testing | 28 | yes |
| [`tests/test_stage.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_stage.py) | py | testing | 29 | yes |

## Key Symbols

- `load_runtime_config` (function, [`c2/server.py:68`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L68)) `def load_runtime_config()` - Load configuration from JSON file or use defaults.
- `compute_hmac` (function, [`c2/server.py:132`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L132)) `def compute_hmac(key, data)` - Compute HMAC-SHA256 for message authentication.
- `verify_hmac` (function, [`c2/server.py:137`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L137)) `def verify_hmac(key, data, signature)` - Verify HMAC-SHA256 signature.
- `encrypt_data` (function, [`c2/server.py:143`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L143)) `def encrypt_data(data, key, hmac_key, use_hmac)` - Encrypt data with AES-256-CFB and optional HMAC (legacy format without replay protection).
- `encrypt_data_replay` (function, [`c2/server.py:166`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L166)) `def encrypt_data_replay(data, key, counter, timestamp, hmac_key, use_hmac)` - Encrypt data with AES-256-CFB and replay protection (counter + timestamp).
- `decrypt_data` (function, [`c2/server.py:200`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L200)) `def decrypt_data(b64_data, key, hmac_key, use_hmac)` - Decrypt AES-256-CFB data with optional HMAC verification.
- `decrypt_data_replay` (function, [`c2/server.py:223`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L223)) `def decrypt_data_replay(b64_data, key, hmac_key, use_hmac, replay_window_seconds` - Decrypt AES-256-CFB data with replay protection (counter + timestamp).
- `hkdf_sha256` (function, [`c2/server.py:320`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L320)) `def hkdf_sha256(ikm, salt, info, length)` - RFC 5869 HKDF extract+expand. Pure stdlib so the server and the
- `stage_keys` (function, [`c2/server.py:332`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L332)) `def stage_keys(token)` - Derive the three staging XOR layers from the token.
- `xor_layer` (function, [`c2/server.py:338`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L338)) `def xor_layer(data, key)` - Apply one XOR layer with a repeating key.
- `stage_encode` (function, [`c2/server.py:344`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L344)) `def stage_encode(payload, token)` - Pack payload as base64 using token-derived XOR keys.
- `stage_decode` (function, [`c2/server.py:352`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L352)) `def stage_decode(body, token)` - Inverse of stage_encode (used by tests and the stager parity check).
- `stage_token_ok` (function, [`c2/server.py:363`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L363)) `def stage_token_ok(state, token)` - Constant-time token check; fail closed when no token configured.
- `handle_stage` (function, [`c2/server.py:371`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L371)) `def handle_stage(state, kind, token)` - Serve the beacon ELF or the config.json through the staging contract.
- `build_stage_oneliner` (function, [`c2/server.py:404`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L404)) `def build_stage_oneliner(cfg)` - Build the copy-paste stager one-liner for the current config.
- `copy_to_clipboard` (function, [`c2/server.py:421`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L421)) `def copy_to_clipboard(text)` - Copy text to the X11/Wayland clipboard; False if no tool exists.
- `C2State` (class, [`c2/server.py:444`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L444)) `class C2State` - Mutable state shared between request handlers.
- `__init__` (method, [`c2/server.py:447`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L447)) `def __init__(self, cfg)`
- `handle_get_command` (function, [`c2/server.py:460`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L460)) `def handle_get_command(state, selector)` - Dispatch beacon's polling GET request.
- `handle_report` (function, [`c2/server.py:484`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L484)) `def handle_report(state, b64_payload)` - Process beacon result report.
- `handle_bof` (function, [`c2/server.py:574`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L574)) `def handle_bof(state, name)` - Serve BOF file from upload directory with path traversal protection.
- `handle_request` (function, [`c2/server.py:612`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L612)) `def handle_request(state, selector)` - Route request to appropriate handler.
- `_is_http_line` (function, [`c2/server.py:675`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L675)) `def _is_http_line(line)` - True if `line` is an HTTP request line ("GET /path HTTP/1.1").
- `_is_http_request` (function, [`c2/server.py:681`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L681)) `def _is_http_request(raw)` - True if the first line looks like an HTTP request line.
- `_read_request` (function, [`c2/server.py:692`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L692)) `def _read_request(conn)` - Read one full request.
- `_http_response` (function, [`c2/server.py:740`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L740)) `def _http_response(body, status)`
- `serve_client` (function, [`c2/server.py:752`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L752)) `def serve_client(state, conn, addr)` - Handle individual client connection.
- `serve` (function, [`c2/server.py:782`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L782)) `def serve(cfg, state)` - Bind and accept loop. Blocks until interrupted.
- `command_injector` (function, [`c2/server.py:824`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L824)) `def command_injector(state)` - Interactive command injection REPL.
- `main` (function, [`c2/server.py:847`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L847)) `def main()` - Start C2 server.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 22
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [taint high] [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) -> [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) via `subprocess` (0 hops)
- [taint high] [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) -> [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py) via `subprocess` (1 hops)
- [taint high] [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py) -> [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py) via `subprocess` (0 hops)
- [taint high] [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py) -> [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py) via `subprocess` (1 hops)
- [taint high] [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py) -> [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) via `subprocess` (1 hops)
- [taint high] [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py) -> [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py) via `subprocess` (0 hops)
- [dataflow UNCHECKED_ALLOC] [`c2/server.py:784`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py#L784) `serve` `sock`: Result of allocator stored in `sock` is never checked against NULL.

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`c2/__init__.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/__init__.py))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py) still required, or can it be isolated?
- What would break if the most connected file in c2 changed?
- Should c2 be split, given cohesion 1.00?

## Sources

- [`c2/__init__.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/__init__.py)
- [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/c2/server.py)
- [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config_py.py)
- [`mutants/tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_http_e2e.py)
- [`mutants/tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_c2_server.py)
- [`mutants/tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/test_certificate_pinning.py)
- [`tests/test_bof_path_traversal.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_bof_path_traversal.py)
- [`tests/test_c2_beacon_bof_integration.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_beacon_bof_integration.py)
- [`tests/test_c2_http_e2e.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_http_e2e.py)
- [`tests/test_c2_server.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_c2_server.py)
- [`tests/test_certificate_pinning.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_certificate_pinning.py)
- [`tests/test_crypto.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_crypto.py)
- [`tests/test_hkdf_key_derivation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_hkdf_key_derivation.py)
- [`tests/test_iv_generation.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_iv_generation.py)
- [`tests/test_replay_protection.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_replay_protection.py)
- [`tests/test_stage.py`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/test_stage.py)
