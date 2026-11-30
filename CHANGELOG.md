# Changelog

## [0.3.4](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.3.3...railwayapp-gitlab-v0.3.4) (2026-11-30)


### Chores

* **deps:** update gitlab/gitlab-ce docker tag to v19.2.11 ([#35](https://github.com/vergissberlin/railwayapp-gitlab/issues/35)) ([00d37b6](https://github.com/vergissberlin/railwayapp-gitlab/commit/00d37b6b84d74137e90fed376c04689eff23754e))

## [0.3.3](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.3.2...railwayapp-gitlab-v0.3.3) (2026-10-30)


### Bug Fixes

* persist SSH host keys on the volume ([#32](https://github.com/vergissberlin/railwayapp-gitlab/issues/32)) ([8940347](https://github.com/vergissberlin/railwayapp-gitlab/commit/8940347ac7bf954d0736e216801d9ff6807483e9))

## [0.3.2](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.3.1...railwayapp-gitlab-v0.3.2) (2026-10-30)


### Chores

* **deps:** update gitlab/gitlab-ce docker tag to v19.2.10 ([#30](https://github.com/vergissberlin/railwayapp-gitlab/issues/30)) ([09746de](https://github.com/vergissberlin/railwayapp-gitlab/commit/09746de5ff40c22cc42ce725544ac022ad6793a4))

## [0.3.1](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.3.0...railwayapp-gitlab-v0.3.1) (2026-10-28)


### Bug Fixes

* persist gitlab-secrets.json on the volume ([#27](https://github.com/vergissberlin/railwayapp-gitlab/issues/27)) ([65aecd0](https://github.com/vergissberlin/railwayapp-gitlab/commit/65aecd0415a1a3380b0d3cf678fda53ec46662a5))

## [0.3.0](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.2.4...railwayapp-gitlab-v0.3.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* upgrade GitLab to 19.2.9 (required stop) with upgrade guard ([#24](https://github.com/vergissberlin/railwayapp-gitlab/issues/24))

### Features

* upgrade GitLab to 19.2.9 (required stop) with upgrade guard ([#24](https://github.com/vergissberlin/railwayapp-gitlab/issues/24)) ([c248fa4](https://github.com/vergissberlin/railwayapp-gitlab/commit/c248fa4f53ebd8174a2a64d6460a54a762b0528b))


### Chores

* release 0.3.0 ([#26](https://github.com/vergissberlin/railwayapp-gitlab/issues/26)) ([9a24743](https://github.com/vergissberlin/railwayapp-gitlab/commit/9a247431aaf681ca0011f2013372ce10aef3c056))

## [0.2.4](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.2.3...railwayapp-gitlab-v0.2.4) (2026-10-28)


### Bug Fixes

* allow workhorse internal API host 0.0.0.0:8181 ([#22](https://github.com/vergissberlin/railwayapp-gitlab/issues/22)) ([171ad50](https://github.com/vergissberlin/railwayapp-gitlab/commit/171ad502ddb74310e66a6d93261e708029fc0038))

## [0.2.3](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.2.2...railwayapp-gitlab-v0.2.3) (2026-10-28)


### Chores

* **deps:** update gitlab/gitlab-ce docker tag to v18.11.13 ([#17](https://github.com/vergissberlin/railwayapp-gitlab/issues/17)) ([946ab91](https://github.com/vergissberlin/railwayapp-gitlab/commit/946ab914bed1da3794faccd3d1862777f1d8554a))

## [0.2.2](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.2.1...railwayapp-gitlab-v0.2.2) (2026-10-28)


### Bug Fixes

* memory-constrained GitLab defaults and prominent RAM minimum ([#20](https://github.com/vergissberlin/railwayapp-gitlab/issues/20)) ([efcc36e](https://github.com/vergissberlin/railwayapp-gitlab/commit/efcc36ebaf407ca0900bce2b7bfd1cf1cf575617))


### Documentation

* fix Railway deploy button link and add template forum link ([#18](https://github.com/vergissberlin/railwayapp-gitlab/issues/18)) ([85cd146](https://github.com/vergissberlin/railwayapp-gitlab/commit/85cd146e0b33c9d0566727e85aa687fa828901ec))

## [0.2.1](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.2.0...railwayapp-gitlab-v0.2.1) (2026-10-21)


### Bug Fixes

* disable Let's Encrypt behind Railway's TLS proxy and document RAM needs ([#16](https://github.com/vergissberlin/railwayapp-gitlab/issues/16)) ([435deb4](https://github.com/vergissberlin/railwayapp-gitlab/commit/435deb46c03212d8af505f5ebefd1bb349a119e5))


### Chores

* **deps:** update gitlab/gitlab-ce docker tag to v18.11.12 ([#12](https://github.com/vergissberlin/railwayapp-gitlab/issues/12)) ([7cd1a0c](https://github.com/vergissberlin/railwayapp-gitlab/commit/7cd1a0cc235c7edb87f43168456a15692bcc0cec))

## [0.2.0](https://github.com/vergissberlin/railwayapp-gitlab/compare/railwayapp-gitlab-v0.1.0...railwayapp-gitlab-v0.2.0) (2026-08-20)


### Features

* add railway-template.json metadata ([3749eef](https://github.com/vergissberlin/railwayapp-gitlab/commit/3749eef68541a2a87c1112756a38b2b7c253085b))


### Bug Fixes

* add missing MIT LICENSE file ([#14](https://github.com/vergissberlin/railwayapp-gitlab/issues/14)) ([faca19c](https://github.com/vergissberlin/railwayapp-gitlab/commit/faca19c9ac238f99dfed6860258ebef7757fdc0c))
* drop internal port from external_url to fix host-authorization block ([22e7a4c](https://github.com/vergissberlin/railwayapp-gitlab/commit/22e7a4c84f02725b8779e115c53226e82b08db8f))
* enforce persistent volume guidance for Railway deploys ([f52402c](https://github.com/vergissberlin/railwayapp-gitlab/commit/f52402c7dfa681c2bbccaf4c129fc3514429e18b))
* remove misleading plaintext password placeholder, add CHANGELOG.md ([#11](https://github.com/vergissberlin/railwayapp-gitlab/issues/11)) ([cb2d326](https://github.com/vergissberlin/railwayapp-gitlab/commit/cb2d326a0c897764ff5f24c9daaaf173d111091e))
* resync badge footer with current template registry ([#9](https://github.com/vergissberlin/railwayapp-gitlab/issues/9)) ([7c44490](https://github.com/vergissberlin/railwayapp-gitlab/commit/7c44490149c7445b8d01f73db2c0bc21784c0f9b))
* update GitLab configuration in docker-entrypoint.sh and modify healthcheck path in railway.toml ([d680fcf](https://github.com/vergissberlin/railwayapp-gitlab/commit/d680fcf538212f5082d5a65f3d00bf9d28afae4d))
* use RELEASE_PLEASE_TOKEN instead of GITHUB_TOKEN in release-please workflow ([987626c](https://github.com/vergissberlin/railwayapp-gitlab/commit/987626c21803776f1a51272a63576d71be79ee29))
* use RELEASE_PLEASE_TOKEN instead of GITHUB_TOKEN in release-please workflow ([2fa4400](https://github.com/vergissberlin/railwayapp-gitlab/commit/2fa4400fe3ba922489c57e48402e0ac0ede588bb))


### Documentation

* add app icon asset and README preview ([e9ed68c](https://github.com/vergissberlin/railwayapp-gitlab/commit/e9ed68ca6b0e62b83b73fca3f32a5f7b7db519f6))
* add architecture diagram to README ([#13](https://github.com/vergissberlin/railwayapp-gitlab/issues/13)) ([89084fb](https://github.com/vergissberlin/railwayapp-gitlab/commit/89084fb82788ce9a302dfb2257b05087e4d8defe))
* add flat template header banner with software logo ([a5dd0fb](https://github.com/vergissberlin/railwayapp-gitlab/commit/a5dd0fb5639d1438dd83ce83c2aacf231bc6e931))
* add public domain setup and post-deploy checklist to README ([029d1d2](https://github.com/vergissberlin/railwayapp-gitlab/commit/029d1d2b6d4c9c8be07c4066de28d1eaccf61202))
* add Railway deploy runbook to README for setup guidance ([68d66d0](https://github.com/vergissberlin/railwayapp-gitlab/commit/68d66d08eba5a27c7d00085999308e95f6f37b8a))
* add referral code to deploy button ([d10a25a](https://github.com/vergissberlin/railwayapp-gitlab/commit/d10a25abffc8824cec825ee7b9764432c083007c))
* add software badge footer to template README ([66918df](https://github.com/vergissberlin/railwayapp-gitlab/commit/66918df19a56577039ed37e652e14f70b13bc502))
* normalize deploy button links to referral schema ([4050bf3](https://github.com/vergissberlin/railwayapp-gitlab/commit/4050bf37168016993fb805f8493c13a328d00df6))
* refresh shared template footer badges ([45a3e56](https://github.com/vergissberlin/railwayapp-gitlab/commit/45a3e56a6ee40f51168ea6e560c2fc294f7a5d56))
* remove empty line in README ([e59cab0](https://github.com/vergissberlin/railwayapp-gitlab/commit/e59cab0e5df5bf8409c2dd48454d33d12f2f324d))
* remove redundant comment in README footer ([bd64ccb](https://github.com/vergissberlin/railwayapp-gitlab/commit/bd64ccb25ad2e5d117fad229060ed66f2dee572b))
* rename AGENT.md to AGENTS.md ([#10](https://github.com/vergissberlin/railwayapp-gitlab/issues/10)) ([a3019ec](https://github.com/vergissberlin/railwayapp-gitlab/commit/a3019ec62d1d48e029626d87e7b0943e0adc2d71))
* replace README footer with shared badge footer ([07a2c1e](https://github.com/vergissberlin/railwayapp-gitlab/commit/07a2c1e9e27fdb55f116ba0c50360b7eb1892dbe))
* sync template header and cross-repo footer badges ([a199a3d](https://github.com/vergissberlin/railwayapp-gitlab/commit/a199a3db905fc403c47e6aac5e171c7480f86874))
* sync template header and cross-repo footer badges ([e2a7359](https://github.com/vergissberlin/railwayapp-gitlab/commit/e2a7359dcc4f7202ccc89316a641108be7dde395))
* use condensed shared footer badges in README ([d83789a](https://github.com/vergissberlin/railwayapp-gitlab/commit/d83789ad49088565ada6742f75900f7127c8bd6b))


### Chores

* add initial Railway template for gitlab ([16d0bc0](https://github.com/vergissberlin/railwayapp-gitlab/commit/16d0bc069b594fb69bb91b554a635c0b93d13fb0))
* add release-please workflow and template polish ([34d6601](https://github.com/vergissberlin/railwayapp-gitlab/commit/34d66015cf5baacd51c9fd85ed7b343865470d9e))
* Configure Renovate ([e404973](https://github.com/vergissberlin/railwayapp-gitlab/commit/e4049732d217d5dc0f7a8aad02f93ee0de0a09b7))
* **deps:** update gitlab/gitlab-ce docker tag to v18 ([54d6e1b](https://github.com/vergissberlin/railwayapp-gitlab/commit/54d6e1b3a7c3c2892ef0299217ecf77e0e9037f6))
* **deps:** update gitlab/gitlab-ce docker tag to v18 ([e99d4b3](https://github.com/vergissberlin/railwayapp-gitlab/commit/e99d4b30c7ff1c4ad8b03ed02ae5864400748ae9))
* **deps:** update gitlab/gitlab-ce docker tag to v18.11.7 ([#7](https://github.com/vergissberlin/railwayapp-gitlab/issues/7)) ([de62baf](https://github.com/vergissberlin/railwayapp-gitlab/commit/de62bafbbd8fc56fc18be7dce9301d9ed8951c19))
* update shared template footer ([358d6c4](https://github.com/vergissberlin/railwayapp-gitlab/commit/358d6c4a36a0fc591cdf9fd9f8a4b8fccbc999bb))
* update shared template footer ([58c4efd](https://github.com/vergissberlin/railwayapp-gitlab/commit/58c4efd0611f808587cc825befac0ebab12251a9))

## Changelog
