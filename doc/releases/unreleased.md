# Unreleased

- Fix import subprocess environment construction when callers provide
  `CHATLOCAL_SYNC_METRICS`; caller overrides are merged without duplicate
  keyword arguments, while the pipeline's per-attempt metrics path remains
  authoritative.
