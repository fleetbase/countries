> v0.9.1 ~ "No more json5"

---
## Highlights

- **`colinodell/json5` removed.** Advisory PKSA-s9y9-sdrj-61sj (GHSA-3xg7-cw94-2qmp, quadratic-time parsing, low) covers every json5 release up to 3.0.0, which includes all the `^1.0|^2.0` versions this package allowed. Composer 2.11 refuses to install affected versions, so nothing that required `fleetbase/countries` 0.9.0 could install.
- **Data files are read with PHP's own `json_decode`.** All 2,100 bundled data files are plain JSON, and there are no `.json5` files, so the output is unchanged. The updater already writes its files with `json_encode`.

## Not tested

The data updater (`testUpdateCountries`) needs `COUNTRIES_RUN_UPDATER=1` and wasn't run. The third-party sources it reads must be plain JSON, which they are today.
