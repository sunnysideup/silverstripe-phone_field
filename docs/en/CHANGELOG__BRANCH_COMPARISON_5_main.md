# Breaking changes: 5 -> main

Compared: `5` (0b9f8ec) -> `main` (e4c518b), generated 2026-12-07.

## Summary

The only breaking change is the framework requirement. `main` needs Silverstripe framework 6.3.10 or later, so Silverstripe 4 and 5 sites can no longer use it.

## Breaking changes

### Composer

- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.3.10`.
  - Likely to break: Silverstripe 4 and 5 projects can no longer install or update this module.
  - Fix: upgrade the project to Silverstripe framework 6.3.10 or later before switching, or stay on branch `5`.
