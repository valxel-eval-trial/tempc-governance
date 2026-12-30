# Plan: Temperature converter page, live on dev and staging (TEMPC-FEAT-1)

## Tasks
```json
{"tasks": [
{"id": "TASK-1", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-26"], "adrs": ["ADR-TEMPC-FEAT-1-1", "ADR-TEMPC-FEAT-1-4"], "files": ["package.json", "package-lock.json", "vite.config.ts", "index.html", "Dockerfile", "src/main.tsx", "scripts/check-no-telemetry.mjs", "tests/unit/scripts/check-no-telemetry.test.ts", ".github/workflows/ci.yml"], "screens": []},
{"id": "TASK-2", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-7", "AC-8", "AC-9", "AC-10", "AC-11", "AC-12", "AC-13"], "adrs": ["ADR-TEMPC-FEAT-1-1", "ADR-TEMPC-4", "ADR-TEMPC-5"], "files": ["src/convert/index.ts", "src/convert/parse.ts", "eslint.config.js", "tests/unit/convert/parse.test.ts"], "screens": []},
{"id": "TASK-3", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-3", "AC-4", "AC-5", "AC-13"], "adrs": ["ADR-TEMPC-FEAT-1-3", "ADR-TEMPC-5"], "files": ["src/convert/index.ts", "src/convert/formulas.ts", "src/convert/format.ts", "tests/unit/convert/format.test.ts"], "screens": []},
{"id": "TASK-4", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-28", "AC-29"], "adrs": ["ADR-TEMPC-FEAT-1-2", "ADR-TEMPC-3"], "files": ["nginx/nginx.conf", "nginx/security-headers.conf", "tests/container/nginx.test.ts", "docs/slo.md"], "screens": []},
{"id": "TASK-5", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-1", "AC-2", "AC-3", "AC-6", "AC-7", "AC-8", "AC-9", "AC-10", "AC-11", "AC-12", "AC-13", "AC-14", "AC-15", "AC-16", "AC-17", "AC-18", "AC-19"], "adrs": ["ADR-TEMPC-FEAT-1-3", "ADR-TEMPC-FEAT-1-4", "ADR-TEMPC-5"], "files": ["src/ui/App.tsx", "src/ui/handler.ts", "src/main.tsx", "tests/unit/ui/handler.test.tsx", "tests/e2e/converter.spec.ts", "tests/e2e/input-rules.spec.ts", "playwright.config.ts"], "screens": ["S1"]},
{"id": "TASK-6", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-21", "AC-22", "AC-23", "AC-24", "AC-25"], "adrs": ["ADR-TEMPC-FEAT-1-4"], "files": ["src/ui/App.tsx", "src/ui/app.css", "tests/e2e/a11y.spec.ts"], "screens": ["S1"]},
{"id": "TASK-7", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-20", "AC-26", "AC-27"], "adrs": ["ADR-TEMPC-3", "ADR-TEMPC-FEAT-1-4"], "files": ["eslint.config.js", "tests/e2e/privacy.spec.ts", "tests/e2e/offline.spec.ts", "tests/e2e/xss.spec.ts"], "screens": []},
{"id": "TASK-8", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": [], "why": "CI gates for NFR-2, NFR-8 and NFR-9. They enforce VX-5 and VX-11 and give no user-visible behaviour of their own.", "adrs": ["ADR-TEMPC-FEAT-1-1"], "files": ["vitest.config.ts", "scripts/size-gate.mjs", "scripts/check-ac-mapping.mjs", "tests/unit/scripts/size-gate.test.ts", "tests/unit/scripts/coverage-gate.test.ts", "tests/unit/scripts/ac-mapping.test.ts", ".github/workflows/ci.yml"], "screens": []},
{"id": "TASK-9", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": [], "why": "Performance tests for NFR-1 and NFR-3 only. The behaviour they time is built in TASK-5.", "adrs": ["ADR-TEMPC-FEAT-1-5"], "files": ["tests/e2e/perf.spec.ts", "playwright.config.ts"], "screens": []},
{"id": "TASK-10", "repo": "valxel-eval/tempc-web", "role": "consumer", "acs": ["AC-30", "AC-31"], "adrs": ["ADR-TEMPC-FEAT-1-5"], "files": ["playwright.config.ts", "package.json", "openchoreo/workflow.yaml", "docs/staging-signoff.md", "tests/unit/scripts/staging-config.test.ts", "tests/unit/scripts/promotion.test.ts"], "screens": []}
]}
```

Riskiest task: TASK-3, the `format` rounding (ADR-TEMPC-FEAT-1-3).
- Risk reduction: its unit table (ties, −459.67 °F, 31.99 °F and the 20 reference pairs) is written first, before the implementation.
- It merges before the UI exists, so the UI task builds on a proven contract.

