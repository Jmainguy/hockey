# Changelog

## [1.15.2](https://github.com/Jmainguy/hockey/compare/v1.15.1...v1.15.2) (2026-12-07)


### Bug Fixes

* **deps:** use shared Go workflows v2.1.2 ([3d1a08e](https://github.com/Jmainguy/hockey/commit/3d1a08e26146193631e91a09bc46e8e7564a131d))

## [1.15.1](https://github.com/Jmainguy/hockey/compare/v1.15.0...v1.15.1) (2026-12-07)


### Bug Fixes

* **deps:** update module github.com/alicebob/miniredis/v2 to v2.41.0 ([#52](https://github.com/Jmainguy/hockey/issues/52)) ([e637481](https://github.com/Jmainguy/hockey/commit/e637481953e31db1d786b244b07ecfdcf79cac8d))
* **deps:** update module github.com/redis/go-redis/v9 to v9.24.1 ([#51](https://github.com/Jmainguy/hockey/issues/51)) ([c62ed14](https://github.com/Jmainguy/hockey/commit/c62ed1487ccf4ec7537bf22b926227e9410075c5))

## [1.15.0](https://github.com/Jmainguy/hockey/compare/v1.14.1...v1.15.0) (2026-10-02)


### Features

* add player and team media galleries with fresher data ([229c04b](https://github.com/Jmainguy/hockey/commit/229c04bd07caf6e7e09b21d52ef69cf56a61b98b))


### Bug Fixes

* handle photo proxy response close ([faafdaa](https://github.com/Jmainguy/hockey/commit/faafdaacc63bdc3ec7a609dcc883c608c285c0e6))

## [1.14.1](https://github.com/Jmainguy/hockey/compare/v1.14.0...v1.14.1) (2026-09-22)


### Bug Fixes

* **ui:** improve score order and contrast and remove cache notices ([d7f45e0](https://github.com/Jmainguy/hockey/commit/d7f45e0716229c05e93919699f0946c0c835b85c))

## [1.14.0](https://github.com/Jmainguy/hockey/compare/v1.13.0...v1.14.0) (2026-09-22)


### Features

* launch barnwide with resilient feeds and historical seasons ([9ab9fd8](https://github.com/Jmainguy/hockey/commit/9ab9fd8d1290f49a8b58494c64563a31a74ad618))


### Bug Fixes

* address release lint checks and malformed ice time ([3c820f9](https://github.com/Jmainguy/hockey/commit/3c820f9f0a2fbcb5afbbf958217525d502e7a5b2))
* **build:** retain redis test dependencies after upstream merge ([142e52b](https://github.com/Jmainguy/hockey/commit/142e52b8a7f7210c8e6f62dd5e4d447ee1e620a1))

## [1.13.0](https://github.com/Jmainguy/hockey/compare/v1.12.1...v1.13.0) (2026-08-23)


### Features

* roll over to the 2026-27 NHL season ([fcccaea](https://github.com/Jmainguy/hockey/commit/fcccaea411758453288767f21e5fd83facab2c02))

## [1.12.1](https://github.com/Jmainguy/hockey/compare/v1.12.0...v1.12.1) (2026-04-27)


### Bug Fixes

* **deps:** update module golang.org/x/time to v0.15.0 ([4068936](https://github.com/Jmainguy/hockey/commit/4068936c133595b1d84af440e6f6a1657779be81))
* **deps:** update module golang.org/x/time to v0.15.0 ([e34f182](https://github.com/Jmainguy/hockey/commit/e34f1825bca3d594fab997ce596122d474a716f8))
* replace deprecated redis SetNX and ZRangeByScore ([fbeb6aa](https://github.com/Jmainguy/hockey/commit/fbeb6aab5c8d09ad1674a05b529ad61ac479f5bf))

## [1.12.0](https://github.com/Jmainguy/hockey/compare/v1.11.2...v1.12.0) (2026-04-27)


### Features

* document conventional commits in README ([6c57b4f](https://github.com/Jmainguy/hockey/commit/6c57b4f976ade0c1c19a53ba317b663f4b4fa787))

## [1.11.2](https://github.com/Jmainguy/hockey/compare/v1.11.1...v1.11.2) (2026-02-10)


### Bug Fixes

* update prospects loading ([663a673](https://github.com/Jmainguy/hockey/commit/663a6737c7ffa7a05dc14633fdf9cf0209352de7))

## [1.11.1](https://github.com/Jmainguy/hockey/compare/v1.11.0...v1.11.1) (2026-02-10)


### Bug Fixes

* fixed linting errors ([4af8cd6](https://github.com/Jmainguy/hockey/commit/4af8cd6cfde25417a76d42286a4c754034a440a8))
* prospects ([e0859f4](https://github.com/Jmainguy/hockey/commit/e0859f4a3bf89c1b9d7f6164d6750ba8d9e598ea))
* use prospects correct key ([1ee922e](https://github.com/Jmainguy/hockey/commit/1ee922e6afe2e3c8017d024d8d09e9387488279a))

## [1.11.0](https://github.com/Jmainguy/hockey/compare/v1.10.1...v1.11.0) (2026-02-09)


### Features

* rethink caching strategy ([7c5435c](https://github.com/Jmainguy/hockey/commit/7c5435cec26ce774184dad2c552f831910a8f896))

## [1.10.1](https://github.com/Jmainguy/hockey/compare/v1.10.0...v1.10.1) (2026-02-09)


### Bug Fixes

* update schedule / home pages ([533384e](https://github.com/Jmainguy/hockey/commit/533384e24b67f8b4a2682b8b3e538edb05bbce78))

## [1.10.0](https://github.com/Jmainguy/hockey/compare/v1.9.1...v1.10.0) (2026-02-09)


### Features

* support olympic teams ([af9d978](https://github.com/Jmainguy/hockey/commit/af9d97837edd2fa8ba9aa0c9d5e42604bf87d230))

## [1.9.1](https://github.com/Jmainguy/hockey/compare/v1.9.0...v1.9.1) (2026-01-05)


### Bug Fixes

* cache players wrong ([4e40a48](https://github.com/Jmainguy/hockey/commit/4e40a48d6e0fac4e2223ed6da5fb8739dc477ebb))

## [1.9.0](https://github.com/Jmainguy/hockey/compare/v1.8.0...v1.9.0) (2026-01-04)


### Features

* add redis caching ([00e224b](https://github.com/Jmainguy/hockey/commit/00e224b77ee9edc0b40ed9120e10d6a707c3c8c2))


### Bug Fixes

* winnipeg no longer maps to njd ([b673585](https://github.com/Jmainguy/hockey/commit/b673585bf660f4823e8f0b374c369c166f57c763))

## [1.8.0](https://github.com/Jmainguy/hockey/compare/v1.7.0...v1.8.0) (2026-01-03)


### Features

* add radio links and clock ([66ef606](https://github.com/Jmainguy/hockey/commit/66ef6065311dfe5559bb4d6f9d23fd1739bb8b6c))


### Bug Fixes

* standings indicator for schedule page ([96f013f](https://github.com/Jmainguy/hockey/commit/96f013f42330b35a0721fccbcae1fd2aefb565b5))

## [1.7.0](https://github.com/Jmainguy/hockey/compare/v1.6.0...v1.7.0) (2025-12-17)


### Features

* add coach page to allow line customization ([59f054e](https://github.com/Jmainguy/hockey/commit/59f054e261291f5e5a575764c7ade871fd3e3689))
* add player bios ([1c000fa](https://github.com/Jmainguy/hockey/commit/1c000fa2cf979d8ca14ed69d1f2b05068dfb569f))
* add trivia ([6d283a3](https://github.com/Jmainguy/hockey/commit/6d283a37e61a96076812132025658ee18b653858))
* added scores / schedules to see upcoming games, and past results ([79534d2](https://github.com/Jmainguy/hockey/commit/79534d22cdf8670f52f0bbbb2ee5ec4cb232ca38))
* added team schedule calander with monthly record ([4e1f20a](https://github.com/Jmainguy/hockey/commit/4e1f20ab592b35c93c2b5193a1244b517fe9521a))
* initial release ([f718dae](https://github.com/Jmainguy/hockey/commit/f718dae97eba67a8b8bab230a0192bd0a6f05786))
* support prospects data, ticket links on games ([2f95098](https://github.com/Jmainguy/hockey/commit/2f95098124704ae4d75aa83c7d12ed044157a383))
* team news / transaction pages, new headers ([de759d6](https://github.com/Jmainguy/hockey/commit/de759d60f9bf4f2a50a7b107c76806dcbd3ac342))
* update standings page to have more informaiton ([3d01505](https://github.com/Jmainguy/hockey/commit/3d015055974a239270ef738d6a0ae4b44e28b1c3))
* upgrade scoring page to have videos and links ([c39ee8a](https://github.com/Jmainguy/hockey/commit/c39ee8a594edc8193e868703633eb8f19072db03))


### Bug Fixes

* detroit and other teams dont always tag transactions ([bd5b728](https://github.com/Jmainguy/hockey/commit/bd5b72856e8252591f597d105723477db2f9db27))
* less info per team on standings for mobile ([38419b7](https://github.com/Jmainguy/hockey/commit/38419b7c4416d35d4ad7a4e32f1c9ad5b97377e1))
* linting issues ([5257076](https://github.com/Jmainguy/hockey/commit/5257076505ffc584fee3caad9da4945b10399bf3))
* make mobile better ([660f6c7](https://github.com/Jmainguy/hockey/commit/660f6c789a3773ec23da808f0ffeebe3e5be3891))
* make mobile calander more visually appealing ([26f5c63](https://github.com/Jmainguy/hockey/commit/26f5c639146a721fe2f8bdf187be2217c2e57c76))
* make mobile standings more clear ([3e53699](https://github.com/Jmainguy/hockey/commit/3e536991d8a7adabd0e3bb457b6b6aa5743cbb56))
* mobile optmization for standings / player pages ([378a2de](https://github.com/Jmainguy/hockey/commit/378a2de60573349b22d4f91ab07c91af46f9dfe9))
* more modal for mobile ([6342fd2](https://github.com/Jmainguy/hockey/commit/6342fd2e2b0d9d00659b867bdf70f73e14901e8d))
* optimize mobile team selector ([09a8b70](https://github.com/Jmainguy/hockey/commit/09a8b70181e0e203ca3bb70cf3b08d26a2813553))
* optmize headers / menu on mobile ([ab7dfcb](https://github.com/Jmainguy/hockey/commit/ab7dfcb33e899044b66a3fb68cc02db90b26664f))
* optmize team search on mobile ([a5d6f49](https://github.com/Jmainguy/hockey/commit/a5d6f49ce3b20557648236de84da1d60dce359e3))
* trigger ci ([7bc2419](https://github.com/Jmainguy/hockey/commit/7bc2419e91275e5c96dd00fec781ab35cb07489c))
* try a differnt mobile layout ([585d0ce](https://github.com/Jmainguy/hockey/commit/585d0ce4a167b7021a071b4a611ba766589607f7))
* update goalie stats on team roster page ([c6b0359](https://github.com/Jmainguy/hockey/commit/c6b035988226da84d76fd6527373361fdde88355))
* update mobile ui for gameday ([607f7c4](https://github.com/Jmainguy/hockey/commit/607f7c4a0d576904725d9aff4a633463d740f061))

## [1.6.0](https://github.com/Jmainguy/hockey/compare/v1.5.4...v1.6.0) (2025-12-14)


### Features

* upgrade scoring page to have videos and links ([c39ee8a](https://github.com/Jmainguy/hockey/commit/c39ee8a594edc8193e868703633eb8f19072db03))

## [1.5.4](https://github.com/Jmainguy/hockey/compare/v1.5.3...v1.5.4) (2025-12-13)


### Bug Fixes

* more modal for mobile ([6342fd2](https://github.com/Jmainguy/hockey/commit/6342fd2e2b0d9d00659b867bdf70f73e14901e8d))

## [1.5.3](https://github.com/Jmainguy/hockey/compare/v1.5.2...v1.5.3) (2025-12-13)


### Bug Fixes

* less info per team on standings for mobile ([38419b7](https://github.com/Jmainguy/hockey/commit/38419b7c4416d35d4ad7a4e32f1c9ad5b97377e1))

## [1.5.2](https://github.com/Jmainguy/hockey/compare/v1.5.1...v1.5.2) (2025-12-13)


### Bug Fixes

* try a differnt mobile layout ([585d0ce](https://github.com/Jmainguy/hockey/commit/585d0ce4a167b7021a071b4a611ba766589607f7))

## [1.5.1](https://github.com/Jmainguy/hockey/compare/v1.5.0...v1.5.1) (2025-12-13)


### Bug Fixes

* make mobile standings more clear ([3e53699](https://github.com/Jmainguy/hockey/commit/3e536991d8a7adabd0e3bb457b6b6aa5743cbb56))

## [1.5.0](https://github.com/Jmainguy/hockey/compare/v1.4.4...v1.5.0) (2025-12-13)


### Features

* update standings page to have more informaiton ([3d01505](https://github.com/Jmainguy/hockey/commit/3d015055974a239270ef738d6a0ae4b44e28b1c3))

## [1.4.4](https://github.com/Jmainguy/hockey/compare/v1.4.3...v1.4.4) (2025-12-13)


### Bug Fixes

* mobile optmization for standings / player pages ([378a2de](https://github.com/Jmainguy/hockey/commit/378a2de60573349b22d4f91ab07c91af46f9dfe9))

## [1.4.3](https://github.com/Jmainguy/hockey/compare/v1.4.2...v1.4.3) (2025-12-13)


### Bug Fixes

* optimize mobile team selector ([09a8b70](https://github.com/Jmainguy/hockey/commit/09a8b70181e0e203ca3bb70cf3b08d26a2813553))

## [1.4.2](https://github.com/Jmainguy/hockey/compare/v1.4.1...v1.4.2) (2025-12-13)


### Bug Fixes

* detroit and other teams dont always tag transactions ([bd5b728](https://github.com/Jmainguy/hockey/commit/bd5b72856e8252591f597d105723477db2f9db27))
* optmize team search on mobile ([a5d6f49](https://github.com/Jmainguy/hockey/commit/a5d6f49ce3b20557648236de84da1d60dce359e3))

## [1.4.1](https://github.com/Jmainguy/hockey/compare/v1.4.0...v1.4.1) (2025-12-13)


### Bug Fixes

* optmize headers / menu on mobile ([ab7dfcb](https://github.com/Jmainguy/hockey/commit/ab7dfcb33e899044b66a3fb68cc02db90b26664f))

## [1.4.0](https://github.com/Jmainguy/hockey/compare/v1.3.2...v1.4.0) (2025-12-13)


### Features

* add player bios ([1c000fa](https://github.com/Jmainguy/hockey/commit/1c000fa2cf979d8ca14ed69d1f2b05068dfb569f))
* team news / transaction pages, new headers ([de759d6](https://github.com/Jmainguy/hockey/commit/de759d60f9bf4f2a50a7b107c76806dcbd3ac342))

## [1.3.2](https://github.com/Jmainguy/hockey/compare/v1.3.1...v1.3.2) (2025-12-05)


### Bug Fixes

* make mobile calander more visually appealing ([26f5c63](https://github.com/Jmainguy/hockey/commit/26f5c639146a721fe2f8bdf187be2217c2e57c76))

## [1.3.1](https://github.com/Jmainguy/hockey/compare/v1.3.0...v1.3.1) (2025-12-05)


### Bug Fixes

* make mobile better ([660f6c7](https://github.com/Jmainguy/hockey/commit/660f6c789a3773ec23da808f0ffeebe3e5be3891))

## [1.3.0](https://github.com/Jmainguy/hockey/compare/v1.2.0...v1.3.0) (2025-12-05)


### Features

* support prospects data, ticket links on games ([2f95098](https://github.com/Jmainguy/hockey/commit/2f95098124704ae4d75aa83c7d12ed044157a383))

## [1.2.0](https://github.com/Jmainguy/hockey/compare/v1.1.0...v1.2.0) (2025-12-04)


### Features

* add coach page to allow line customization ([59f054e](https://github.com/Jmainguy/hockey/commit/59f054e261291f5e5a575764c7ade871fd3e3689))
* added scores / schedules to see upcoming games, and past results ([79534d2](https://github.com/Jmainguy/hockey/commit/79534d22cdf8670f52f0bbbb2ee5ec4cb232ca38))
* added team schedule calander with monthly record ([4e1f20a](https://github.com/Jmainguy/hockey/commit/4e1f20ab592b35c93c2b5193a1244b517fe9521a))


### Bug Fixes

* update goalie stats on team roster page ([c6b0359](https://github.com/Jmainguy/hockey/commit/c6b035988226da84d76fd6527373361fdde88355))

## [1.1.0](https://github.com/Jmainguy/hockey/compare/v1.0.0...v1.1.0) (2025-12-02)


### Features

* add trivia ([6d283a3](https://github.com/Jmainguy/hockey/commit/6d283a37e61a96076812132025658ee18b653858))


### Bug Fixes

* trigger ci ([7bc2419](https://github.com/Jmainguy/hockey/commit/7bc2419e91275e5c96dd00fec781ab35cb07489c))

## 1.0.0 (2025-11-24)


### Features

* initial release ([f718dae](https://github.com/Jmainguy/hockey/commit/f718dae97eba67a8b8bab230a0192bd0a6f05786))


### Bug Fixes

* linting issues ([5257076](https://github.com/Jmainguy/hockey/commit/5257076505ffc584fee3caad9da4945b10399bf3))
