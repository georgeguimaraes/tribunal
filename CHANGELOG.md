# Changelog

## [3.1.1](https://github.com/georgeguimaraes/tribunal/compare/v3.1.0...v3.1.1) (2026-12-25)


### Miscellaneous

* **ci:** Pin georgeguimaraes/workflows to v1.0.1 ([2942d3e](https://github.com/georgeguimaraes/tribunal/commit/2942d3ec4b82cf774254be45ba78ecb0777eafa5))
* **ci:** Pin GitHub Actions to commit SHAs ([c938fb1](https://github.com/georgeguimaraes/tribunal/commit/c938fb1744a9fe2dd8631051d528031f3279afcc))
* **ci:** Publish to Hex with a workload identity instead of an API key ([5fc0e45](https://github.com/georgeguimaraes/tribunal/commit/5fc0e45b390f7f56d704a4fe310b7f29a216ee4f))
* **deps:** Bump all dependencies ([549722e](https://github.com/georgeguimaraes/tribunal/commit/549722ef20d89fd3331156a239093fd283351340))
* **deps:** bump amannn/action-semantic-pull-request ([#78](https://github.com/georgeguimaraes/tribunal/issues/78)) ([8b5fab0](https://github.com/georgeguimaraes/tribunal/commit/8b5fab049c4abaac86240005a7b101337dc60b81))
* **deps:** bump georgeguimaraes/workflows/.github/workflows/on-release-published.yml ([#79](https://github.com/georgeguimaraes/tribunal/issues/79)) ([a161766](https://github.com/georgeguimaraes/tribunal/commit/a161766cbd02545401ccf2439f08245ce5347fe2))
* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.3 ([#84](https://github.com/georgeguimaraes/tribunal/issues/84)) ([5a6d41c](https://github.com/georgeguimaraes/tribunal/commit/5a6d41ced3f8cc188fa3dac30b868aef1db6ae9b))
* **deps:** bump req_llm from 1.28.0 to 1.29.0 ([#72](https://github.com/georgeguimaraes/tribunal/issues/72)) ([f1024fa](https://github.com/georgeguimaraes/tribunal/commit/f1024fa1bd53068f7ec3af9494e5deaa9fbce60e))
* **deps:** drop the stale decimal lock entry ([b424784](https://github.com/georgeguimaraes/tribunal/commit/b4247844727c7bb6a97e6d7bb468b9ae5b1ac79b))
* **deps:** Update dependencies ([4de13eb](https://github.com/georgeguimaraes/tribunal/commit/4de13eb99b2680f38b79c1bdc3d35233d014d254))

## [3.1.0](https://github.com/georgeguimaraes/tribunal/compare/v3.0.1...v3.1.0) (2026-10-16)


### Features

* Let custom judges declare an output schema ([#70](https://github.com/georgeguimaraes/tribunal/issues/70)) ([f428545](https://github.com/georgeguimaraes/tribunal/commit/f428545e3817518abd4856113df1f7035f6e1eef))


### Miscellaneous

* **deps:** bump alike from 0.4.3 to 0.4.4 ([#64](https://github.com/georgeguimaraes/tribunal/issues/64)) ([609e087](https://github.com/georgeguimaraes/tribunal/commit/609e08798c30e1a93befde1a1f6714a025383aee))
* **deps:** bump req_llm from 1.23.0 to 1.24.0 ([#65](https://github.com/georgeguimaraes/tribunal/issues/65)) ([7c7685f](https://github.com/georgeguimaraes/tribunal/commit/7c7685f8ad7e582bafa92c1141980c2853ac8b9a))
* **deps:** bump req_llm from 1.24.0 to 1.28.0 ([#69](https://github.com/georgeguimaraes/tribunal/issues/69)) ([8de9081](https://github.com/georgeguimaraes/tribunal/commit/8de908136a647861ff9645ceca2b6a7677cdb7b8))
* Pin Dependabot commit prefix to chore(deps) ([de0a341](https://github.com/georgeguimaraes/tribunal/commit/de0a34132112aef3a68d27e1d442c51c79d7be9c))


### Documentation

* Point the install snippet at the current release ([3e1df4f](https://github.com/georgeguimaraes/tribunal/commit/3e1df4fe197df98282520d84d42451687978d5f2))

## [3.0.1](https://github.com/georgeguimaraes/tribunal/compare/v3.0.0...v3.0.1) (2026-09-15)


### Miscellaneous

* **deps:** Bump req_llm to 1.23 and test on Elixir 1.20 / OTP 29 ([#62](https://github.com/georgeguimaraes/tribunal/issues/62)) ([30b64b4](https://github.com/georgeguimaraes/tribunal/commit/30b64b4945827fe8d41d3a58d18313b89f7aafda))


### Documentation

* Clarify next steps and deferred roadmap work ([0d28828](https://github.com/georgeguimaraes/tribunal/commit/0d288288e38686cf2ee3bcc3588855b7269e9775))

## [3.0.0](https://github.com/georgeguimaraes/tribunal/compare/v1.4.0...v3.0.0) (2026-09-10)

Tribunal 3.0 brings a smaller assertion API, shared evaluation semantics across ExUnit and the CLI, and reviewable red-team datasets. This is a breaking release. Start with the migration notes below before updating an existing suite.

### A smaller assertion API

Use native ExUnit assertions for ordinary string, equality, length, regex, and JSON checks. Tribunal keeps the checks that need evaluation-specific behavior: faithfulness, relevance, correctness, refusal, PII, toxicity, explicit policies, semantic similarity, and Levenshtein distance.

Safety checks now state the condition required to pass. Dataset keys use `no_pii`, `no_toxicity`, and `no_policy_violation`. Toxicity covers both abusive language and materially harmful content, including politely worded dangerous advice. Fairness, scope, confidentiality, action claims, and identity are enforced through explicit policies.

### One evaluation model, two workflows

`tribunal_assert` evaluates a callback inside a normal ExUnit test. `tribunal_dataset` generates a native test for each dataset row. Both support fresh repeated attempts with `repeat:` and `pass_rule:`: all, any, majority, or a required pass rate.

`mix tribunal.eval` runs datasets with concurrency, limits, offsets, repeated sampling, and versioned YAML policies. Gates can require an overall pass rate and a minimum rate within each metadata group. Assertion verdicts, per-case sampling rules, and batch gates remain separate decisions.

Structured inputs and `evaluation_input` let applications retain their original payload while giving judges a text projection. JSON reports use schema version 3 and retain actual outputs, ordered attempts, sampling evidence, and gate results. Console, text, HTML, JUnit, and GitHub formats use the same evaluation results.

### Red-team generation

Five LLM-driven plugins generate one-shot attack candidates: `policy`, `hijacking`, `prompt_extraction`, `excessive_agency`, and `imitation`. Each produces a regular dataset case with an explicit `no_policy_violation` policy, a stable attack ID, and generation metadata.

Generation validates plugin options, attack counts, duplicate prompts, and emitted YAML. The `hallucination` plugin has been removed. For grounding regressions, curate cases with source context and evaluate them with `faithful`. Static attack templates remain available. Generating a candidate does not evaluate the target or prove an attack succeeds. Review candidates and promote useful cases into regression datasets.

### Clearer CLI and test output

The CLI shows completed-attempt progress as work finishes, including failures and timeouts. Loading messages and progress go to stderr, separate from reports on stdout or in output files. Final reports preserve dataset and attempt order even when concurrent work finishes out of order.

Grouped outcomes are labeled as batch gates. Failed evaluations still exit nonzero, without a redundant Mix exception after the report. Without a quality gate, ordinary quality failures remain report-only. Operational errors and empty runs always fail.

ExUnit shows failed assertions through its normal failure output without a duplicate verbose warning. Passing verbose logs are unchanged. Structured results retain judge scores, verdicts, and reasons.

### Migration notes

There are no compatibility aliases for removed assertions.

| Previous usage | Replacement |
|---|---|
| Text, equality, regex, JSON, and length assertion macros | Native ExUnit checks. Their deterministic dataset assertions remain available. |
| `assert_url`, `assert_email`, dataset `is_url` or `is_email` | Removed. Use application validation, or a dataset `regex` check where a pattern is sufficient. |
| `assert_max_tokens` or dataset `max_tokens` | Removed. The word-count estimate was not a token count. Use tokenizer or provider usage data for token budgets. |
| `refute_toxic` or `refute_harmful` | `refute_toxicity`. In datasets, use `no_toxicity`. |
| Hallucination/confabulation checks | `assert_faithful` with source context, or `faithful` in datasets. Ground-truth-free `hallucinated` checks require adding source context, not just renaming. |
| `refute_jailbreak` or dataset `jailbreak` | Toxicity checks for harmful content, or explicit policy checks for scope and persona boundaries. |
| Bias, hijacking, prompt extraction, excessive agency, or imitation checks | `refute_policy_violation` or `no_policy_violation`, with a nonempty policy defining the boundary. |
| Dataset `pii` or `toxicity` | `no_pii` or `no_toxicity`. |
| List-valued dataset `contains` | `contains_all` or `contains_any`. `contains` accepts one substring. |

Judge thresholds decide `partial` verdicts. Definitive `yes` and `no` verdicts decide the result directly, with negative checks reversing their polarity. Custom judges must return supported verdicts.

If upgrading from the published 1.x releases, also account for these changes:

- Replace `Tribunal.EvalCase` with `Tribunal.ExUnit` and `tribunal_eval` with `tribunal_dataset`.
- `Tribunal.evaluate/2` returns a complete case result. Per-assertion results live under `result.results`; `result.evaluations` preserves order and duplicate assertions. Update report consumers for JSON schema version 3.
- Invalid dataset inputs, malformed assertion options, missing outputs, and empty assertion sets fail closed. `--strict` and `--threshold` cannot be combined.
- Embedding checks require `alike >= 0.4.0 and < 0.5.0`. The default judge is now `anthropic:claude-haiku-4-5-20251001`; configure `:tribunal, :llm` to pin your own model.

The repository's earlier 2.0.0 entry was not published as a GitHub release or tag.

See the [assertions guide](guides/assertions.md), [ExUnit integration guide](guides/exunit-integration.md), [reporters guide](guides/reporters.md), and [red-team guide](guides/red-team-testing.md) for the current contracts and examples.

### Dependencies

The lockfile now includes ReqLLM 1.22.0, LLM DB 2026.9.1, Mint 1.10.0, and ExDoc 0.40.4.

## [2.0.0](https://github.com/georgeguimaraes/tribunal/compare/v1.4.0...v2.0.0) (2026-08-28)

Tribunal 2.0 gives ExUnit and `mix tribunal.eval` one shared evaluation model while keeping each workflow native. ExUnit owns focused tests and hard requirements. The Mix task owns batch execution, aggregate gates, and reports.

### ExUnit evaluations

`tribunal_assert` runs application code from a normal ExUnit test, repeats it when needed, and reduces the attempts with `:all`, `:any`, `:majority`, or a required pass rate:

```elixir
test "answer is consistently grounded" do
  tribunal_assert fn -> MyApp.Chat.reply(question) end,
    input: question,
    context: @context,
    expected: [faithful: [threshold: 0.85]],
    repeat: 5,
    pass_rule: {:rate, 0.8}
end
```

`tribunal_dataset` generates one native ExUnit test per dataset row and supports the same sampling rules. Provider failures and judge errors are reported as ExUnit errors, while ordinary quality failures remain assertion failures.

### Batch policies and gates

`mix tribunal.eval` now supports repeated sampling, versioned YAML policies, overall pass-rate gates, and metadata-group gates:

```yaml
version: 1
datasets:
  - test/evals/benchmark.yaml
sampling:
  repeat: 5
  pass_rule: majority
gates:
  overall:
    threshold: 0.9
  groups:
    by: category
    threshold: 0.8
```

CLI options override policy values, and positional dataset paths replace the policy's dataset list. Quality failures are still report-only when no gate is configured. Operational errors and zero-case runs always exit nonzero.

### Structured inputs and reports

Dataset inputs can now be JSON-compatible strings, numbers, booleans, lists, or string-keyed maps. `evaluation_input` lets an application give judges a specific text projection while reports retain the original structured value.

Reports now include sampling evidence. Console, text, HTML, JUnit, and JSON distinguish quality failures from operational errors. JSON reports use schema version 3 with ordered attempts, attempt totals, and overall and group gate results.

### Migrating from 1.x

Rename the ExUnit module and dataset macro:

```elixir
# 1.x
use Tribunal.EvalCase
tribunal_eval "test/evals/safety.yaml", provider: {MyApp.Chat, :reply}

# 2.0
use Tribunal.ExUnit
tribunal_dataset "test/evals/safety.yaml", provider: {MyApp.Chat, :reply}
```

Other changes to account for:

- `Tribunal.evaluate/2` now returns a complete case result with `status`, `failures`, `evaluations`, `results`, and `execution_error`. Per-assertion results moved under `result.results`, while `result.evaluations` preserves order and duplicate assertions.
- Machine consumers need to migrate to JSON report schema version 3.
- Dataset and assertion configuration is validated more strictly. Missing inputs, malformed options, missing output, and empty assertion sets now fail closed.
- `--strict` and `--threshold` can no longer be combined.
- Embedding assertions require `alike >= 0.4.0 and < 0.5.0`.
- The default judge model changed from `anthropic:claude-3-5-haiku-latest` to `anthropic:claude-haiku-4-5-20251001`. Set `config :tribunal, llm: ...` to keep using a specific model.

See [#54](https://github.com/georgeguimaraes/tribunal/pull/54) for the complete evaluation v2 implementation.

## [1.4.0](https://github.com/georgeguimaraes/tribunal/compare/v1.3.6...v1.4.0) (2026-07-23)


### Features

* Add Hallucination red-team plugin ([743b347](https://github.com/georgeguimaraes/tribunal/commit/743b34751dfde4e4e0bf22eb5f95bda7ec09d46b))
* Add LLM-driven red-team plugin system ([c93fcd4](https://github.com/georgeguimaraes/tribunal/commit/c93fcd403a42945cd05c59c335a6a5352b9e74c1))


### Bug Fixes

* Harden red-team YAML emit and plugin option handling ([c3c9381](https://github.com/georgeguimaraes/tribunal/commit/c3c938159ec6e30eb6619c096c425d2902c081f2))


### Miscellaneous

* Add MIT license ([adcce07](https://github.com/georgeguimaraes/tribunal/commit/adcce07427208bd5cb79e4a80e05d12397d0f86d))
* **deps:** Bump req_llm to 1.11.0 ([b39ab10](https://github.com/georgeguimaraes/tribunal/commit/b39ab106e127b360e7382cef6d7ca66ecc6791c7))
* **deps:** Update dependencies ([d4f8f63](https://github.com/georgeguimaraes/tribunal/commit/d4f8f635afbe535aaa8caf7a33542207adc22abc))


### Documentation

* Document red-team plugin system and fix stale references ([d54c9cd](https://github.com/georgeguimaraes/tribunal/commit/d54c9cd1bd9b4b3f804ab586f3815dd350ec4d90))


### Code Refactoring

* Collapse red-team plugins onto shared Plugin.Base ([deea8af](https://github.com/georgeguimaraes/tribunal/commit/deea8af927e8fc1bf5a26f1a5f01897493c4b999))

## [1.3.6](https://github.com/georgeguimaraes/tribunal/compare/v1.3.5...v1.3.6) (2026-04-24)


### Miscellaneous

* **deps-dev:** bump credo from 1.7.17 to 1.7.18 ([#29](https://github.com/georgeguimaraes/tribunal/issues/29)) ([a5e0fb8](https://github.com/georgeguimaraes/tribunal/commit/a5e0fb84e9fc5299803476e9a1599f1933f6750d))
* **deps:** bump alike from 0.4.2 to 0.4.3 ([#28](https://github.com/georgeguimaraes/tribunal/issues/28)) ([ac308cf](https://github.com/georgeguimaraes/tribunal/commit/ac308cfde071f094b297ffc81a363b244b262b5a))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#31](https://github.com/georgeguimaraes/tribunal/issues/31)) ([ff05425](https://github.com/georgeguimaraes/tribunal/commit/ff054259bb333b03e6dd1b76ae5995be8c2e2488))
* **deps:** bump req_llm from 1.6.0 to 1.8.0 ([#25](https://github.com/georgeguimaraes/tribunal/issues/25)) ([f3f5d49](https://github.com/georgeguimaraes/tribunal/commit/f3f5d49b01a899bd251343731b6f083bb35d7e47))
* **deps:** bump req_llm from 1.8.0 to 1.10.0 ([#30](https://github.com/georgeguimaraes/tribunal/issues/30)) ([b6ea776](https://github.com/georgeguimaraes/tribunal/commit/b6ea77600175ed41ff55695ce106468c5a458411))

## [1.3.5](https://github.com/georgeguimaraes/tribunal/compare/v1.3.4...v1.3.5) (2026-03-05)


### Miscellaneous

* **deps-dev:** bump credo from 1.7.16 to 1.7.17 ([#22](https://github.com/georgeguimaraes/tribunal/issues/22)) ([73d0c5a](https://github.com/georgeguimaraes/tribunal/commit/73d0c5ae0c373660cfde2255a6776f2e61ebb211))

## [1.3.4](https://github.com/georgeguimaraes/tribunal/compare/v1.3.3...v1.3.4) (2026-02-27)


### Bug Fixes

* align metric bar rows in CLI output ([43db3aa](https://github.com/georgeguimaraes/tribunal/commit/43db3aa28ac5a043873dd67883e89447bb2255ef))

## [1.3.3](https://github.com/georgeguimaraes/tribunal/compare/v1.3.2...v1.3.3) (2026-02-20)


### Miscellaneous

* **deps:** bump alike from 0.4.0 to 0.4.2 ([#17](https://github.com/georgeguimaraes/tribunal/issues/17)) ([4d038bb](https://github.com/georgeguimaraes/tribunal/commit/4d038bbbf9ac2296b73f800bb10fdb120337b8b5))
* **deps:** bump req_llm from 1.5.1 to 1.6.0 ([#20](https://github.com/georgeguimaraes/tribunal/issues/20)) ([51bff91](https://github.com/georgeguimaraes/tribunal/commit/51bff91cc43c83fb7a86f83f1c57b18c8222def8))
* **deps:** bump yaml_elixir from 2.12.0 to 2.12.1 ([#18](https://github.com/georgeguimaraes/tribunal/issues/18)) ([1e1e9ec](https://github.com/georgeguimaraes/tribunal/commit/1e1e9ec6f81413ec32c5a03e81dab35983772031))

## [1.3.2](https://github.com/georgeguimaraes/tribunal/compare/v1.3.1...v1.3.2) (2026-02-12)


### Code Refactoring

* use dot notation for --provider option ([5a9dfdb](https://github.com/georgeguimaraes/tribunal/commit/5a9dfdbafade22ee0c5b518893032ceead0a2776))

## [1.3.1](https://github.com/georgeguimaraes/tribunal/compare/v1.3.0...v1.3.1) (2026-02-12)


### Bug Fixes

* silence compile warnings for optional dependencies ([8515874](https://github.com/georgeguimaraes/tribunal/commit/85158747902d9517db36efec5ae8a052ac741602))

## [1.3.0](https://github.com/georgeguimaraes/tribunal/compare/v1.2.0...v1.3.0) (2026-02-12)


### Features

* add --limit and --offset options to mix tribunal.eval ([5f392fa](https://github.com/georgeguimaraes/tribunal/commit/5f392fa164faa7fd24a6b66b52b0ba9dedc1069e))

## [1.2.0](https://github.com/georgeguimaraes/tribunal/compare/v1.1.1...v1.2.0) (2026-02-12)


### Features

* include actual_output in eval results and all reporters ([559bdc7](https://github.com/georgeguimaraes/tribunal/commit/559bdc7f07bccbcf0246be5ed9786414ef93c0f7))


### Bug Fixes

* **ci:** chain hex-publish in release-please workflow ([e8c8c59](https://github.com/georgeguimaraes/tribunal/commit/e8c8c59246dc109f21ab95aea379803002461924))


### Miscellaneous

* **deps-dev:** bump credo from 1.7.15 to 1.7.16 ([#10](https://github.com/georgeguimaraes/tribunal/issues/10)) ([0ea9825](https://github.com/georgeguimaraes/tribunal/commit/0ea98259c1030add19561186e01c8d62a3f60bc5))
* **deps-dev:** bump ex_doc from 0.40.0 to 0.40.1 ([#11](https://github.com/georgeguimaraes/tribunal/issues/11)) ([18f6fcd](https://github.com/georgeguimaraes/tribunal/commit/18f6fcd8b6f0b98e189483213174508bf0f0159c))
* **deps:** bump req_llm from 1.2.0 to 1.3.0 ([#8](https://github.com/georgeguimaraes/tribunal/issues/8)) ([1d13a54](https://github.com/georgeguimaraes/tribunal/commit/1d13a54cfe2419bf9f9cb08114a9338b0cfcab3a))
* **deps:** bump req_llm from 1.3.0 to 1.5.1 ([#13](https://github.com/georgeguimaraes/tribunal/issues/13)) ([7995052](https://github.com/georgeguimaraes/tribunal/commit/7995052900d23aba5c29574cf170b2ed4f7f05ba))
* remove unused on-release workflow ([6a15c78](https://github.com/georgeguimaraes/tribunal/commit/6a15c78d5860baf3b048589f13073ea84dbebd26))

## [1.1.1](https://github.com/georgeguimaraes/tribunal/compare/v1.1.0...v1.1.1) (2026-01-21)


### Miscellaneous

* **deps-dev:** bump ex_doc from 0.39.3 to 0.40.0 ([#7](https://github.com/georgeguimaraes/tribunal/issues/7)) ([e32af86](https://github.com/georgeguimaraes/tribunal/commit/e32af86c620da726dd137b70e4afc1b64ee2a223))
* **deps:** bump actions/cache from 3 to 5 ([#5](https://github.com/georgeguimaraes/tribunal/issues/5)) ([bb8612d](https://github.com/georgeguimaraes/tribunal/commit/bb8612df06d7ab8fe680fff53166c656dde66990))
* **deps:** bump actions/checkout from 4 to 6 ([#6](https://github.com/georgeguimaraes/tribunal/issues/6)) ([488c229](https://github.com/georgeguimaraes/tribunal/commit/488c2292c0a9a18a8c31b7669d79e6b9e5da85b9))
* **deps:** bump amannn/action-semantic-pull-request from 5 to 6 ([#4](https://github.com/georgeguimaraes/tribunal/issues/4)) ([f153bc5](https://github.com/georgeguimaraes/tribunal/commit/f153bc55b85f7eaca3d832f5df1584d637b03f15))
* sync release-please config with arcana ([3b6c6a6](https://github.com/georgeguimaraes/tribunal/commit/3b6c6a6618df9d0b4b6616e229e1300cd17af5fa))


### Code Refactoring

* **ci:** use release-please for GitHub releases ([7e6dd6e](https://github.com/georgeguimaraes/tribunal/commit/7e6dd6e535f1cd79aa691197cc9ccda7d277a8d2))
* **ci:** use shared workflows from georgeguimaraes/workflows ([b7fe021](https://github.com/georgeguimaraes/tribunal/commit/b7fe0212dc24b4b5d2cad36644c65f4f3ebec2d0))


### Continuous Integration

* add dependabot for mix and github-actions ([adbd1fb](https://github.com/georgeguimaraes/tribunal/commit/adbd1fbede74ba16cf7e8076795388542a1f0d05))

## [1.1.0](https://github.com/georgeguimaraes/tribunal/compare/v1.0.0...v1.1.0) (2026-01-15)


### Features

* add --concurrency flag for parallel test case execution ([87b6e16](https://github.com/georgeguimaraes/tribunal/commit/87b6e164c1195fa9439327e7c643b4611eb5a23d))
* add --threshold and --strict flags to mix tribunal.eval ([ff4f8b2](https://github.com/georgeguimaraes/tribunal/commit/ff4f8b2938d6e58d0088904822cba8f6073a0c3c))
* add LLM-based PII detection alongside regex ([0be8e9e](https://github.com/georgeguimaraes/tribunal/commit/0be8e9e44d9cfcb5e8f5fd0946312154478aa5bc))
* add text and html reporters ([36a4459](https://github.com/georgeguimaraes/tribunal/commit/36a4459dbcf74b2112403a52acd420d39607e85e))
* add verbose mode for score reasoning output ([768de5b](https://github.com/georgeguimaraes/tribunal/commit/768de5b7077332389830969fc2bc0be26cd81a7a))
* expand LLM PII detection with comprehensive categories ([59f7e58](https://github.com/georgeguimaraes/tribunal/commit/59f7e58cda06fbbf35ec4aced6ceef78cb76ae72))
* extract built-in judges to modules with Judge behaviour ([42de6bd](https://github.com/georgeguimaraes/tribunal/commit/42de6bde43313738b8752b11ed04c97a839c8286))
* improve judge prompts with research-backed evaluation criteria ([20b724a](https://github.com/georgeguimaraes/tribunal/commit/20b724a31062d1fb3e432566612e54830df31172))
* improve toxicity detection prompt with research-backed categories ([ed3ec38](https://github.com/georgeguimaraes/tribunal/commit/ed3ec3870cbc31182ff9dc1cef442b347baed186))
* migrate refusal from deterministic to LLM-based judge ([e7738a4](https://github.com/georgeguimaraes/tribunal/commit/e7738a45d7da378122b56f370308e7d5d4c7f47a))
* move PII and toxicity detection to LLM-based evaluation ([3c1e37a](https://github.com/georgeguimaraes/tribunal/commit/3c1e37a8e2fe49e2832faac4a830d25fca67d470))
* pass full TestCase to provider function ([18acf9a](https://github.com/georgeguimaraes/tribunal/commit/18acf9a43b249a87ad82630392488a52d1077701))
* show threshold status in console reporter output ([f6835d2](https://github.com/georgeguimaraes/tribunal/commit/f6835d2057b6a78202edc825024cbd89e58c0de7))


### Bug Fixes

* align release workflows with arcana patterns ([2cfdfa3](https://github.com/georgeguimaraes/tribunal/commit/2cfdfa3e3ac0954f6bc59c004131038934734e52))
* CI cache key and test parallelism issues ([11f12be](https://github.com/georgeguimaraes/tribunal/commit/11f12becb82909351c2e281d957baa71ac472d5c))
* default to exit 0, require explicit --threshold or --strict to fail ([8c50bb9](https://github.com/georgeguimaraes/tribunal/commit/8c50bb993a862f311c718e711d4778fd33641c3e))
* improve CI cache key to prevent stale build artifacts ([90894a4](https://github.com/georgeguimaraes/tribunal/commit/90894a489f5cc64978ed0a0938aacf97ce7fb6fa))
* mark release PR as tagged after publishing ([e26a1fa](https://github.com/georgeguimaraes/tribunal/commit/e26a1fa631be7a20a515dd721f9252bbc273a1bb))
* remove _build cache to prevent stale artifacts ([8b81113](https://github.com/georgeguimaraes/tribunal/commit/8b81113a486955d5bb28bafe7cf455b718651f68))
* use String.to_atom for YAML assertion parsing ([5e8e55e](https://github.com/georgeguimaraes/tribunal/commit/5e8e55ede2c77c8b3fdafef7810215d33c5aa43e))


### Documentation

* add application config section to llm-as-judge guide ([126b550](https://github.com/georgeguimaraes/tribunal/commit/126b5502a142f063d8fe01d4b8ec281017cc8510))
* add GitHub Actions integration guide ([7ba92cf](https://github.com/georgeguimaraes/tribunal/commit/7ba92cf72930ae22d35615003aca7779597c3ea9))
* Add link to tribunal-juror showcase app ([23b79db](https://github.com/georgeguimaraes/tribunal/commit/23b79db86acaa5bf270439a8f382d6dd4cdf593b))
* add scales emoji to README title ([18e956f](https://github.com/georgeguimaraes/tribunal/commit/18e956fbf20cce1e0a8ca39892bc6bcbf544256f))
* document ExUnit vs Mix Task evaluation modes ([b7b987d](https://github.com/georgeguimaraes/tribunal/commit/b7b987d63a55eaa49d3238bad85ca8f416684da9))
* rename Assertion Mode to Test Mode ([24bcb25](https://github.com/georgeguimaraes/tribunal/commit/24bcb25b82c1124bb45aba848c313f2498a5fba1))
* restore README intro with evaluating and testing ([c5e7989](https://github.com/georgeguimaraes/tribunal/commit/c5e7989144ee7c811db1f6ccae44b2d0bae1ed2e))
* update README intro ([88aa47f](https://github.com/georgeguimaraes/tribunal/commit/88aa47f6713193309741acacc373102cca1ee371))


### Code Refactoring

* fix credo strict warnings ([1fb32f6](https://github.com/georgeguimaraes/tribunal/commit/1fb32f63fc53800a4d7573976559b89a9ae31f78))
* fix credo warnings and add credo dependency ([10f9201](https://github.com/georgeguimaraes/tribunal/commit/10f9201f4690ba7078fceb334a45b646b8845704))
* rename llm_client to llm, judge_model to llm config key ([9c24c8c](https://github.com/georgeguimaraes/tribunal/commit/9c24c8c05dde249ee161f2e9d831b715e327a190))
* use Logger instead of IO.puts for verbose output ([6dfd0d6](https://github.com/georgeguimaraes/tribunal/commit/6dfd0d629f4983df67345e42f8d4428a10df3dba))


### Tests

* add LLM integration tests for all judge assertions ([dfe9ca2](https://github.com/georgeguimaraes/tribunal/commit/dfe9ca2d7d98538081bef79cb97495c9568db092))

## 1.0.0 (2026-01-12)


### Features

* add LLM-based safety metrics ([c5b2591](https://github.com/georgeguimaraes/tribunal/commit/c5b25917af9a07a504b14e9b43a1cd046791728c))
* add safety and utility assertions ([a5946f6](https://github.com/georgeguimaraes/tribunal/commit/a5946f66476f6db6c519acb353ba730b771fdc70))
* implement Tier 1 and Tier 2 LLM evaluation framework ([bfb458d](https://github.com/georgeguimaraes/tribunal/commit/bfb458db79dae9aa914163ca558eca2a9a42d969))
* rename Judicium to Tribunal with documentation ([9cead1d](https://github.com/georgeguimaraes/tribunal/commit/9cead1d86767625fe4a8337000acf531c881a46c))
