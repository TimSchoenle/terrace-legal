# Changelog

## [0.5.3](https://github.com/TimSchoenle/terrace-legal/compare/v0.5.2...v0.5.3) (2027-01-02)


### Dependencies

* **deps:** lock file maintenance ([#200](https://github.com/TimSchoenle/terrace-legal/issues/200)) ([7b49585](https://github.com/TimSchoenle/terrace-legal/commit/7b495852768abd014bf414bcbd34a625b08d248e))
* **deps:** lock file maintenance ([#201](https://github.com/TimSchoenle/terrace-legal/issues/201)) ([cb415ee](https://github.com/TimSchoenle/terrace-legal/commit/cb415ee3eb8435a38285e74014bf9ff265ca5657))
* **deps:** update rust crate terrace-config to v0.20.2 ([#194](https://github.com/TimSchoenle/terrace-legal/issues/194)) ([fdcb58b](https://github.com/TimSchoenle/terrace-legal/commit/fdcb58b62c7dce6579921c35dfc44859f273f29e))
* **deps:** update rust crate thiserror to v2.0.24 ([#196](https://github.com/TimSchoenle/terrace-legal/issues/196)) ([14f5e33](https://github.com/TimSchoenle/terrace-legal/commit/14f5e334f40431e21554de82ec9c66599a14b80a))
* **deps:** update rust crate thiserror to v2.0.26 ([#206](https://github.com/TimSchoenle/terrace-legal/issues/206)) ([a064aa4](https://github.com/TimSchoenle/terrace-legal/commit/a064aa4253aa6efbd54a238239f2733182ade482))
* **deps:** update rust crate thiserror to v2.0.27 ([#207](https://github.com/TimSchoenle/terrace-legal/issues/207)) ([b484ad9](https://github.com/TimSchoenle/terrace-legal/commit/b484ad94afc3db25f48bd85e36444eed337d1d17))
* **deps:** update rust crate tokio to v1.55.1 ([#205](https://github.com/TimSchoenle/terrace-legal/issues/205)) ([acfb10b](https://github.com/TimSchoenle/terrace-legal/commit/acfb10b61163bddc0970d6367c1288f2b221c297))

## [0.5.2](https://github.com/TimSchoenle/terrace-legal/compare/v0.5.1...v0.5.2) (2026-12-24)


### Dependencies

* **deps:** update rust crate terrace-config to v0.20.1 ([#182](https://github.com/TimSchoenle/terrace-legal/issues/182)) ([4a196cd](https://github.com/TimSchoenle/terrace-legal/commit/4a196cdb02218e6d94690adadb3e9eb72c678892))
* **deps:** update rust crate tokio to v1.55.0 ([#190](https://github.com/TimSchoenle/terrace-legal/issues/190)) ([057f5ed](https://github.com/TimSchoenle/terrace-legal/commit/057f5edccdd970fdfadaacc6be68d17607ad9269))

## [0.5.1](https://github.com/TimSchoenle/terrace-legal/compare/v0.5.0...v0.5.1) (2026-12-16)


### Dependencies

* **deps:** lock file maintenance ([#177](https://github.com/TimSchoenle/terrace-legal/issues/177)) ([69ce261](https://github.com/TimSchoenle/terrace-legal/commit/69ce2616f236ccdaeb4981b09302bd7cf480a9f3))
* **deps:** lock file maintenance ([#178](https://github.com/TimSchoenle/terrace-legal/issues/178)) ([52b38a4](https://github.com/TimSchoenle/terrace-legal/commit/52b38a472b45bfb61f792f545abb92c9c3871f2e))
* **deps:** update rust crate serde to v1.0.230 ([#174](https://github.com/TimSchoenle/terrace-legal/issues/174)) ([fd6eb20](https://github.com/TimSchoenle/terrace-legal/commit/fd6eb20c3500d6884721d8bab6a0f395f38d0e38))
* **deps:** update rust crate serde_json to v1.0.157 [security] ([#164](https://github.com/TimSchoenle/terrace-legal/issues/164)) ([ac95c8b](https://github.com/TimSchoenle/terrace-legal/commit/ac95c8bb39befe1583c608fc3249c2983173585f))

## [0.5.0](https://github.com/TimSchoenle/terrace-legal/compare/v0.4.0...v0.5.0) (2026-12-05)


### ⚠ BREAKING CHANGES

* a host must build with terrace-config 0.20 or later (terrace-describe 1.1). On terrace-config 0.19 the types implement a different `Describe` trait than the loader expects.

### Features

* prune unnecessary cargo-deny skip entries automatically ([#157](https://github.com/TimSchoenle/terrace-legal/issues/157)) ([57ea11e](https://github.com/TimSchoenle/terrace-legal/commit/57ea11ea74a0e0295e9adbb8392fb6c4f805a78b))


### Dependencies

* **deps:** update rust crate http to v1.6.0 ([#159](https://github.com/TimSchoenle/terrace-legal/issues/159)) ([710949e](https://github.com/TimSchoenle/terrace-legal/commit/710949e18d1310fc37aeb76e6013ddb3b98a3909))
* **deps:** update rust crate sha2 to v0.11.3 ([#155](https://github.com/TimSchoenle/terrace-legal/issues/155)) ([719deb1](https://github.com/TimSchoenle/terrace-legal/commit/719deb1cd396b40546d1a3ad970272626e5885af))
* upgrade terrace-describe to 1.1.0 and terrace-config to 0.20.0 ([#160](https://github.com/TimSchoenle/terrace-legal/issues/160)) ([7d68e6b](https://github.com/TimSchoenle/terrace-legal/commit/7d68e6b6e9fe36bb0449ecbaa5ae42c023b17f64))

## [0.4.0](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.9...v0.4.0) (2026-11-29)


### ⚠ BREAKING CHANGES

* `LegalConfig` and the rules implement `terrace_describe::Describe` and `Refine`. A host needs terrace-config 0.19.0 or later, on the same terrace-describe tag.

### Features

* describe the configuration through terrace-describe ([31877fe](https://github.com/TimSchoenle/terrace-legal/commit/31877feadd1bac43afa43aa566619285999df868))


### Dependencies

* **deps:** update rust to v1.100.1 ([#146](https://github.com/TimSchoenle/terrace-legal/issues/146)) ([f4d89e9](https://github.com/TimSchoenle/terrace-legal/commit/f4d89e9740263965e647dd0c30e9fcc518b29061))

## [0.3.9](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.8...v0.3.9) (2026-11-29)


### Dependencies

* **deps:** update rust crate sha2 to v0.11.2 ([#148](https://github.com/TimSchoenle/terrace-legal/issues/148)) ([1d454fa](https://github.com/TimSchoenle/terrace-legal/commit/1d454fad10c72717c30f2df6c5ef72d543e34af7))
* **deps:** update rust crate terrace-config to v0.18.3 ([#143](https://github.com/TimSchoenle/terrace-legal/issues/143)) ([b186e70](https://github.com/TimSchoenle/terrace-legal/commit/b186e706163085b8040ca0d57594ed850ef71c76))

## [0.3.8](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.7...v0.3.8) (2026-11-23)


### Dependencies

* **deps:** lock file maintenance ([#133](https://github.com/TimSchoenle/terrace-legal/issues/133)) ([ba33539](https://github.com/TimSchoenle/terrace-legal/commit/ba335394c204d8b512f457bd39a584aacff8456c))
* **deps:** lock file maintenance ([#134](https://github.com/TimSchoenle/terrace-legal/issues/134)) ([f0a7ebb](https://github.com/TimSchoenle/terrace-legal/commit/f0a7ebb5ed3ae0657d362afd45dfd4d1bcf4d38b))
* **deps:** lock file maintenance ([#140](https://github.com/TimSchoenle/terrace-legal/issues/140)) ([2e462ef](https://github.com/TimSchoenle/terrace-legal/commit/2e462efd2f3ab9c82756c76ac512b3eeb7ee67c0))
* **deps:** lock file maintenance ([#141](https://github.com/TimSchoenle/terrace-legal/issues/141)) ([a22c628](https://github.com/TimSchoenle/terrace-legal/commit/a22c628b865b6c6bb1865c0b450f0e27a5d449ad))
* **deps:** update rust crate terrace-config to v0.18.2 ([#139](https://github.com/TimSchoenle/terrace-legal/issues/139)) ([1daa13a](https://github.com/TimSchoenle/terrace-legal/commit/1daa13af5da09c5d5516c1209c20f0e1a4d80d73))
* **deps:** update rust crate url to v2.5.9 [security] ([#137](https://github.com/TimSchoenle/terrace-legal/issues/137)) ([e5c1882](https://github.com/TimSchoenle/terrace-legal/commit/e5c188249bf330df2e0d2ae22291c93bb26745be))
* **deps:** update rust to v1.100.0 ([#131](https://github.com/TimSchoenle/terrace-legal/issues/131)) ([c2ea12a](https://github.com/TimSchoenle/terrace-legal/commit/c2ea12a151051cd0036d560938c6a14c112e6abf))

## [0.3.7](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.6...v0.3.7) (2026-11-02)


### Dependencies

* **deps:** update rust crate terrace-config to v0.18.1 ([#113](https://github.com/TimSchoenle/terrace-legal/issues/113)) ([0d8a284](https://github.com/TimSchoenle/terrace-legal/commit/0d8a2847ac303d200f97bac598fe1e5182b4961a))

## [0.3.6](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.5...v0.3.6) (2026-11-02)


### Dependencies

* **deps:** update rust crate terrace-config to v0.18.0 ([#111](https://github.com/TimSchoenle/terrace-legal/issues/111)) ([330dd38](https://github.com/TimSchoenle/terrace-legal/commit/330dd387c94deac6030273e9b4475b9268276d9f))

## [0.3.5](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.4...v0.3.5) (2026-11-02)


### Dependencies

* **deps:** lock file maintenance ([#109](https://github.com/TimSchoenle/terrace-legal/issues/109)) ([332a497](https://github.com/TimSchoenle/terrace-legal/commit/332a4974c4d1632e8acb2603cc71b925f51f7c6b))
* **deps:** lock file maintenance ([#110](https://github.com/TimSchoenle/terrace-legal/issues/110)) ([ad95e78](https://github.com/TimSchoenle/terrace-legal/commit/ad95e78fa5e881320ed99de44e962506d879acc0))
* **deps:** lock file maintenance ([#97](https://github.com/TimSchoenle/terrace-legal/issues/97)) ([2c9642b](https://github.com/TimSchoenle/terrace-legal/commit/2c9642bd37cccd4cf65d040880f87476530c0f9e))
* **deps:** lock file maintenance ([#98](https://github.com/TimSchoenle/terrace-legal/issues/98)) ([2341c37](https://github.com/TimSchoenle/terrace-legal/commit/2341c3754311f0677d400ef7fff38f984da8e1c1))

## [0.3.4](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.3...v0.3.4) (2026-10-22)


### Build System

* **renovate:** extend the shared rust-toolchain preset ([#90](https://github.com/TimSchoenle/terrace-legal/issues/90)) ([2b26dfd](https://github.com/TimSchoenle/terrace-legal/commit/2b26dfd3ba3f46920d3c5f2bb20a56a5fd31d848))


### Dependencies

* **deps:** lock file maintenance ([#86](https://github.com/TimSchoenle/terrace-legal/issues/86)) ([52eb7a4](https://github.com/TimSchoenle/terrace-legal/commit/52eb7a464500d51b6bdd5d9a58e8d4676a406a2a))
* **deps:** lock file maintenance ([#87](https://github.com/TimSchoenle/terrace-legal/issues/87)) ([2818d5e](https://github.com/TimSchoenle/terrace-legal/commit/2818d5ea0a5aee583441d033b06d6494e0422a6a))
* **deps:** update rust crate pulldown-cmark to v0.13.5 ([#92](https://github.com/TimSchoenle/terrace-legal/issues/92)) ([a3b6c82](https://github.com/TimSchoenle/terrace-legal/commit/a3b6c8287f376e15bd83824753739eaa7fde8816))
* **deps:** update rust crate terrace-config to v0.15.2 ([#85](https://github.com/TimSchoenle/terrace-legal/issues/85)) ([5194feb](https://github.com/TimSchoenle/terrace-legal/commit/5194febe3d25f60e1d2e5e6159241cac24980c1d))
* **deps:** update rust crate terrace-config to v0.17.0 ([#95](https://github.com/TimSchoenle/terrace-legal/issues/95)) ([22de879](https://github.com/TimSchoenle/terrace-legal/commit/22de879d4f3a40993f8dc81638758300f03ba302))
* **deps:** update rust crate tokio to v1.53.3 ([#82](https://github.com/TimSchoenle/terrace-legal/issues/82)) ([c33c5d3](https://github.com/TimSchoenle/terrace-legal/commit/c33c5d30d34d2d8fd6780b7c74ec50ce2ea291a6))
* **deps:** update rust crate tokio to v1.54.1 ([#94](https://github.com/TimSchoenle/terrace-legal/issues/94)) ([fc25509](https://github.com/TimSchoenle/terrace-legal/commit/fc2550962a5c927f2ca285525679bec21263e08e))

## [0.3.3](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.2...v0.3.3) (2026-10-15)


### Dependencies

* **deps:** update rust crate proptest to v1.12.0 ([#74](https://github.com/TimSchoenle/terrace-legal/issues/74)) ([3e3af06](https://github.com/TimSchoenle/terrace-legal/commit/3e3af061d126e56f515d3919d929f0a92d312b43))
* **deps:** update rust crate serde_json to v1.0.152 ([#72](https://github.com/TimSchoenle/terrace-legal/issues/72)) ([4e8409b](https://github.com/TimSchoenle/terrace-legal/commit/4e8409b906ef624a62ef3a6ae5ea87e6c5abef02))
* **deps:** update rust crate serde_json to v1.0.152 ([#73](https://github.com/TimSchoenle/terrace-legal/issues/73)) ([17800e5](https://github.com/TimSchoenle/terrace-legal/commit/17800e555021ebaa0c47cae1038f8216761286a0))
* **deps:** update rust crate serde_json to v1.0.153 ([#75](https://github.com/TimSchoenle/terrace-legal/issues/75)) ([bedcbfd](https://github.com/TimSchoenle/terrace-legal/commit/bedcbfda4fe5303120c138f5e3d0a6a8367325c2))
* **deps:** update rust crate serde_json to v1.0.153 ([#76](https://github.com/TimSchoenle/terrace-legal/issues/76)) ([8608c29](https://github.com/TimSchoenle/terrace-legal/commit/8608c29883ed2517ec0714f4cc7825dba29e171e))
* **deps:** update rust crate serde_json to v1.0.154 ([#77](https://github.com/TimSchoenle/terrace-legal/issues/77)) ([d4edbaa](https://github.com/TimSchoenle/terrace-legal/commit/d4edbaae3c5016726265774d97d31c6d172a2717))
* **deps:** update rust crate sha2 to v0.11.1 ([#80](https://github.com/TimSchoenle/terrace-legal/issues/80)) ([626e423](https://github.com/TimSchoenle/terrace-legal/commit/626e423e8d6d39455eabceab95ac48bdc19c957f))
* **deps:** update rust crate tokio-util to v0.7.20 ([#68](https://github.com/TimSchoenle/terrace-legal/issues/68)) ([c9cbf13](https://github.com/TimSchoenle/terrace-legal/commit/c9cbf13f784bd3030151774ac2a4d780ba8c7c34))

## [0.3.2](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.1...v0.3.2) (2026-10-07)


### Miscellaneous

* **deps:** update rust crate terrace-config to v0.15.0 ([#23](https://github.com/TimSchoenle/terrace-legal/issues/23)) ([77588d0](https://github.com/TimSchoenle/terrace-legal/commit/77588d0f28fbc03cb694af26052257055aae74a9))
* **deps:** update taiki-e/install-action action to v2.87.23 ([#43](https://github.com/TimSchoenle/terrace-legal/issues/43)) ([84975a9](https://github.com/TimSchoenle/terrace-legal/commit/84975a95f99423b5aa370d71dcaa5806ad81b4c0))
* **deps:** update taiki-e/install-action action to v2.87.24 ([#50](https://github.com/TimSchoenle/terrace-legal/issues/50)) ([a6e41f0](https://github.com/TimSchoenle/terrace-legal/commit/a6e41f0b9574f06dcc41f2573924a4d7d9c7ae34))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.26 ([#35](https://github.com/TimSchoenle/terrace-legal/issues/35)) ([1ebafb7](https://github.com/TimSchoenle/terrace-legal/commit/1ebafb702d0bd9c365ddfad687991bd238e89517))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.27 ([#44](https://github.com/TimSchoenle/terrace-legal/issues/44)) ([e35b4da](https://github.com/TimSchoenle/terrace-legal/commit/e35b4dae350906da05c61303f034d71aa0b5b7d2))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.38 ([#36](https://github.com/TimSchoenle/terrace-legal/issues/36)) ([1750f46](https://github.com/TimSchoenle/terrace-legal/commit/1750f46d8913173b043d1115a04182cfd6fdb34c))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.39 ([#45](https://github.com/TimSchoenle/terrace-legal/issues/45)) ([8b123d9](https://github.com/TimSchoenle/terrace-legal/commit/8b123d995fc4f6fb31d99a23c99a5c0d04ee4213))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.3 ([#30](https://github.com/TimSchoenle/terrace-legal/issues/30)) ([96573fb](https://github.com/TimSchoenle/terrace-legal/commit/96573fb69ba9fc8a9b26f8554d79d907b96f7cf9))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.4 ([#37](https://github.com/TimSchoenle/terrace-legal/issues/37)) ([20847b8](https://github.com/TimSchoenle/terrace-legal/commit/20847b86d98584b55a64386e231b900578360f05))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.5 ([#46](https://github.com/TimSchoenle/terrace-legal/issues/46)) ([6f2e42e](https://github.com/TimSchoenle/terrace-legal/commit/6f2e42e6f1c388f5116455d9372b8105826b5700))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.3 ([#31](https://github.com/TimSchoenle/terrace-legal/issues/31)) ([637f6a0](https://github.com/TimSchoenle/terrace-legal/commit/637f6a05148927909ec8839e357bbd33317119fb))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.4 ([#38](https://github.com/TimSchoenle/terrace-legal/issues/38)) ([fbbc3bb](https://github.com/TimSchoenle/terrace-legal/commit/fbbc3bbcf6d71bae616779e73453a657da1167bf))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.5 ([#47](https://github.com/TimSchoenle/terrace-legal/issues/47)) ([ff923a4](https://github.com/TimSchoenle/terrace-legal/commit/ff923a416ab325fcd93665f5e246a5fcaa178a4d))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.3 ([#33](https://github.com/TimSchoenle/terrace-legal/issues/33)) ([350cde3](https://github.com/TimSchoenle/terrace-legal/commit/350cde3435a57ad26fd36d25d309189cc13041de))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.4 ([#39](https://github.com/TimSchoenle/terrace-legal/issues/39)) ([ff611da](https://github.com/TimSchoenle/terrace-legal/commit/ff611da93af662c75f559cbef83510a099fece3b))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.5 ([#48](https://github.com/TimSchoenle/terrace-legal/issues/48)) ([cf064f2](https://github.com/TimSchoenle/terrace-legal/commit/cf064f25ed74e753a7d1b73bf91c1b7ea0d2bc96))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.11 ([#40](https://github.com/TimSchoenle/terrace-legal/issues/40)) ([90efe43](https://github.com/TimSchoenle/terrace-legal/commit/90efe4324279ffbb6a19f776a80bbc997e27e71c))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.12 ([#49](https://github.com/TimSchoenle/terrace-legal/issues/49)) ([9e2f4f5](https://github.com/TimSchoenle/terrace-legal/commit/9e2f4f56332305a47563a67f46d67a2fdafe7f93))
* **deps:** update timschoenle/actions/actions/rust/clippy to vactions-rust-clippy-v1.1.12 ([#34](https://github.com/TimSchoenle/terrace-legal/issues/34)) ([7cfa39b](https://github.com/TimSchoenle/terrace-legal/commit/7cfa39b85645646ce1c58699fcdca1e293bbeed7))


### Dependencies

* **deps:** lock file maintenance ([#41](https://github.com/TimSchoenle/terrace-legal/issues/41)) ([b4f9b87](https://github.com/TimSchoenle/terrace-legal/commit/b4f9b8707fb7f6cf2f7b9604df11d76459228653))
* **deps:** lock file maintenance ([#42](https://github.com/TimSchoenle/terrace-legal/issues/42)) ([8e1f035](https://github.com/TimSchoenle/terrace-legal/commit/8e1f0352d6d1db5f21329d2577c6840214c0928b))

## [0.3.1](https://github.com/TimSchoenle/terrace-legal/compare/v0.3.0...v0.3.1) (2026-10-02)


### Miscellaneous

* **deps:** update actions-rust-lang/setup-rust-toolchain action to v2 ([#13](https://github.com/TimSchoenle/terrace-legal/issues/13)) ([d0c3d0a](https://github.com/TimSchoenle/terrace-legal/commit/d0c3d0a80ba2f475d25e8e98636b1572e8a0bb37))
* **deps:** update rust crate thiserror to v2.0.21 ([#24](https://github.com/TimSchoenle/terrace-legal/issues/24)) ([c2b272f](https://github.com/TimSchoenle/terrace-legal/commit/c2b272f8c21e748b297dbcec5cfe4ccbecb397d2))
* **deps:** update rust crate utoipa to v6 ([#21](https://github.com/TimSchoenle/terrace-legal/issues/21)) ([0d6ad40](https://github.com/TimSchoenle/terrace-legal/commit/0d6ad40602ec1ec6657b03ac4fec262b591e387e))
* **deps:** update taiki-e/install-action action to v2.87.18 ([#19](https://github.com/TimSchoenle/terrace-legal/issues/19)) ([9944d72](https://github.com/TimSchoenle/terrace-legal/commit/9944d7265f1c2965b61a15a53c152d0f87d21247))
* **deps:** update taiki-e/install-action action to v2.87.19 ([#22](https://github.com/TimSchoenle/terrace-legal/issues/22)) ([13eb466](https://github.com/TimSchoenle/terrace-legal/commit/13eb466777fc979cf9c7c63eb1ac3e53247cc263))
* **deps:** update taiki-e/install-action action to v2.87.20 ([#25](https://github.com/TimSchoenle/terrace-legal/issues/25)) ([3b45cad](https://github.com/TimSchoenle/terrace-legal/commit/3b45cad8d2020d374edd7d3577046ff9d0fcb1bb))
* **deps:** update taiki-e/install-action action to v2.87.21 ([#28](https://github.com/TimSchoenle/terrace-legal/issues/28)) ([b54d5ab](https://github.com/TimSchoenle/terrace-legal/commit/b54d5ab06b12b1ef0afecd01f38f0dbcf65d641d))
* **deps:** update taiki-e/install-action action to v2.87.22 ([#29](https://github.com/TimSchoenle/terrace-legal/issues/29)) ([9e3cada](https://github.com/TimSchoenle/terrace-legal/commit/9e3cadaa960fed12a18b84423902ec5feb0d710d))


### Dependencies

* **deps:** lock file maintenance ([#26](https://github.com/TimSchoenle/terrace-legal/issues/26)) ([da24608](https://github.com/TimSchoenle/terrace-legal/commit/da24608cbdd443b25d8dbb32b7ab56215329821d))
* **deps:** lock file maintenance ([#27](https://github.com/TimSchoenle/terrace-legal/issues/27)) ([5599fc2](https://github.com/TimSchoenle/terrace-legal/commit/5599fc2dcaa012df96eeb944c5564fcfc2d12125))

## [0.3.0](https://github.com/TimSchoenle/terrace-legal/compare/v0.2.1...v0.3.0) (2026-09-22)


### Features

* **legal:** publish rule requirements into the configuration schema ([#16](https://github.com/TimSchoenle/terrace-legal/issues/16)) ([d22bae0](https://github.com/TimSchoenle/terrace-legal/commit/d22bae0268b79446bb836ef45e539bf2d347b70c))

## [0.2.1](https://github.com/TimSchoenle/terrace-legal/compare/v0.2.0...v0.2.1) (2026-09-21)


### Bug Fixes

* **model:** keep rust-only doc prose out of published schema descriptions ([#14](https://github.com/TimSchoenle/terrace-legal/issues/14)) ([6b18f0c](https://github.com/TimSchoenle/terrace-legal/commit/6b18f0c3927d10cc00642b6e250d9cf1201c9adb))

## [0.2.0](https://github.com/TimSchoenle/terrace-legal/compare/v0.1.0...v0.2.0) (2026-09-21)


### Features

* add prototype ([dbfaf2d](https://github.com/TimSchoenle/terrace-legal/commit/dbfaf2d31ef6502751ec1070a5ba350595c740b1))


### Miscellaneous

* **deps:** update all non-major action updates (patch) ([#3](https://github.com/TimSchoenle/terrace-legal/issues/3)) ([0e3b240](https://github.com/TimSchoenle/terrace-legal/commit/0e3b2402f381767f7c6894ec1ea1bb5565699dfd))
* **deps:** update taiki-e/install-action action to v2.87.17 ([#11](https://github.com/TimSchoenle/terrace-legal/issues/11)) ([084c8e2](https://github.com/TimSchoenle/terrace-legal/commit/084c8e2c8c0877e3a5b33306e767f57f65fae111))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-auto-approve-renovate.yaml to vworkflows-maintenance-auto-approve-renovate-v1.4.25 ([#4](https://github.com/TimSchoenle/terrace-legal/issues/4)) ([a8adc60](https://github.com/TimSchoenle/terrace-legal/commit/a8adc60394363e3459f1739f3fe71b30b6500015))
* **deps:** update timschoenle/actions/.github/workflows/maintenance-timed-auto-pr-approve.yaml to vworkflows-maintenance-timed-auto-pr-approve-v1.2.37 ([#6](https://github.com/TimSchoenle/terrace-legal/issues/6)) ([03482ae](https://github.com/TimSchoenle/terrace-legal/commit/03482ae77c9f638f1147637d59d08fa1474ba7d8))
* **deps:** update timschoenle/actions/actions/common/commit-changes to vactions-common-commit-changes-v1.5.2 ([#7](https://github.com/TimSchoenle/terrace-legal/issues/7)) ([f2416ef](https://github.com/TimSchoenle/terrace-legal/commit/f2416ef9fa37fea0774c10af8bed6150f445c401))
* **deps:** update timschoenle/actions/actions/common/readme-variables to vactions-common-readme-variables-v1.2.2 ([#9](https://github.com/TimSchoenle/terrace-legal/issues/9)) ([2fa9f9a](https://github.com/TimSchoenle/terrace-legal/commit/2fa9f9ad8de80d988a05f7d25fc41d5cf40f667c))
* **deps:** update timschoenle/actions/actions/common/render-template to vactions-common-render-template-v1.2.2 ([#10](https://github.com/TimSchoenle/terrace-legal/issues/10)) ([c01a74e](https://github.com/TimSchoenle/terrace-legal/commit/c01a74e547e98864aebaa51b48ee4ed775efb551))
* **deps:** update timschoenle/actions/actions/common/render-template-and-commit to vactions-common-render-template-and-commit-v1.1.10 ([#12](https://github.com/TimSchoenle/terrace-legal/issues/12)) ([abbbb2c](https://github.com/TimSchoenle/terrace-legal/commit/abbbb2c8b0d8302d4421979b544a67167e7d2cff))
* update gitignore ([aeee858](https://github.com/TimSchoenle/terrace-legal/commit/aeee858517120b5830c8ab52fa8dc5c0c15a9642))