Order:
- TASK-1 to TASK-4 are contracts, template stripping and the server; none of them breaks anything.
- TASK-5 and TASK-6 are consumers of convert.
- TASK-7 to TASK-10 are gates and release.
- There is no destructive migration.

## Traceability
- AC-1 -> TASK-5
- AC-2 -> TASK-5
- AC-3 -> TASK-3
- AC-3 -> TASK-5
- AC-4 -> TASK-3
- AC-5 -> TASK-3
- AC-6 -> TASK-5
- AC-7 -> TASK-2
- AC-7 -> TASK-5
- AC-8 -> TASK-2
- AC-8 -> TASK-5
- AC-9 -> TASK-2
- AC-9 -> TASK-5
- AC-10 -> TASK-2
- AC-10 -> TASK-5
- AC-11 -> TASK-2
- AC-11 -> TASK-5
- AC-12 -> TASK-2
- AC-12 -> TASK-5
- AC-13 -> TASK-2
- AC-13 -> TASK-3
- AC-13 -> TASK-5
- AC-14 -> TASK-5
- AC-15 -> TASK-5
- AC-16 -> TASK-5
- AC-17 -> TASK-5
- AC-18 -> TASK-5
- AC-19 -> TASK-5
- AC-20 -> TASK-7
- AC-21 -> TASK-6
- AC-22 -> TASK-6
- AC-23 -> TASK-6
- AC-24 -> TASK-6
- AC-25 -> TASK-6
- AC-26 -> TASK-1
- AC-26 -> TASK-7
- AC-27 -> TASK-7
- AC-28 -> TASK-4
- AC-29 -> TASK-4
- AC-30 -> TASK-10
- AC-31 -> TASK-10
- NFR-1 -> TASK-9
- NFR-2 -> TASK-8
- NFR-3 -> TASK-9
- NFR-4 -> TASK-6
- NFR-5 -> TASK-7
- NFR-6 -> TASK-4
- NFR-7 -> TASK-4
- NFR-8 -> TASK-8
- NFR-9 -> TASK-8

