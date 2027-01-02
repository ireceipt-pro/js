# 2.0.74 / 2027-01-02

### :tada: Enhancements
- Updated dependencies: tsx, typescript-eslint

# 2.0.73 / 2026-12-26

### :tada: Enhancements
- Updated dependencies: axios and others, closing the known vulnerabilities in the development tools
- Added CodeQL analysis

# 2.0.72 / 2026-12-19

### :tada: Enhancements
- Updated dependencies: prettier, tsx, typescript-eslint

# 2.0.71 / 2026-12-12

### :tada: Enhancements
- Updated dependencies: eslint, typescript-eslint

# 2.0.70 / 2026-12-05

### :tada: Enhancements
- Updated dependencies: axios, globals, prettier

# 2.0.69 / 2026-11-28

### :tada: Enhancements
- Updated dependencies: eslint, typescript-eslint

# 2.0.68 / 2026-11-21

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.67 / 2026-11-14

### :tada: Enhancements
- Updated dependencies: axios, eslint, prettier, typescript-eslint

# 2.0.66 / 2026-11-07

### :tada: Enhancements
- Updated dependencies: globals

# 2.0.65 / 2026-10-31

### :tada: Enhancements
- Updated dependencies: axios, eslint, typescript-eslint

# 2.0.64 / 2026-10-24

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.63 / 2026-10-17

### :tada: Enhancements
- Updated dependencies: eslint, prettier, typescript-eslint

# 2.0.62 / 2026-10-11

### :memo: Documentation
- README: fixed the package name in the H1 (`@ireceipt.pro/js`), added an install line, documented errors, retries and size limits

# 2.0.61 / 2026-10-10

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.60 / 2026-10-03

### :tada: Enhancements
- Updated dependencies: eslint, globals, typescript-eslint

# 2.0.59 / 2026-09-26

### :tada: Enhancements
- Updated dependencies: prettier, tsx, typescript-eslint

# 2.0.58 / 2026-09-19

### :tada: Enhancements
- Updated dependencies: eslint, prettier, typescript

# 2.0.54 / 2026-08-21

### :tada: Enhancements
- Updated dependencies: eslint, typescript

# 2.0.52 / 2026-08-14

### :bug: Bug fixes
- Type declarations are published again. `build:types` inherited `noEmit` from the base tsconfig, so it emitted nothing while still exiting 0 — every release since shipped a `types` field pointing at a file that was never built.
- `createFile` no longer retries requests that cannot succeed. An invalid API key, unknown template or invalid variables failed after ~22s of retries; they now surface immediately. Retries still apply to transport errors, 5xx, and 408/429.
- Corrected the API key environment variable in the README (`IRECEIPTPRO_API_KEY`) and fixed the `homepage` URL.

# 2.0.50 / 2026-07-31

### :tada: Enhancements
- Updated dependencies: axios, globals, typescript

# 2.0.48 / 2026-07-03

### :tada: Enhancements
- Updated dependencies: prettier, tsx, typescript-eslint

# 2.0.47 / 2026-06-26

### :tada: Enhancements
- Updated dependencies: axios, eslint, globals, prettier, typescript-eslint

# 2.0.46 / 2026-06-20

### :tada: Enhancements
- Updated dependencies: axios, typescript-eslint

# 2.0.45 / 2026-06-13

### :tada: Enhancements
- Updated dependencies: eslint, prettier, typescript-eslint

# 2.0.44 / 2026-06-06

### :tada: Enhancements
- Updated dependencies: axios, tsx, typescript-eslint

# 2.0.43 / 2026-05-30

### :tada: Enhancements
- Updated dependencies: eslint, typescript-eslint

# 2.0.42 / 2026-05-22

### :tada: Enhancements
- Updated dependencies: tsx, typescript-eslint

# 2.0.41 / 2026-05-15

### :tada: Enhancements
- Updated dependencies: axios, eslint, tsx, typescript-eslint

# 2.0.40 / 2026-05-08

### :tada: Enhancements
- Updated dependencies: axios, eslint, globals, prettier, typescript, typescript-eslint

# 2.0.39 / 2026-03-21

### :tada: Enhancements
- Updated dependencies: eslint

# 2.0.38 / 2026-03-17

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.37 / 2026-03-16

### :tada: Enhancements
- Updated dependencies: nyc

# 2.0.35 / 2026-01-28

### :tada: Enhancements
- Updated dependencies: axios

# 2.0.34 / 2026-01-27

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.33 / 2026-01-26

### :tada: Enhancements
- Updated dependencies: axios

# 2.0.32 / 2026-01-22

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.31 / 2026-01-20

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.30 / 2026-01-15

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.29 / 2026-01-13

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.28 / 2026-01-06

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.27 / 2025-12-30

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.26 / 2025-12-23

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.25 / 2025-12-16

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.24 / 2025-12-13

### :tada: Enhancements
- Updated dependencies: @eslint/js, eslint

# 2.0.23 / 2025-12-09

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.22 / 2025-12-04

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.21 / 2025-12-03

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.20 / 2025-12-01

### :tada: Enhancements
- Updated dependencies: tsx

# 2.0.19 / 2025-11-30

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.18 / 2025-11-29

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.17 / 2025-11-28

### :tada: Enhancements
- Updated dependencies: prettier

# 2.0.16 / 2025-11-25

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.15 / 2025-11-18

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.14 / 2025-11-11

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.13 / 2025-11-05

### :tada: Enhancements
- Updated dependencies: axios

# 2.0.12 / 2025-11-04

### :tada: Enhancements
- Updated dependencies: @eslint/js, eslint, typescript-eslint

# 2.0.11 / 2025-10-29

### :tada: Enhancements
- Updated dependencies: axios

# 2.0.10 / 2025-10-28

### :tada: Enhancements
- Updated dependencies: axios

# 2.0.9 / 2025-10-21

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.8 / 2025-10-18

### :tada: Enhancements
- Updated dependencies: @eslint/js, eslint

# 2.0.5 / 2025-10-14

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.4 / 2025-10-07

### :tada: Enhancements
- Updated dependencies: typescript-eslint

# 2.0.3 / 2025-10-04

### :tada: Enhancements
- Updated dependencies: @eslint/js, eslint

# 2.0.2 / 2025-10-01

### :tada: Enhancements
- Updated dependencies: typescript

# 2.0.1 / 2025-09-30

### :tada: Enhancements
- Updated dependencies: typescript-eslint

