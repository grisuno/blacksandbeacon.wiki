# API (page 3 of 3)
Previous: [API_p2.md](Agent-API_p2)

## mutants/tests/config_harness.c
Depends on: [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h)
- `main` (function) [`mutants/tests/config_harness.c:22`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/mutants/tests/config_harness.c#L22) `int main(void)`

## src/async_i_o_for_beacon.c
Depends on: [`include/async_i_o_for_beacon.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/async_i_o_for_beacon.h)
- `async_i_o_for_beacon_process` (function) [`src/async_i_o_for_beacon.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/async_i_o_for_beacon.c#L6) `bool async_i_o_for_beacon_process(void)`

## src/beacon_heartbeat___health_endpoint.c
Depends on: [`include/beacon_heartbeat___health_endpoint.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/beacon_heartbeat___health_endpoint.h)
- `beacon_heartbeat___health_endpoint_process` (function) [`src/beacon_heartbeat___health_endpoint.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/beacon_heartbeat___health_endpoint.c#L6) `bool beacon_heartbeat___health_endpoint_process(void)`

## src/bof_api_versioning.c
Depends on: [`include/bof_api_versioning.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_api_versioning.h)
- `bof_api_versioning_process` (function) [`src/bof_api_versioning.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/bof_api_versioning.c#L6) `bool bof_api_versioning_process(void)`

## src/bof_path_traversal_hardening.c
Depends on: [`include/bof_path_traversal_hardening.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/bof_path_traversal_hardening.h)
- `bof_path_traversal_hardening_process` (function) [`src/bof_path_traversal_hardening.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/bof_path_traversal_hardening.c#L6) `bool bof_path_traversal_hardening_process(void)`

## src/bof_streaming_(large_outputs).c
Depends on: `include/bof_streaming_(large_outputs).h`
- `bof_streaming_` (function) `src/bof_streaming_(large_outputs).c:6` `bool bof_streaming_(large_outputs)_process(void)`

## src/c2_rest_api.c
Depends on: [`include/c2_rest_api.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/c2_rest_api.h)
- `c2_rest_api_process` (function) [`src/c2_rest_api.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/c2_rest_api.c#L6) `bool c2_rest_api_process(void)`

## src/certificate_pinning___tofu.c
Depends on: [`include/certificate_pinning___tofu.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/certificate_pinning___tofu.h)
- `certificate_pinning___tofu_process` (function) [`src/certificate_pinning___tofu.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/certificate_pinning___tofu.c#L6) `bool certificate_pinning___tofu_process(void)`

## src/command_execution_via_execve.c
Depends on: [`include/command_execution_via_execve.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/command_execution_via_execve.h)
- `command_execution_via_execve_process` (function) [`src/command_execution_via_execve.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/command_execution_via_execve.c#L6) `bool command_execution_via_execve_process(void)`

## src/hkdf_key_derivation.c
Depends on: [`include/hkdf_key_derivation.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/hkdf_key_derivation.h)
- `hkdf_key_derivation_process` (function) [`src/hkdf_key_derivation.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/hkdf_key_derivation.c#L6) `bool hkdf_key_derivation_process(void)`

## src/iv_generation_with_entropy_verification.c
Depends on: [`include/iv_generation_with_entropy_verification.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/iv_generation_with_entropy_verification.h)
- `iv_generation_with_entropy_verification_process` (function) [`src/iv_generation_with_entropy_verification.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/iv_generation_with_entropy_verification.c#L6) `bool iv_generation_with_entropy_verification_process(void)`

## src/replay_protection.c
Depends on: [`include/replay_protection.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/replay_protection.h)
- `replay_protection_process` (function) [`src/replay_protection.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/replay_protection.c#L6) `bool replay_protection_process(void)`

## src/socks5___http_proxy_support.c
Depends on: [`include/socks5___http_proxy_support.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/socks5___http_proxy_support.h)
- `socks5___http_proxy_support_process` (function) [`src/socks5___http_proxy_support.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/socks5___http_proxy_support.c#L6) `bool socks5___http_proxy_support_process(void)`

## src/structured_jsonl_logging.c
Depends on: [`include/structured_jsonl_logging.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/structured_jsonl_logging.h)
- `structured_jsonl_logging_process` (function) [`src/structured_jsonl_logging.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/structured_jsonl_logging.c#L6) `bool structured_jsonl_logging_process(void)`

## src/tls_client_certificate_authentication.c
Depends on: [`include/tls_client_certificate_authentication.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/tls_client_certificate_authentication.h)
- `tls_client_certificate_authentication_process` (function) [`src/tls_client_certificate_authentication.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/tls_client_certificate_authentication.c#L6) `bool tls_client_certificate_authentication_process(void)`

## src/unified_config_schema.c
Depends on: [`include/unified_config_schema.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/unified_config_schema.h)
- `unified_config_schema_process` (function) [`src/unified_config_schema.c:6`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/src/unified_config_schema.c#L6) `bool unified_config_schema_process(void)`

## tests/config_harness.c
Depends on: [`include/config.h`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/include/config.h)
- `main` (function) [`tests/config_harness.c:24`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/tests/config_harness.c#L24) `int main(void)`

