# Changelog

## [1.14.3](https://github.com/moneymikeMD/ai-toolkit/compare/v1.14.2...v1.14.3) (2026-12-20)


### Bug Fixes

* **comment-lint:** skip files git marks linguist-generated ([556dc4f](https://github.com/moneymikeMD/ai-toolkit/commit/556dc4f9f054758754ad339a92d28b575979b504))

## [1.14.2](https://github.com/moneymikeMD/ai-toolkit/compare/v1.14.1...v1.14.2) (2026-11-26)


### Bug Fixes

* **known-issue:** say a fixed entry is deleted, and add remove to do it ([#96](https://github.com/moneymikeMD/ai-toolkit/issues/96)) ([ad8f438](https://github.com/moneymikeMD/ai-toolkit/commit/ad8f438f5da24fa9cb57968dec841bc046d04ddb))

## [1.14.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.14.0...v1.14.1) (2026-11-26)


### Bug Fixes

* **eval-weekly:** compare a group baseline row with its cases' mean, and fail a run the ceiling cut short (NWM-273) ([#94](https://github.com/moneymikeMD/ai-toolkit/issues/94)) ([3059a8e](https://github.com/moneymikeMD/ai-toolkit/commit/3059a8e2b0784e04f160d6f893772e0625e222d9))

## [1.14.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.13.0...v1.14.0) (2026-11-26)


### Features

* **eval-weekly:** run a plugin's eval suite against its baseline and name every case that fell (NWM-258) ([#92](https://github.com/moneymikeMD/ai-toolkit/issues/92)) ([64879a5](https://github.com/moneymikeMD/ai-toolkit/commit/64879a50242253675c21ed710837e59d567fb191))

## [1.13.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.12.0...v1.13.0) (2026-11-26)


### Features

* **agent-skill-lint:** lint agent bodies and SKILL.md files (NWM-253) ([#90](https://github.com/moneymikeMD/ai-toolkit/issues/90)) ([0a18b81](https://github.com/moneymikeMD/ai-toolkit/commit/0a18b815bd06d9acad4051d78d68798e7870e94a))
* **script-analytics:** flag a much-used script with no selftest as promote? (LAB-855) ([#89](https://github.com/moneymikeMD/ai-toolkit/issues/89)) ([26e5910](https://github.com/moneymikeMD/ai-toolkit/commit/26e59105a2198f5275b45de5169b31f93187654e))

## [1.12.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.11.1...v1.12.0) (2026-11-08)


### Features

* **land-core:** --item batch mode, one merge train, one lint, one push (NWM-205) ([#86](https://github.com/moneymikeMD/ai-toolkit/issues/86)) ([8c6374b](https://github.com/moneymikeMD/ai-toolkit/commit/8c6374b47249b43d52410ee6b6ac0aa1f543ab15))

## [1.11.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.11.0...v1.11.1) (2026-10-21)


### Bug Fixes

* **release-publish:** accept owner-authored release-please PRs ([#84](https://github.com/moneymikeMD/ai-toolkit/issues/84)) ([1a08aee](https://github.com/moneymikeMD/ai-toolkit/commit/1a08aeedcbb06e8f40e2e203a19de87589fa36f8))

## [1.11.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.10.1...v1.11.0) (2026-10-17)


### Features

* **actions:** notify-buzz posts to a Buzz webhook workflow (LAB-622) ([#82](https://github.com/moneymikeMD/ai-toolkit/issues/82)) ([02a9e82](https://github.com/moneymikeMD/ai-toolkit/commit/02a9e82a9f426479cd79a2e6d8cacbdad96ce950))

## [1.10.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.10.0...v1.10.1) (2026-10-16)


### Bug Fixes

* **scripts:** decisions.sh parses under bash 3.2 (NWM-202) ([#79](https://github.com/moneymikeMD/ai-toolkit/issues/79)) ([3dcdde7](https://github.com/moneymikeMD/ai-toolkit/commit/3dcdde713d5c574e179844ee231dcc836a0d60fc))

## [1.10.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.9.1...v1.10.0) (2026-10-16)


### Features

* **scripts:** decisions.sh writes one record per decision with no index (NWM-202) ([#77](https://github.com/moneymikeMD/ai-toolkit/issues/77)) ([f6bb9fe](https://github.com/moneymikeMD/ai-toolkit/commit/f6bb9fed25e6c8003b6dbf3bdde7f8368086ed66))

## [1.9.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.9.0...v1.9.1) (2026-10-13)


### Bug Fixes

* **cost:** script-analytics scores SubagentHandback reports and the FINDINGS tally, adds backfill-findings (NWM-200) ([#74](https://github.com/moneymikeMD/ai-toolkit/issues/74)) ([ae9a597](https://github.com/moneymikeMD/ai-toolkit/commit/ae9a5977a2552e3a2c5568610e919a0206a95c75))
* **scripts:** protections.sh and workspace.sh resolve their own PyYAML interpreter (NWM-201) ([#76](https://github.com/moneymikeMD/ai-toolkit/issues/76)) ([1d94e70](https://github.com/moneymikeMD/ai-toolkit/commit/1d94e709676a908c8652036024a9390db37bb50a))

## [1.9.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.8.3...v1.9.0) (2026-10-09)


### Features

* gen-settings writes only extra_agent_dirs, verbatim ([#70](https://github.com/moneymikeMD/ai-toolkit/issues/70)) ([0d1cf59](https://github.com/moneymikeMD/ai-toolkit/commit/0d1cf598d185b3da75612878efb6c4695dfe5125))

## [1.8.3](https://github.com/moneymikeMD/ai-toolkit/compare/v1.8.2...v1.8.3) (2026-10-02)


### Bug Fixes

* NWM-189 script-analytics.py accepts an optional cache_write_1h_per_mtok price column and prices the 1h cache-write split ([#67](https://github.com/moneymikeMD/ai-toolkit/issues/67)) ([cd0e830](https://github.com/moneymikeMD/ai-toolkit/commit/cd0e8305ee14b25ab438df44e9248845d58f0e78))

## [1.8.2](https://github.com/moneymikeMD/ai-toolkit/compare/v1.8.1...v1.8.2) (2026-09-26)


### Bug Fixes

* LAB-318 protections.sh indents the generated block from the entry key and inserts a missing visibility key ([#64](https://github.com/moneymikeMD/ai-toolkit/issues/64)) ([d865665](https://github.com/moneymikeMD/ai-toolkit/commit/d865665b1ca344a6ecf14369edde0bc7200b3b27))

## [1.8.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.8.0...v1.8.1) (2026-09-24)


### Bug Fixes

* NWM-179 release-publish.sh reads the manifest from the named repo and compares a component PR against its own key ([#62](https://github.com/moneymikeMD/ai-toolkit/issues/62)) ([8312209](https://github.com/moneymikeMD/ai-toolkit/commit/831220906d0f928e003eaebee51ee988ec85cbfe))

## [1.8.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.7.0...v1.8.0) (2026-09-24)


### Features

* script-analytics.py carries a sentinel line consumers verify before invoking it (NWM-160) ([#58](https://github.com/moneymikeMD/ai-toolkit/issues/58)) ([db8d66f](https://github.com/moneymikeMD/ai-toolkit/commit/db8d66feb18f3b660461cf38622b882a864dd19b))


### Bug Fixes

* NWM-176 land-core.sh removes the worktree an --allow-untracked landing proved clean, and matches allowed paths unquoted ([#61](https://github.com/moneymikeMD/ai-toolkit/issues/61)) ([b22cf5c](https://github.com/moneymikeMD/ai-toolkit/commit/b22cf5c32c1de2f8368dff8f12de10110064d793))

## [1.7.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.6.0...v1.7.0) (2026-09-24)


### Features

* NWM-175 land-core.sh --allow-untracked PATH exempts one untracked file from the branch-worktree check ([#57](https://github.com/moneymikeMD/ai-toolkit/issues/57)) ([7f9e456](https://github.com/moneymikeMD/ai-toolkit/commit/7f9e45625bac1e7ea4ef3c004f5414f427a01a9c))


### Bug Fixes

* LAB-317 workspace.sh accepts --root and --dry-run before the verb ([#55](https://github.com/moneymikeMD/ai-toolkit/issues/55)) ([daac82e](https://github.com/moneymikeMD/ai-toolkit/commit/daac82e4d7d35b719ba116eac5901c502c1b7ae1))

## [1.6.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.5.0...v1.6.0) (2026-09-21)


### Features

* add skill-routing, a zero-token SKILL.md description routing check ([fadf40c](https://github.com/moneymikeMD/ai-toolkit/commit/fadf40c540786e9306365ef79579241b31c98a4f))
* bar-check, a diff-scoped CI check for a quality bar being lowered ([14b73e6](https://github.com/moneymikeMD/ai-toolkit/commit/14b73e65644c36273b1b7ffcbc77082c0727bf74))


### Bug Fixes

* bar-check's declared exceptions no longer widen silently ([270fed3](https://github.com/moneymikeMD/ai-toolkit/commit/270fed3eebd8a60f61a72e54130b0ad20981f868))
* skill-routing masked usage errors and miscounted the rank-1 rate ([4183ced](https://github.com/moneymikeMD/ai-toolkit/commit/4183ced54c68edc39f3ea9fbce042f3fa191759e))

## [1.5.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.4.1...v1.5.0) (2026-09-20)


### Features

* add workspace.sh, a manifest runner for a multi-repo workspace ([#29](https://github.com/moneymikeMD/ai-toolkit/issues/29)) ([3fa071a](https://github.com/moneymikeMD/ai-toolkit/commit/3fa071a2d733c48151dfcd7acc58bac6815d1902))


### Bug Fixes

* no personal home directory in a public repo, plus a reusable gate for it ([#30](https://github.com/moneymikeMD/ai-toolkit/issues/30)) ([a4cd9d8](https://github.com/moneymikeMD/ai-toolkit/commit/a4cd9d8af9a9345a521d1a0b5397a5b52ee7d928))

## [1.4.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.4.0...v1.4.1) (2026-09-20)


### Bug Fixes

* **landing:** degrade unreadable branch rules and close the head-race in land-queue (WO-047) ([#26](https://github.com/moneymikeMD/ai-toolkit/issues/26)) ([974556a](https://github.com/moneymikeMD/ai-toolkit/commit/974556a55c5f9365ba19998848256dc1c95d4ece))

## [1.4.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.3.0...v1.4.0) (2026-09-20)


### Features

* **landing:** widen the derived admin bypass and close three freshness gaps (WO-045) ([#24](https://github.com/moneymikeMD/ai-toolkit/issues/24)) ([1f0fa5c](https://github.com/moneymikeMD/ai-toolkit/commit/1f0fa5caf029e1ca3a66325ad58f4a791c4ba54a))
* **mcp:** register the release MCP server for this repo (WO-029) ([#23](https://github.com/moneymikeMD/ai-toolkit/issues/23)) ([bf40c11](https://github.com/moneymikeMD/ai-toolkit/commit/bf40c11142d40d57b6cdd469db6ba0cb1ddc156e))

## [1.3.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.2.0...v1.3.0) (2026-09-20)


### Features

* **land-queue:** add scripts/land-queue.sh for wave landing ([#20](https://github.com/moneymikeMD/ai-toolkit/issues/20)) ([9f9f7ff](https://github.com/moneymikeMD/ai-toolkit/commit/9f9f7ff28fef01197db6f924034279aa588a3c24))
* **verify-run:** add a verify-block runner with the four rules built in ([#19](https://github.com/moneymikeMD/ai-toolkit/issues/19)) ([c8f35b3](https://github.com/moneymikeMD/ai-toolkit/commit/c8f35b34d4794d6283570610f22706e47abad46e))

## [1.2.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.1.0...v1.2.0) (2026-09-20)


### Features

* **pr-land:** merge a PR behind a required-check gate ([#17](https://github.com/moneymikeMD/ai-toolkit/issues/17)) ([f717cae](https://github.com/moneymikeMD/ai-toolkit/commit/f717cae25dc31472eab326c4025b9be676c9f219))

## [1.1.0](https://github.com/moneymikeMD/ai-toolkit/compare/v1.0.1...v1.1.0) (2026-09-19)


### Features

* **git-retry:** retry only transient git network failures ([#14](https://github.com/moneymikeMD/ai-toolkit/issues/14)) ([47934c9](https://github.com/moneymikeMD/ai-toolkit/commit/47934c993a7adff58aacbe75ec09ab6e9bfacc7d))

## [1.0.1](https://github.com/moneymikeMD/ai-toolkit/compare/v1.0.0...v1.0.1) (2026-09-19)


### Bug Fixes

* **comment-lint:** make report-only actually suppress the build failure ([#12](https://github.com/moneymikeMD/ai-toolkit/issues/12)) ([f6efde8](https://github.com/moneymikeMD/ai-toolkit/commit/f6efde867ccf25b2950b66beca13a1d5ce1210b8))

## [1.0.0](https://github.com/moneymikeMD/ai-toolkit/compare/v0.1.0...v1.0.0) (2026-09-18)


### Features

* comment-lint as a composite action and reusable workflow ([5b07920](https://github.com/moneymikeMD/ai-toolkit/commit/5b07920a94b8c2b8c708e46b35e918361b62a018))