## Test cases
- TC-1 (AC-1, happy, integration): typing 37 in Celsius shows 98.6, no message -> TASK-5 tests/e2e/converter.spec.ts::ac1_types_37_celsius_shows_98_6
- TC-2 (AC-2, happy, integration): typing 98.6 in Fahrenheit shows 37.0, no message -> TASK-5 tests/e2e/converter.spec.ts::ac2_types_98_6_fahrenheit_shows_37_0
- TC-3 (AC-3, happy): 20 reference inputs match formula within 0.1 and exact string -> TASK-3 tests/unit/convert/format.test.ts::twenty_reference_inputs_match_formula
- TC-4 (AC-3, happy, integration): each reference input typed key by key gives paired value -> TASK-5 tests/e2e/converter.spec.ts::twenty_reference_inputs_typed_per_key
- TC-5 (AC-4, edge): format of 0.25 and -0.25 gives 0.3 and -0.3 -> TASK-3 tests/unit/convert/format.test.ts::format_ties_round_half_away_from_zero
- TC-6 (AC-5, edge): format turns -0.0 into 0.0 -> TASK-3 tests/unit/convert/format.test.ts::negative_zero_shows_0_0
- TC-7 (AC-5, edge, integration): Fahrenheit 31.99 shows Celsius 0.0 never -0.0 -> TASK-5 tests/e2e/converter.spec.ts::fahrenheit_31_99_shows_0_0
- TC-8 (AC-6, happy, integration): deleting all text empties other field, no message -> TASK-5 tests/e2e/converter.spec.ts::deleting_text_empties_other_field
- TC-9 (AC-7, edge): parse treats "-", "." and "-." as empty -> TASK-2 tests/unit/convert/parse.test.ts::lone_minus_dot_minus_dot_are_empty
- TC-10 (AC-7, edge, integration): those inputs in both fields show no result or message -> TASK-5 tests/e2e/input-rules.spec.ts::ac7_lone_minus_and_dot_show_nothing
- TC-11 (AC-8, edge): parse reads "37." as 37 -> TASK-2 tests/unit/convert/parse.test.ts::trailing_dot_parses_as_number
- TC-12 (AC-8, edge, integration): "37." in Celsius shows 98.6 and no message -> TASK-5 tests/e2e/input-rules.spec.ts::ac8_trailing_dot_shows_98_6
- TC-13 (AC-9, error): parse returns invalid nan for "abc" and "12x" -> TASK-2 tests/unit/convert/parse.test.ts::letters_are_invalid_nan
- TC-14 (AC-9, error, integration): letters show "Enter a number", other field empty, text kept -> TASK-5 tests/e2e/input-rules.spec.ts::ac9_letters_show_enter_a_number
- TC-15 (AC-10, error): "37,5" is invalid and parse never uses Number() -> TASK-2 tests/unit/convert/parse.test.ts::decimal_comma_is_invalid
- TC-16 (AC-10, error, integration): "37,5" shows "Enter a number" and no number -> TASK-5 tests/e2e/input-rules.spec.ts::ac10_decimal_comma_rejected
- TC-17 (AC-11, error): "1e2", "0x10" and "Infinity" are invalid -> TASK-2 tests/unit/convert/parse.test.ts::scientific_notation_is_invalid
- TC-18 (AC-11, error, integration): "1e2" shows "Enter a number" and no number -> TASK-5 tests/e2e/input-rules.spec.ts::ac11_scientific_notation_rejected
- TC-19 (AC-12, error): -273.16 °C and -459.68 °F return below-zero -> TASK-2 tests/unit/convert/parse.test.ts::below_absolute_zero_is_invalid
- TC-20 (AC-12, error, integration): below-zero input shows "Below absolute zero", other field empty -> TASK-5 tests/e2e/input-rules.spec.ts::ac12_below_absolute_zero_message
- TC-21 (AC-13, edge): parse accepts exactly -273.15 °C and -459.67 °F -> TASK-2 tests/unit/convert/parse.test.ts::absolute_zero_is_accepted
- TC-22 (AC-13, edge): format gives -459.7 for -273.15 °C and -273.2 for -459.67 °F -> TASK-3 tests/unit/convert/format.test.ts::absolute_zero_conversions_round_half_away
- TC-23 (AC-13, edge, integration): typing absolute zero shows -459.7 and -273.2, no message -> TASK-5 tests/e2e/input-rules.spec.ts::ac13_absolute_zero_converts
- TC-24 (AC-14, happy, integration): editing to valid or empty clears message and other field follows -> TASK-5 tests/e2e/input-rules.spec.ts::ac14_message_clears_on_valid_or_empty
- TC-25 (AC-15, error): stubbed convert throwing clears other field, shows "Enter a number" -> TASK-5 tests/unit/ui/handler.test.tsx::convert_throw_clears_field_and_shows_enter_a_number
- TC-26 (AC-15, error, integration): injected throw in built page shows no stale or partial value -> TASK-5 tests/e2e/input-rules.spec.ts::ac15_injected_throw_shows_enter_a_number
- TC-27 (AC-16, edge, integration): fresh load has empty fields and empty live region -> TASK-5 tests/e2e/converter.spec.ts::ac16_fresh_load_is_empty
- TC-28 (AC-17, happy, integration): typing 100 shows 33.8, 50.0, 212.0 after each key -> TASK-5 tests/e2e/converter.spec.ts::ac17_updates_on_every_keystroke
- TC-29 (AC-18, edge, integration): no button or form, Enter changes nothing and no reload -> TASK-5 tests/e2e/converter.spec.ts::ac18_no_button_and_enter_does_nothing
- TC-30 (AC-19, edge, integration): typing in Fahrenheit never rewrites its own text, no loop -> TASK-5 tests/e2e/converter.spec.ts::ac19_source_field_never_rewritten
- TC-31 (AC-20, availability, integration): offline after load, typing still converts -> TASK-7 tests/e2e/offline.spec.ts::ac20_converts_when_offline
- TC-32 (AC-21, accessibility, integration): both fields have visible labels announced as names -> TASK-6 tests/e2e/a11y.spec.ts::ac21_fields_have_visible_labels
- TC-33 (AC-22, accessibility, integration): keyboard tab order, visible focus, no trap -> TASK-6 tests/e2e/a11y.spec.ts::ac22_keyboard_tab_order_and_focus
- TC-34 (AC-23, accessibility, integration): axe finds 0 failures at 375 and 1280 px, no horizontal scroll -> TASK-6 tests/e2e/a11y.spec.ts::ac23_axe_clean_and_no_horizontal_scroll
- TC-35 (AC-24, accessibility, integration): message announced in status region, aria-invalid set and cleared -> TASK-6 tests/e2e/a11y.spec.ts::ac24_message_announced_and_aria_invalid_toggles
- TC-36 (AC-25, accessibility, integration): fields at least 44 px high and wide at 375 px -> TASK-6 tests/e2e/a11y.spec.ts::ac25_touch_targets_44px
- TC-37 (AC-26, security): guard fails the build if telemetry, error or flag SDKs return -> TASK-1 tests/unit/scripts/check-no-telemetry.test.ts::guard_fails_when_telemetry_package_present
- TC-38 (AC-26, privacy, integration): 0 requests after load for valid, empty and invalid input -> TASK-7 tests/e2e/privacy.spec.ts::ac26_zero_requests_after_load
- TC-39 (AC-26, security, integration): pasted `<img onerror>` creates no element -> TASK-7 tests/e2e/xss.spec.ts::pasted_markup_creates_no_element
- TC-40 (AC-27, privacy, integration): 0 cookies and empty localStorage, sessionStorage, IndexedDB -> TASK-7 tests/e2e/privacy.spec.ts::ac27_no_cookies_or_storage
- TC-41 (AC-28, security, integration): exact CSP, Referrer-Policy, nosniff, Permissions-Policy and no Set-Cookie -> TASK-4 tests/container/nginx.test.ts::ac28_security_headers_and_no_cookie
- TC-42 (AC-29, observability, integration): one JSON log line per request with trace_id from valid traceparent -> TASK-4 tests/container/nginx.test.ts::ac29_json_log_line_with_trace_id
- TC-43 (AC-29, error, integration): malformed traceparent logs parseable JSON with no trace_id -> TASK-4 tests/container/nginx.test.ts::malformed_traceparent_logged_without_trace_id
- TC-44 (AC-30, compliance): Playwright config takes BASE_URL so the suites run against staging -> TASK-10 tests/unit/scripts/staging-config.test.ts::playwright_config_uses_base_url_env
- TC-45 (AC-30, compliance): operator runs reference, accessibility and privacy suites on staging -> manual: staging is reachable only from the home network
- TC-46 (AC-31, compliance): the pipeline promotes only dev and staging, no production target -> TASK-10 tests/unit/scripts/promotion.test.ts::pipeline_has_no_production_target
- TC-47 (NFR-1, performance, integration): each of the 20 inputs updates the other field within 100 ms at 1280 px -> TASK-9 tests/e2e/perf.spec.ts::each_reference_input_updates_within_100ms_at_1280px
- TC-48 (NFR-2, performance): the size gate fails above 150 KB gzip for HTML, JS and CSS -> TASK-8 tests/unit/scripts/size-gate.test.ts::size_gate_fails_above_150kb_gzip
- TC-49 (NFR-3, performance, integration): page is interactive within 4 s on emulated Fast 3G -> TASK-9 tests/e2e/perf.spec.ts::interactive_within_4s_on_fast_3g
- TC-50 (NFR-4, accessibility, integration): axe at 375 and 1280 px plus keyboard reach of every control -> TASK-6 tests/e2e/a11y.spec.ts::nfr4_axe_at_both_widths_and_keyboard_usable
- TC-51 (NFR-5, privacy, integration): no requests, cookies or storage after load -> TASK-7 tests/e2e/privacy.spec.ts::nfr5_no_requests_cookies_or_storage_after_load
- TC-52 (NFR-6, security, integration): security headers present on every status, including 404 -> TASK-4 tests/container/nginx.test.ts::nfr6_headers_on_every_status_including_404
- TC-53 (NFR-7, observability, integration): every request writes a JSON access log line carrying the trace id -> TASK-4 tests/container/nginx.test.ts::nfr7_json_log_line_carries_trace_id
- TC-54 (NFR-8, maintainability): coverage below the 90% line threshold fails the check -> TASK-8 tests/unit/scripts/coverage-gate.test.ts::coverage_below_90_fails_check
- TC-55 (NFR-9, maintainability): the mapping script fails when an AC id has no test -> TASK-8 tests/unit/scripts/ac-mapping.test.ts::script_fails_when_ac_id_has_no_test
- TC-56 (AC-28, permission, integration): POST, PUT or DELETE to / is refused by nginx with 405 -> TASK-4 tests/container/nginx.test.ts::write_methods_to_root_refused_with_405

## Agent notes
- Assumed: the earlier plan was not in front of me. I rebuilt the ten tasks, order, files and traceability from the HLD. Check the task ids against the previous plan before relying on any cross-reference to it.
- Assumed: the UX spec's one screen is S1, the converter page. TASK-5 and TASK-6 both build it, and TASK-6 adds the accessibility markup and CSS.
- Assumed: there is no acceptance repo (ADR-TEMPC-FEAT-1-5), so there is no Acceptance tests section. AC-1 and AC-2 run as Playwright tests in tempc-web on every pull request.
- Changed: TASK-4's nginx config returns 405 for any method other than GET or HEAD, as the permission case requires. `limit_except` would return 403, so the config uses `return 405`.
- Traded off: TASK-8 and TASK-9 implement no AC directly and say why. Merging them into TASK-5 would make that task too large for one pull request.
- Open: please confirm AC-1 and AC-2 as critical at G2. With no acceptance repo they have no journey id yet.