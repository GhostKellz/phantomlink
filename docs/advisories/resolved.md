# Resolved Advisories

Security advisories that previously appeared in `cargo audit` output and have
since been cleared by dependency updates or feature changes.

| Advisory | Crate | Issue | Resolved by | Date |
|----------|-------|-------|-------------|------|
| RUSTSEC-2021-0139 | `ansi_term` 0.12.1 | Crate unmaintained | Bumped `ghostwave-core` git tag v0.3.0 → v0.3.1, which drops the `clap` 2.x / `ansi_term` chain pulled by its old `nnnoiseless` | 2026-06-17 |
| RUSTSEC-2024-0375 | `atty` 0.2.14 | Crate unmaintained | Set `nnnoiseless` to `default-features = false` (drops its `clap` 3.x / `atty` CLI stack) and bumped `ghostwave-core` to v0.3.1 (drops the second `clap` 2.x / `atty` path) | 2026-06-17 |
| RUSTSEC-2021-0145 | `atty` 0.2.14 | Potential unaligned read | Same as RUSTSEC-2024-0375 — both `atty` paths removed | 2026-06-17 |
| RUSTSEC-2024-0436 | `paste` 1.0.15 | Crate no longer maintained | Bumped `eframe` 0.29 → 0.34, which moves to a newer `wgpu`/`accesskit` that no longer depends on `paste` | 2026-06-17 |

## How the `atty` and `ansi_term` advisories were cleared

`atty` and `ansi_term` were both pulled in only through the `nnnoiseless`
dependency's optional CLI binary, which enables `clap`:

- `phantomlink` depended on `nnnoiseless = "0.5"` (default features), pulling
  `clap` 3.x → `atty`.
- `ghostwave-core` 0.3.0 depended on `nnnoiseless` 0.3.x, pulling `clap` 2.x →
  `atty` + `ansi_term`.

PhantomLink only needs the `nnnoiseless` library, so the dependency was changed
to drop the CLI stack:

```toml
nnnoiseless = { version = "0.5", default-features = false, features = ["dasp"] }
```

and `ghostwave-core` was bumped to v0.3.1 (which applies the same fix upstream).
After both changes `cargo audit` reports zero vulnerabilities and zero warnings.
