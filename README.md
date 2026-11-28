# sketchy-cdn

Built browser bundle for the Sketchy chat skill, served by jsDelivr from a
fixed commit of this repo. Nothing here is edited by hand: every folder is the
output of `npm run stage:cdn` in the private source fork `tynyn/sketchy`.

Each version folder holds everything the bundle loads at runtime, so a pinned
skill fetches nothing from anywhere else:

```
<version>/
  sketchy.js
  parts.json
  sql-wasm.wasm
  icons/
    lucide.json
    simple-icons.json
```

## 0.2.0

- Source: `tynyn/sketchy` commit `2b6aa4bbd330cfeb0b1746d70220c27978883c85`
  (upstream `ddkbs/sketchy` `c246cd4` plus the fork's local-assets change)
- `sketchy.js` SRI: `sha384-TXXI+DxB1Kb6f29kkmHt2j2L/E9na8xS7Ib6/ALxNXnwi6qAFKYJpNCWwJriGQyA`

| File | SHA-256 |
| --- | --- |
| `sketchy.js` | `9926d34b38bd2c8901dae1ff3317bed9e52520f5751d7c83289d12f421cbb5b1` |
| `parts.json` | `170f56dd11bc94018089f1d1ec54a87bbf9b683104d5b9acefc76d51e7a514e8` |
| `sql-wasm.wasm` | `0dfeecda2070b36da0cd4f6afa250af9453de528a983770f85b13d5d6b667572` |
| `icons/lucide.json` | `201d13e6e233bbf4ea13728be10a72a7b994acd4069f01abf68c842e6a56627b` |
| `icons/simple-icons.json` | `b349ae46935e208a8f400a9fb04e9e57f2432cf68bf75454440bf385e5b8755c` |

## Licences

Sketchy is MIT licensed (see `LICENSE`). Bundled third-party code, data, fonts
and icons are listed with their licences in `THIRD_PARTY_NOTICES.md`.
