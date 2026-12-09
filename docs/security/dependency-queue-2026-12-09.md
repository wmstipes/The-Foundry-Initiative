# Dependency queue review — December 9, 2026

**Source baseline:** `main` at
`53924034706fdb871f0308965735056aa556f5d2`, the November 5 consolidation in
[PR #197](https://github.com/wmstipes/The-Foundry-Initiative/pull/197).

The queue contains fourteen Dependabot PRs. This maintenance change consolidates
eleven compatible updates, repairs the shared browser dependency audit failure,
and retains the approved Node 24 and Python 3.12 runtime baselines. Superseded
package/action PRs are closed after the replacement reaches `main`; their old
green checks do not establish acceptance of the combined change.

## Queue decisions

| Original PR | Selected change or disposition |
| --- | --- |
| [#200](https://github.com/wmstipes/The-Foundry-Initiative/pull/200) | Console `@vitejs/plugin-react` 6.2.1. |
| [#202](https://github.com/wmstipes/The-Foundry-Initiative/pull/202) | Console Vitest 5.1.2, including matching mocker/spy packages; this refreshes the older 5.1.0 proposal and aligns the two apps. |
| [#203](https://github.com/wmstipes/The-Foundry-Initiative/pull/203) | `docker/login-action` 4.8.0 at every use. |
| [#204](https://github.com/wmstipes/The-Foundry-Initiative/pull/204) | `actions/setup-python` 7.1.0 at every use. |
| [#205](https://github.com/wmstipes/The-Foundry-Initiative/pull/205) | Defer Pulse's Python 3.15 runtime migration to [issue #218](https://github.com/wmstipes/The-Foundry-Initiative/issues/218). |
| [#206](https://github.com/wmstipes/The-Foundry-Initiative/pull/206) | Defer Restaurant's Python 3.15 runtime migration to [issue #218](https://github.com/wmstipes/The-Foundry-Initiative/issues/218). |
| [#209](https://github.com/wmstipes/The-Foundry-Initiative/pull/209) | `actions/dependency-review-action` 5.0.1. |
| [#210](https://github.com/wmstipes/The-Foundry-Initiative/pull/210) | `actions/setup-go` 7.1.0. |
| [#212](https://github.com/wmstipes/The-Foundry-Initiative/pull/212) | Console `@types/react` 19.3.3; React and React DOM runtime versions remain aligned at 19.3.1. |
| [#213](https://github.com/wmstipes/The-Foundry-Initiative/pull/213) | `k8s.io/api`, `k8s.io/apimachinery`, and `k8s.io/client-go` 0.37.3 together; Go minimum remains 1.27.0. |
| [#214](https://github.com/wmstipes/The-Foundry-Initiative/pull/214) | Workbench Vite 8.4.1. |
| [#215](https://github.com/wmstipes/The-Foundry-Initiative/pull/215) | Workbench Vitest 5.1.2, including matching mocker/spy packages. |
| [#216](https://github.com/wmstipes/The-Foundry-Initiative/pull/216) | Restaurant development PyYAML 6.0.4; align the three workflow validator installation pins with it. |
| [#217](https://github.com/wmstipes/The-Foundry-Initiative/pull/217) | Close the Node 25 builder proposal. Node 25 reached end of life on June 1, 2026; retain the tested Node 24 LTS baseline. |

The two Vitest PRs update different applications. The consolidation preserves
both changes rather than treating them as duplicates. Fresh resolution selects
Workbench's supporting `@rolldown/pluginutils` 1.1.2; Rolldown remains 1.3.4.

## Shared browser audit repair

Both lockfiles resolved Happy DOM 21.0.4's `ws` dependency to 8.21.3.
[GHSA-37g9-w4hg-h9qr](https://github.com/websockets/ws/security/advisories/GHSA-37g9-w4hg-h9qr)
affects the 8.x series below 8.23.0. This change refreshes only the compatible
transitive dependency to **8.23.1** before applying the remaining tool updates.
No override, direct dependency, audit exclusion, or severity relaxation is needed.

The December 7 Required Validation failures on #214–#217 all include this shared
audit failure. Representative Workbench and Console logs show their tests and
builds passing before the audit fails. The affected graph is a development/test
dependency graph; those logs do not establish production exposure or compromise.

## Action pin review

All four commits match their official release tags and retain the action's Node
24 execution runtime. Full SHA pins remain mandatory.

| Action | Version | Commit SHA | Uses |
| --- | --- | --- | --- |
| `docker/login-action` | 4.8.0 | `8aa5831fb8d48d8f76594c7ddde61ae58019f550` | 4 |
| `actions/setup-python` | 7.1.0 | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` | 16 |
| `actions/dependency-review-action` | 5.0.1 | `bbc44d14a204704ccc493733616cd1e93a0321ec` | 1 |
| `actions/setup-go` | 7.1.0 | `d8cbb8045d7f43706b9177cceb36c1f91a6644d5` | 2 |

## Runtime update policy

Four narrow Docker `ignore` rules suppress routine Node major upgrades in both
browser builders, and Python minor/major upgrades in Pulse and Restaurant.
Python 3.12 to 3.15 is a minor-version change for Dependabot's semver rules, so a
major-only rule would not preserve that baseline. Node 24 minor/patch/digest and
Python 3.12 patch/digest updates remain eligible. Other image dependencies and
all ten ecosystem entries retain their existing schedules and groups.

The rules use `update-types` only, with no ignored version ranges. Dependabot's
[ignore-condition implementation](https://github.com/dependabot/dependabot-core/blob/main/common/lib/dependabot/config/ignore_condition.rb)
does not apply update-type ignore ranges to security-only updates. Security
updates remain enabled and can propose a runtime migration when necessary;
such a proposal still requires review and fresh validation.

Python 3.15 is supported. Pulse's November 16 proposal passed its actual 3.15
container smoke test and both architecture builds, but its source CI still ran
on 3.12. Restaurant's proposal changed only the mutable base-image tag; its tests
ran on 3.12 and did not build or exercise the target image before merge.
[Issue #218](https://github.com/wmstipes/The-Foundry-Initiative/issues/218)
records refreshed digest selection, matching source tests and container
acceptance for each migration. The root ForgeOps CLI's Python constraint is a
separate application boundary.

## Validation and security-scan boundary

Local Linux validation with Node **24.22.3** and npm **11.21.3** passed:

- Console: `npm ci`, **21 tests in 3 files**, production build and full audit.
- Workbench: `npm ci`, **92 tests in 7 files**, production build, validation of
  twelve generated resource schemas, CSP check and full audit.
- Both full npm audits report **zero vulnerabilities**, including immediately
  after the isolated `ws` update and after the final frontend updates.
- Existing repository security policy tests (**15**) and publication guard
  tests (**8**) pass. Kubernetes manifest and alert validators pass.
- Dependabot YAML parsing and comparison preserve all prior ecosystem settings
  except the four intended runtime rules; `git diff --check` passes.

No application source or test definitions change. Local policy/manifest checks
used Python 3.12.16 and the preinstalled PyYAML 6.0.3. Execution with PyYAML
6.0.4, the complete Python suite, native Go/Windows checks, and container builds
are acceptance items for fresh hosted CI. No local Go or container runtime pass
is claimed.

At the initial December 9 review, all fourteen original PRs had a neutral
CodeQL result reporting four missing default-setup configurations: Actions, Go,
JavaScript/TypeScript and Python. A neutral missing-configuration result is not
a successful analysis. Fresh Gate 4 and actual CodeQL coverage must establish
acceptance of the final replacement head. Repository settings investigation and
the replacement PR carry the subsequent scan outcome; this source change does
not weaken the main-branch ruleset or replace scan results with an unrelated
status check.

## Publication and deployment

The existing Restaurant workflow publishes `latest` and a full commit-SHA tag
after qualifying main changes and successful validation. Updating its development
requirements uses that established publication path. Console and Pulse image
publication remain manual; Workbench publication remains tag/manual. PR checks
do not exercise authenticated Docker Hub publication jobs.

This maintenance change does not deploy Kubernetes resources, publish a new
Console desktop preview, or establish current cluster health. Broader central
logging remains the next platform workstream.

## Primary references

- [Node release support](https://nodejs.org/en/about/previous-releases)
- [Python version status](https://devguide.python.org/versions/)
- [Vitest 5.1.2](https://github.com/vitest-dev/vitest/releases/tag/v5.1.2)
- [Dependabot options](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#ignore)
- [CodeQL default setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning)
- [Main protection rules](https://github.com/wmstipes/The-Foundry-Initiative/rules/23739523)
