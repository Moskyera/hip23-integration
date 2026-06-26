# HIP-23 Integration Tests

Integration and property tests for [HIP-23: Istanbul DeFi Application Patterns](https://github.com/hacash/doc/tree/main/HIP/protocol/hip-23).

Per Hacash maintainer guidance, comprehensive functional tests live here  not in `hacash/fullnodedev`.

## Specification

- Docs: [hacash/doc/HIP/protocol/hip-23](https://github.com/hacash/doc/tree/main/HIP/protocol/hip-23)
- Depends on: [hacash/fullnodedev](https://github.com/hacash/fullnodedev) (Istanbul @ height `765432`)

## Test gate

```bash
cargo test hip23_ -- --nocapture
```

**87 named tests** + 9 proptest properties (64 cases each).

## Suites

| File | Focus |
|------|-------|
| `hip23_pattern_regression.rs` | P1–P5 happy path |
| `hip23_pattern_adversarial.rs` | Fault/revert edge cases |
| `hip23_pattern_stress.rs` | Load / sequencing stress |
| `hip23_production_path.rs` | `fast_sync=false` smoke |
| `hip23_audit_strict.rs` | Strict-path adversarial |
| `hip23_chain_integration.rs` | Fork/merge semantics |
| `hip23_tex_replay.rs` | TEX wire replay |
| `hip23_guard_error_codes.rs` | Stable error classifier |
| `hip23_proptest.rs` | Property-based |
| `hip23_test_vectors.rs` | Cross-implementation vectors |

## Fuzz (optional)

```bash
cd fuzz && cargo fuzz run tex_cell_act_parse
```
