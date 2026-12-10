# Changelog

All notable changes to this project will be documented in this file.

## [0.11.2](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.11.1...v0.11.2) (2026-12-10)

### 🏗️ Build System

* **deps:** bump keycloak/keycloak from `7e66a96` to `b12c63c` ([#40](https://github.com/devopsgroupeu/openprime-keycloak/issues/40)) ([9ccc249](https://github.com/devopsgroupeu/openprime-keycloak/commit/9ccc24923389821a9ddafed160e86f29c87ccd54))

## [0.11.1](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.11.0...v0.11.1) (2026-12-01)

### 🏗️ Build System

* **image:** supply chain gates, UID/GID 1000 and a pinned base image (OP-191) ([#38](https://github.com/devopsgroupeu/openprime-keycloak/issues/38)) ([50d65f4](https://github.com/devopsgroupeu/openprime-keycloak/commit/50d65f408db22ec8fdc85c64fa013e09696f9392))

## [0.11.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.10.3...v0.11.0) (2026-11-12)

### 🚀 Features

* sign in with Google (OP-282) ([#35](https://github.com/devopsgroupeu/openprime-keycloak/issues/35)) ([d987364](https://github.com/devopsgroupeu/openprime-keycloak/commit/d987364c63f3aac5e7cda4538c3ef47a5b67f8e0))

## [0.10.3](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.10.2...v0.10.3) (2026-11-09)

### 🐛 Bug Fixes

* **chart:** take Keycloak passwords only from a Secret and refuse to render without them (OP-270) ([#34](https://github.com/devopsgroupeu/openprime-keycloak/issues/34)) ([82235b2](https://github.com/devopsgroupeu/openprime-keycloak/commit/82235b23be8930a9d79bebb9644a9f6563471e4f))

## [0.10.2](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.10.1...v0.10.2) (2026-11-09)

### 🏗️ Build System

* **deps:** bump keycloak/keycloak ([#32](https://github.com/devopsgroupeu/openprime-keycloak/issues/32)) ([a3dacb4](https://github.com/devopsgroupeu/openprime-keycloak/commit/a3dacb45ac5d211c3ef7e8b8af6ae974b062e11b))

## [0.10.1](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.10.0...v0.10.1) (2026-10-30)

### 🐛 Bug Fixes

* **realm:** enforce a password policy (OP-257) ([#30](https://github.com/devopsgroupeu/openprime-keycloak/issues/30)) ([7c83bf2](https://github.com/devopsgroupeu/openprime-keycloak/commit/7c83bf241e2e9509033b0a82e4ad058aebaf3256))

## [0.10.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.7...v0.10.0) (2026-10-30)

### 🚀 Features

* **keycloak:** upgrade to 26.8.1 (OP-257) ([#29](https://github.com/devopsgroupeu/openprime-keycloak/issues/29)) ([ede9679](https://github.com/devopsgroupeu/openprime-keycloak/commit/ede96794c5090f86465b4c18a44aeb01903662cb))

## [0.9.7](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.6...v0.9.7) (2026-10-29)

### 🐛 Bug Fixes

* harden the realm-setup job and keycloak pod security context (OP-257) ([#18](https://github.com/devopsgroupeu/openprime-keycloak/issues/18)) ([870925a](https://github.com/devopsgroupeu/openprime-keycloak/commit/870925ae8408a883eb11cfa7c41d5427be19da89))

## [0.9.6](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.5...v0.9.6) (2026-08-30)

### 🐛 Bug Fixes

* **realm:** wait for keycloak before configuring smtp instead of relying on a job restart ([f9de6d8](https://github.com/devopsgroupeu/openprime-keycloak/commit/f9de6d81f8b87fbea64126e51f1740504fdd48bc))

## [0.9.5](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.4...v0.9.5) (2026-08-30)

### 🐛 Bug Fixes

* **realm:** gate password reset on a proven SMTP send instead of a placeholder ([06078a0](https://github.com/devopsgroupeu/openprime-keycloak/commit/06078a00b4c0118e68984a10051f0c60bf3ba965))

## [0.9.4](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.3...v0.9.4) (2026-08-30)

### 🐛 Bug Fixes

* **realm:** correct the keycloak-config-cli var-substitution env var name ([ac12ff7](https://github.com/devopsgroupeu/openprime-keycloak/commit/ac12ff78c13880ed75e9a29716ef92738da78acf))

## [0.9.3](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.2...v0.9.3) (2026-08-17)

### ⚡ Performance Improvements

* **docker:** run kc.sh build at image build time (OP-173 step 7) ([#14](https://github.com/devopsgroupeu/openprime-keycloak/issues/14)) ([5b349f2](https://github.com/devopsgroupeu/openprime-keycloak/commit/5b349f28fe66e84bee00a6c565911154dfa714ef))

## [0.9.2](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.1...v0.9.2) (2026-08-13)

### 🐛 Bug Fixes

* **chart:** probe something that fails when keycloak is broken ([#13](https://github.com/devopsgroupeu/openprime-keycloak/issues/13)) ([bbf585c](https://github.com/devopsgroupeu/openprime-keycloak/commit/bbf585cbdee3c902df452fb51be207e08b245d4c))

## [0.9.1](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.9.0...v0.9.1) (2026-08-13)

### 🐛 Bug Fixes

* **chart:** make cluster discovery actually work behind the headless service and network policy ([#12](https://github.com/devopsgroupeu/openprime-keycloak/issues/12)) ([be6ef4e](https://github.com/devopsgroupeu/openprime-keycloak/commit/be6ef4ec347a9f193448858e33247be851b18692))

## [0.9.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.8.0...v0.9.0) (2026-08-13)

### 🚀 Features

* **chart:** add clustering and make dev mode an explicit flag ([#11](https://github.com/devopsgroupeu/openprime-keycloak/issues/11)) ([8c59238](https://github.com/devopsgroupeu/openprime-keycloak/commit/8c592386e6779eeba2911d31b4599db73c252442))

## [0.8.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.7.1...v0.8.0) (2026-08-12)

### 🚀 Features

* **realm:** add SMTP support and derive password reset from it ([#10](https://github.com/devopsgroupeu/openprime-keycloak/issues/10)) ([a7f9c18](https://github.com/devopsgroupeu/openprime-keycloak/commit/a7f9c189befb7e9affc20a128c495fe2caffea95))

## [0.7.1](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.7.0...v0.7.1) (2026-08-12)

### 🐛 Bug Fixes

* **realm:** stop forcing a logout at 60 minutes and hide the dead password reset ([#9](https://github.com/devopsgroupeu/openprime-keycloak/issues/9)) ([0bc0ce4](https://github.com/devopsgroupeu/openprime-keycloak/commit/0bc0ce4a2d9bd9def651fe2cb71cf6460e6643ef))

## [0.7.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.6.0...v0.7.0) (2026-07-07)

### 🚀 Features

* **realm:** harden production realm (sslRequired, brute-force, PKCE S256, HTTPS-only redirects) ([#7](https://github.com/devopsgroupeu/openprime-keycloak/issues/7)) ([825309b](https://github.com/devopsgroupeu/openprime-keycloak/commit/825309b9ce84dfa246c0e60c1c2dc4733386793d))

## [0.6.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.5.0...v0.6.0) (2026-07-02)

### 🚀 Features

* **chart:** add PodDisruptionBudget template ([#6](https://github.com/devopsgroupeu/openprime-keycloak/issues/6)) ([ffda2b9](https://github.com/devopsgroupeu/openprime-keycloak/commit/ffda2b9b9975aa25006e8c7e6fb6c98d741960ed))

## [0.5.0](https://github.com/devopsgroupeu/openprime-keycloak/compare/v0.4.9...v0.5.0) (2026-06-23)

### 🚀 Features

* update theme design ([#3](https://github.com/devopsgroupeu/openprime-keycloak/issues/3)) ([eda3ca0](https://github.com/devopsgroupeu/openprime-keycloak/commit/eda3ca05e7a0b093d55d6728b136aa8090fbca95))

### 🐛 Bug Fixes

* **ci:** add conventional-changelog-conventionalcommits for conventionalcommits preset ([#5](https://github.com/devopsgroupeu/openprime-keycloak/issues/5)) ([7fbb345](https://github.com/devopsgroupeu/openprime-keycloak/commit/7fbb3453f390ae4167be31350d1a4e1d2a7ea532))
