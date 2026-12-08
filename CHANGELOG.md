# Changelog

## [0.11.2+luau.0.749](https://github.com/rosslight/Darp.Luau.Native/compare/v0.11.1+luau.0.749...v0.11.2+luau.0.749) (2026-12-08)


### Bug Fixes

* restore NuGet package publishing via OIDC ([#33](https://github.com/rosslight/Darp.Luau.Native/issues/33)) ([1f51b60](https://github.com/rosslight/Darp.Luau.Native/commit/1f51b606d986f4b0f23dc0810ca795f7258afb60))

## [0.11.1+luau.0.749](https://github.com/rosslight/Darp.Luau.Native/compare/v0.11.0+luau.0.749...v0.11.1+luau.0.749) (2026-12-07)


### Dependencies

* **luau:** bump to 0.749 ([#31](https://github.com/rosslight/Darp.Luau.Native/issues/31)) ([6ac6bbd](https://github.com/rosslight/Darp.Luau.Native/commit/6ac6bbd267e64b5f877085a936233b4a18519eda))

## [0.11.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.10.0+luau.0.741...v0.11.0+luau.0.741) (2026-10-09)


### Features

* let Luau resolve the members of a userdata type ([#29](https://github.com/rosslight/Darp.Luau.Native/issues/29)) ([61e1fe3](https://github.com/rosslight/Darp.Luau.Native/commit/61e1fe3a79a9731fc88a1bfcd96e8894a2604be7))

## [0.10.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.9.0+luau.0.741...v0.10.0+luau.0.741) (2026-10-08)


### Features

* let the host stop a running script, also where Luau cannot break ([#27](https://github.com/rosslight/Darp.Luau.Native/issues/27)) ([a40898d](https://github.com/rosslight/Darp.Luau.Native/commit/a40898dd470f44f0ee759f3f6051661ad426281c))

## [0.9.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.8.0+luau.0.741...v0.9.0+luau.0.741) (2026-10-08)


### ⚠ BREAKING CHANGES

* darp_luau_pushcallback takes a destructor for its context before the debug name. Pass null to keep the previous behaviour.

### Features

* let a callback release its context when Luau collects the function ([#24](https://github.com/rosslight/Darp.Luau.Native/issues/24)) ([84c4a69](https://github.com/rosslight/Darp.Luau.Native/commit/84c4a69de09c7519ae854fb6caffa60606d89359))

## [0.8.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.7.0+luau.0.741...v0.8.0+luau.0.741) (2026-10-08)


### Features

* read and write tables without raising Luau errors ([#22](https://github.com/rosslight/Darp.Luau.Native/issues/22)) ([3b02277](https://github.com/rosslight/Darp.Luau.Native/commit/3b02277238b4873dd08902e6f1aedafd468d6a2d))

## [0.7.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.6.1+luau.0.741...v0.7.0+luau.0.741) (2026-10-08)


### Features

* let only the host resume a coroutine that waits in a callback ([61b3f78](https://github.com/rosslight/Darp.Luau.Native/commit/61b3f78346272f4666c9b5ead9cb85cc14f7d317))

## [0.6.1+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.6.0+luau.0.741...v0.6.1+luau.0.741) (2026-10-07)


### Bug Fixes

* avoid state initialization crashes on Windows arm64 ([#18](https://github.com/rosslight/Darp.Luau.Native/issues/18)) ([3f5994a](https://github.com/rosslight/Darp.Luau.Native/commit/3f5994a1a148ad02ac724c18a6959805e6a6d11c))

## [0.6.0+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.5.1+luau.0.741...v0.6.0+luau.0.741) (2026-10-06)


### Features

* let managed callbacks yield through the callback trampoline ([#16](https://github.com/rosslight/Darp.Luau.Native/issues/16)) ([efb358f](https://github.com/rosslight/Darp.Luau.Native/commit/efb358f023fac23d3e5c8f452711273888db64fc))

## [0.5.1+luau.0.741](https://github.com/rosslight/Darp.Luau.Native/compare/v0.5.0+luau.0.741...v0.5.1+luau.0.741) (2026-10-05)


### Dependencies

* **luau:** bump to 0.741 ([#13](https://github.com/rosslight/Darp.Luau.Native/issues/13)) ([65d3f32](https://github.com/rosslight/Darp.Luau.Native/commit/65d3f324b5a968140797eea729f9ed38fabaaba2))

## [0.5.0+luau.0.726](https://github.com/rosslight/Darp.Luau.Native/compare/v0.4.1+luau.0.726...v0.5.0+luau.0.726) (2026-06-23)


### Features

* Add trampoline functions for callbacks ([#12](https://github.com/rosslight/Darp.Luau.Native/issues/12)) ([42da4cd](https://github.com/rosslight/Darp.Luau.Native/commit/42da4cd225f5183ebae66a4cc1ea0fbc61e7a188))


### Dependencies

* **luau:** bump to 0.726 ([#10](https://github.com/rosslight/Darp.Luau.Native/issues/10)) ([c8aa24d](https://github.com/rosslight/Darp.Luau.Native/commit/c8aa24d0457baed98a91a4463e2f309f7db1775a))

## [0.4.1+luau.0.712](https://github.com/rosslight/Darp.Luau.Native/compare/v0.4.0+luau.0.712...v0.4.1+luau.0.712) (2026-03-18)


### Dependencies

* **luau:** bump to 0.712 ([#7](https://github.com/rosslight/Darp.Luau.Native/issues/7)) ([d90f9a3](https://github.com/rosslight/Darp.Luau.Native/commit/d90f9a306965707d7759ab2b86ddd3f037edc2c5))

## [0.4.0+luau.0.708](https://github.com/rosslight/Darp.Luau.Native/compare/v0.3.0+luau.0.708...v0.4.0+luau.0.708) (2026-02-26)


### Features

* Export require functions ([#6](https://github.com/rosslight/Darp.Luau.Native/issues/6)) ([a9bad18](https://github.com/rosslight/Darp.Luau.Native/commit/a9bad182ae90c882520698c4bdfd627a8a2a35b6))


### Bug Fixes

* Mark lua_error as obsolete to avoid misuse ([#4](https://github.com/rosslight/Darp.Luau.Native/issues/4)) ([16a9dcb](https://github.com/rosslight/Darp.Luau.Native/commit/16a9dcb7950c9c9e8ef1a4d722868da244c96696))

## [0.3.0+luau.0.708](https://github.com/rosslight/Darp.Luau.Native/compare/v0.2.0+luau.0.708...v0.3.0+luau.0.708) (2026-02-16)


### Features

* Add luau_free ([ec2eac9](https://github.com/rosslight/Darp.Luau.Native/commit/ec2eac990a1e8c1dfc93a2ecacda4a71264480c5))

## [0.2.0+luau.0.708](https://github.com/rosslight/darp.luau.native/compare/v0.1.0+luau.0.708...v0.2.0+luau.0.708) (2026-02-16)


### Features

* Add missing functions and macros ([4d7aaad](https://github.com/rosslight/darp.luau.native/commit/4d7aaad62db63d9fd1a91b15382ac01125ebd311))

## [0.1.0+luau.0.708](https://github.com/rosslight/darp.luau.native/compare/v0.0.0+luau.0.708...v0.1.0+luau.0.708) (2026-02-15)


### Features

* Include compiler functions and important constants ([2ee85b5](https://github.com/rosslight/darp.luau.native/commit/2ee85b5994df60333646d11e835cc6a360a8779a))


### Bug Fixes

* Build props file corrected ([5df27c3](https://github.com/rosslight/darp.luau.native/commit/5df27c320a57c6ce95e240e376adb5e138c528b3))
