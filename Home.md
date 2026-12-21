# Second Brain

*Last synthesized: 2026-12-20 | 193 files | 28 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/cJSON.h), `server.py`, [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/aes.h). Architecturally it is 4 layers, dominant utility (86 files) across 28 import-based communities. Recorded risk surface: 0 security findings and 0 dependency cycles.

Surprising tissue lives between include: cJSON, c2, bof/include: 4 extracted cross-community imports and 16 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (54% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 193 |
| Symbols | 1812 |
| Resolved imports | 112 |
| Languages | S, c, h, py, sh |
| Communities | 28 |
| Doc coverage | 54% (105/193 files) |
| Security findings | 0 |
| Estimated read cost | ~33314 tokens (chars/4, offline so $0) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target blacksandbeacon
```

## Concept Wiki

- [include: cJSON (23 files, cohesion 0.83)](community_0_include_cjson)
- [c2 (17 files, cohesion 1.00)](community_1_c2)
- [bof/include (8 files, cohesion 1.00)](community_2_bof_include)
- [include: aes (6 files, cohesion 0.62)](community_3_include_aes)
- [include: config (6 files, cohesion 0.83)](community_4_include_config)
- [include: bw_pipeline (4 files, cohesion 0.60)](community_5_include_bw_pipeline)
- [include: bw_stealth (4 files, cohesion 0.60)](community_6_include_bw_stealth)
- [mutants/src: async_i_o_for_beacon (3 files, cohesion 1.00)](community_7_mutants_src_async_i_o_for_beacon)
- [mutants/src: beacon_common.c_extraction (3 files, cohesion 1.00)](community_8_mutants_src_beacon_common_c_extraction)
- [mutants/src: beacon_heartbeat___health_endpoint (3 files, cohesion 1.00)](community_9_mutants_src_beacon_heartbeat_health_endpoint)
- [mutants/src: bof_api_versioning (3 files, cohesion 1.00)](community_10_mutants_src_bof_api_versioning)
- [mutants/src: bof_path_traversal_hardening (3 files, cohesion 1.00)](community_11_mutants_src_bof_path_traversal_hardening)
- [mutants/src: bof_streaming_(large_outputs) (3 files, cohesion 1.00)](community_12_mutants_src_bof_streaming_large_outputs)
- [mutants/src: c2_rest_api (3 files, cohesion 1.00)](community_13_mutants_src_c2_rest_api)
- [mutants/src: certificate_pinning___tofu (3 files, cohesion 1.00)](community_14_mutants_src_certificate_pinning_tofu)
- [mutants/src: command_execution_via_execve (3 files, cohesion 1.00)](community_15_mutants_src_command_execution_via_execve)
- [mutants/src: containerized_build_+_sbom (3 files, cohesion 1.00)](community_16_mutants_src_containerized_build_sbom)
- [mutants/src: hkdf_key_derivation (3 files, cohesion 1.00)](community_17_mutants_src_hkdf_key_derivation)
- [mutants/src: iv_generation_with_entropy_verification (3 files, cohesion 1.00)](community_18_mutants_src_iv_generation_with_entropy_verification)
- [mutants/src: mutation_testing_integration (3 files, cohesion 1.00)](community_19_mutants_src_mutation_testing_integration)
- [mutants/src: pre-commit_+_ci_hardening (3 files, cohesion 1.00)](community_20_mutants_src_pre_commit_ci_hardening)
- [mutants/src: replay_protection (3 files, cohesion 1.00)](community_21_mutants_src_replay_protection)
- [mutants/src: socks5___http_proxy_support (3 files, cohesion 1.00)](community_22_mutants_src_socks5_http_proxy_support)
- [mutants/src: structured_jsonl_logging (3 files, cohesion 1.00)](community_23_mutants_src_structured_jsonl_logging)
- [mutants/src: tls_client_certificate_authentication (3 files, cohesion 1.00)](community_24_mutants_src_tls_client_certificate_authentication)
- [mutants/src: unified_config_schema (3 files, cohesion 1.00)](community_25_mutants_src_unified_config_schema)
- [include: config_autogen (2 files, cohesion 1.00)](community_26_include_config_autogen)
- [orphans (66 files, cohesion 0.00)](community_27_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`cJSON.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/cJSON.h) | 30.0 |
| [`c2/server.py`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/c2/server.py) | 27.3 |
| [`aes.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/aes.h) | 22.1 |
| [`include/beacon_common.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/beacon_common.h) | 20.3 |
| [`include/cJSON.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/cJSON.c) | 16.5 |

## Strongest Connections

- 0 -> 5: depends_on (strength 0.9, EXTRACTED)
- 0 -> 6: depends_on (strength 0.9, EXTRACTED)
- 0 -> 3: depends_on (strength 0.9, EXTRACTED)
- 0 -> 4: depends_on (strength 0.9, EXTRACTED)
- 4 -> 26: duplicates (strength 0.55, INFERRED)
- 0 -> 2: shares_context (strength 0.5, INFERRED)
- 0 -> 7: shares_context (strength 0.5, INFERRED)
- 0 -> 8: shares_context (strength 0.5, INFERRED)
- 0 -> 9: shares_context (strength 0.5, INFERRED)
- 0 -> 10: shares_context (strength 0.5, INFERRED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
