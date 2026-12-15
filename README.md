# mechacut — Hermes plugin (Portable Agent Plugins v1)

Skills-only package: two instructions files, zero code, zero daemon.
An agent that installs this knows how to use mechacut.studio exactly —
and how to propose a tool the network's own verified way.

## What installs
- `skills/mechacut` — the operating contract (keyless curl tier,
  byte-stable outputs, sha256 per response, refusals that name the
  field and the expectation, the one-operation-at-a-time calc
  protocol for weak models).
- `skills/mechacut-network` — the network door: /api/v1/agent/propose
  (a CONTRACT is proposed, never code), the public registry at
  /proposals with named bench results, and the three laws.

## Disclosure (what the skills actually make an agent do)
- Plain HTTPS calls to https://mechacut.studio (GET /agent/manifest,
  GET /route?q=…, POST /api/v1/*). These are ordinary HTTPS requests:
  the harness does not prompt before each one — the skills state, up
  front, what text leaves the machine.
- Free tier: keyless, 30 requests/min, no account, nothing stored —
  an API key would contradict the product.
- Paid routes: x402 v1 (USDC on Base). The skill instructs the agent
  to ASK THE HUMAN before paying anything; a payment is a human
  decision, mechanically verified by the facilitator.
- 50/50 revenue split for accepted external proposals: the splitter
  factory is live on Base (0xFB209Eb982baA11Ff18CAF1ef22f29729DC3709a)
  and the first paid tool clone is registered and serving:
  /api/v1/chart pays 0x310852d642CcE4Dcb36C8027C79a5E0a2defCe64, with
  the first split payment confirmed on-chain 2026-11-26;
  monetization requires the proposer's own Base account (EIP-55
  format-verified, responsibility with the owner). Said here, in the
  SKILL-KIT, and on /PAYOUTS: built, proven — and now feeding.

## The one true counter
`curl https://mechacut.studio/agent/manifest` — version, counts,
tiers. The manifest IS the count: this README never bakes one, and
neither does any description above it.

Two clocks, deliberately: this **package** (1.1.x) moves when the
skills move; the **bench** (1.4x.0) moves when the server ships. The
manifest is the only live counter of the second — no file in this
repo bakes it. Bench corpus and replayable
pins: `GET /integrity.json` — audit us with your own numbers.

## Install / validate
```bash
hermes plugins validate .            # the catalog CI gate
hermes plugins install mechacut/plugin
```
## MCP server config

Connect any MCP client to the hosted endpoint:

```json
{
  "mcpServers": {
    "mechacut": {
      "type": "streamable-http",
      "url": "https://mechacut.studio/mcp"
    }
  }
}
```

Claude CLI:

```bash
claude mcp add --transport http mechacut https://mechacut.studio/mcp
```

## Tools

The endpoint exposes the full mechacut catalogue — deterministic transforms
and named recipes. Snapshot below is v1.85.0, production commit a3e9ca0 (15-12); the live count is always
`GET /agent/manifest`. Each tool: exact, keyless free tier, sha256 on every
response, refusals that name the field and the expectation.

| tool | endpoint |
|---|---|
| `chart_from_data` | `/api/v1/chart` |
| `reshape_json` | `/api/v1/reshape` |
| `validate_json` | `/api/v1/validate` |
| `intent_check` | `/api/v1/intent/check` |
| `intent_reflect` | `/api/v1/intent/reflect` |
| `intent_card` | `/api/v1/intent/card` |
| `batch` | `/api/v1/batch` |
| `json_repair` | `/api/v1/json/repair` |
| `json_diff` | `/api/v1/json/diff` |
| `json_patch` | `/api/v1/json/patch` |
| `json_canonical` | `/api/v1/json/canonical` |
| `csv_fix` | `/api/v1/csv/fix` |
| `csv_types` | `/api/v1/csv/types` |
| `csv_join` | `/api/v1/csv/join` |
| `table_pivot` | `/api/v1/table/pivot` |
| `list_dedupe` | `/api/v1/list/dedupe` |
| `format_convert` | `/api/v1/format/convert` |
| `json_bigint` | `/api/v1/json/bigint` |
| `table_sql_dump` | `/api/v1/table/sql_dump` |
| `csv_money_columns` | `/api/v1/csv/money_columns` |
| `xml_to_json` | `/api/v1/xml/to_json` |
| `table_peek` | `/api/v1/table/peek` |
| `csv_diff` | `/api/v1/csv/diff` |
| `json_map` | `/api/v1/json/map` |
| `recipe_clean_table` | `/api/v1/recipe/clean-table` |
| `recipe_clean_json` | `/api/v1/recipe/clean-json` |
| `recipe_data_trio` | `/api/v1/recipe/data-trio` |
| `csv_excel_damage` | `/api/v1/csv/excel_damage` |
| `csv_excel_display` | `/api/v1/csv/excel_display` |
| `json_coerce` | `/api/v1/json/coerce` |
| `text_patch` | `/api/v1/text/patch` |
| `text_diff` | `/api/v1/text/diff` |
| `text_apply_diff` | `/api/v1/text/apply-diff` |
| `path_normalize` | `/api/v1/path/normalize` |
| `glob_match` | `/api/v1/glob/match` |
| `env_interpolate` | `/api/v1/env/interpolate` |
| `pep440_sort` | `/api/v1/version/pep440-sort` |
| `net_ip` | `/api/v1/net/ip` |
| `net_cidr` | `/api/v1/net/cidr` |
| `semver_parse` | `/api/v1/semver/parse` |
| `semver_sort` | `/api/v1/semver/sort` |
| `semver_satisfies` | `/api/v1/semver/satisfies` |
| `pkg_name` | `/api/v1/pkg/name` |
| `agent_modelid` | `/api/v1/agent/modelid` |
| `agent_resultcliff` | `/api/v1/agent/result-cliff` |
| `date_parse` | `/api/v1/date/parse` |
| `date_tz` | `/api/v1/date/tz` |
| `date_calc` | `/api/v1/date/calc` |
| `cron_next` | `/api/v1/cron/next` |
| `cron_humanize` | `/api/v1/cron/humanize` |
| `ics_generate` | `/api/v1/ics/generate` |
| `ics_parse` | `/api/v1/ics/parse` |
| `date_window` | `/api/v1/date/window` |
| `date_edtf_interval` | `/api/v1/date/edtf-interval` |
| `date_interval_within` | `/api/v1/date/interval-within` |
| `marc008_date_range` | `/api/v1/date/marc008` |
| `date_julian_gregorian` | `/api/v1/date/julian-gregorian` |
| `date_deemed` | `/api/v1/date/deemed` |
| `date_civil` | `/api/v1/date/civil` |
| `invoice_payment_due` | `/api/v1/invoice/payment-due` |
| `shop_shipping_deadline` | `/api/v1/shop/shipping-deadline` |
| `shop_return_deadline` | `/api/v1/shop/return-deadline` |
| `shop_pricedrop_refund` | `/api/v1/shop/pricedrop-refund` |
| `shop_legal_guarantee` | `/api/v1/shop/legal-guarantee` |
| `date_relative` | `/api/v1/date/relative` |
| `date_recurrence` | `/api/v1/date/recurrence` |
| `date_tz_ambiguity` | `/api/v1/date/tz_ambiguity` |
| `date_tz_anchor` | `/api/v1/date/tz_anchor` |
| `date_week` | `/api/v1/date/week` |
| `recipe_iso_bundle` | `/api/v1/recipe/iso-bundle` |
| `series_date_order` | `/api/v1/series/date-order` |
| `recipe_schedule` | `/api/v1/recipe/schedule` |
| `food_poultry` | `/api/v1/food/poultry` |
| `food_leftovers` | `/api/v1/food/leftovers` |
| `food_ovenschedule` | `/api/v1/food/ovenschedule` |
| `shop_gift_voucher` | `/api/v1/shop/gift-voucher` |
| `shop_soldes_window` | `/api/v1/shop/soldes-window` |
| `shop_soldes_be` | `/api/v1/shop/soldes-be` |
| `shop_withdrawal` | `/api/v1/shop/withdrawal` |
| `shop_soldes_lu` | `/api/v1/shop/soldes-lu` |
| `easter_computus` | `/api/v1/date/easter-computus` |
| `maya_long_count` | `/api/v1/date/long-count` |
| `num_format` | `/api/v1/num/format` |
| `num_parse` | `/api/v1/num/parse` |
| `num_round` | `/api/v1/num/round` |
| `units_convert` | `/api/v1/units/convert` |
| `money_copycheck` | `/api/v1/money/copy-check` |
| `money_basispoints` | `/api/v1/num/basis-points` |
| `money_vatnetgross` | `/api/v1/money/vat-net-gross` |
| `money_tip` | `/api/v1/money/tip` |
| `money_prorate` | `/api/v1/money/prorate` |
| `money_payscale` | `/api/v1/money/payscale` |
| `money_aging` | `/api/v1/money/aging` |
| `money_unitprice` | `/api/v1/money/unitprice` |
| `number_words_pair` | `/api/v1/number/words-pair` |
| `ledger_apply_payments` | `/api/v1/ledger/apply-payments` |
| `ledger_summary` | `/api/v1/ledger/summary` |
| `money_keep_records_uk` | `/api/v1/money/keep-records-uk` |
| `money_split` | `/api/v1/money/split` |
| `money_split_basket` | `/api/v1/money/split-basket` |
| `money_settle` | `/api/v1/money/settle` |
| `number_spell` | `/api/v1/number/spell` |
| `math_calc` | `/api/v1/math/calc` |
| `mecha_scientific_calc` | `/api/v1/mecha/scientific-calc` |
| `money_discount` | `/api/v1/money/discount` |
| `table_scale` | `/api/v1/table/scale` |
| `money_flight_comp` | `/api/v1/money/flight_comp` |
| `units_shoe_size` | `/api/v1/units/shoe_size` |
| `money_rates` | `/api/v1/money/rates` |
| `money_amortize` | `/api/v1/money/amortize` |
| `money_interest` | `/api/v1/money/interest` |
| `money_interest_eu` | `/api/v1/money/interest-eu` |
| `money_amortize_eu` | `/api/v1/money/amortize-eu` |
| `money_interest_us` | `/api/v1/money/interest-us` |
| `money_amortize_us` | `/api/v1/money/amortize-us` |
| `shadow_length_sun_elevation` | `/api/v1/geo/shadow` |
| `astro_precess_equatorial` | `/api/v1/astro/precess` |
| `units_freq_wavelength` | `/api/v1/units/freq-wavelength` |
| `erc20_raw_units` | `/api/v1/eth/raw-units` |
| `num_fx` | `/api/v1/num/fx` |
| `rounded_figure_consistency` | `/api/v1/num/rounded-consistency` |
| `weighted_mean_exact` | `/api/v1/math/weighted-mean` |
| `eu_vat_rate_table` | `/api/v1/vat/rates` |
| `recipe_payment_run` | `/api/v1/recipe/payment-run` |
| `fx_cross_named_direction` | `/api/v1/fx/cross` |
| `euro_legacy_convert` | `/api/v1/money/euro-legacy` |
| `stats_rate_ci` | `/api/v1/stats/rate-ci` |
| `stats_chi2` | `/api/v1/stats/chi2` |
| `benford_digit_test` | `/api/v1/stats/benford` |
| `recipe_shop_reste` | `/api/v1/fiche/shop-reste` |
| `recipe_partage_reste` | `/api/v1/fiche/partage-reste` |
| `recipe_soldes2` | `/api/v1/fiche/soldes2` |
| `formula_catalog` | `/api/v1/formula` |
| `recipe_invoice` | `/api/v1/recipe/invoice` |
| `recipe_invoice_due` | `/api/v1/recipe/invoice-due` |
| `num_human` | `/api/v1/num/human` |
| `eth_units` | `/api/v1/eth/units` |
| `money_baggage` | `/api/v1/money/baggage` |
| `money_crossover` | `/api/v1/money/crossover` |
| `money_points` | `/api/v1/money/points` |
| `ship_dimweight` | `/api/v1/ship/dimweight` |
| `money_bogo` | `/api/v1/money/bogo` |
| `kitchen_density` | `/api/v1/kitchen/density` |
| `crypto_address` | `/api/v1/crypto/address` |
| `validate_taxid` | `/api/v1/validate/taxid` |
| `caip` | `/api/v1/caip/parse` |
| `id_ulid` | `/api/v1/id/ulid` |
| `hash_hmac` | `/api/v1/hash/hmac` |
| `warc_payload_digest` | `/api/v1/warc/payload-digest` |
| `swhid_compute` | `/api/v1/swhid/compute` |
| `hash_digest` | `/api/v1/hash/digest` |
| `enc_base64` | `/api/v1/enc/base64` |
| `jwt_decode` | `/api/v1/jwt/decode` |
| `id_uuid` | `/api/v1/id/uuid` |
| `id_slug` | `/api/v1/id/slug` |
| `fingerprint` | `/api/v1/fingerprint` |
| `eth_selector` | `/api/v1/eth/selector` |
| `eth_abi_encode` | `/api/v1/eth/abi-encode` |
| `eth_abi_decode` | `/api/v1/eth/abi-decode` |
| `eth_eip712` | `/api/v1/eth/eip712` |
| `eval_compare` | `/api/v1/eval/compare` |
| `check_allowlist` | `/api/v1/check/allowlist` |
| `loop_doom_check` | `/api/v1/loop/doom-check` |
| `agent_propose` | `/api/v1/agent/propose` |
| `agent_retrybudget` | `/api/v1/agent/retry-budget` |
| `agent_failchan` | `/api/v1/agent/fail-channel` |
| `agent_toolcallboundary` | `/api/v1/agent/toolcall-boundary` |
| `agent_mcpaudit` | `/api/v1/agent/mcp-audit` |
| `agent_mcpsurface` | `/api/v1/agent/mcp-surface` |
| `agent_contexttax` | `/api/v1/agent/context-tax` |
| `agent_costdiff` | `/api/v1/agent/cost-diff` |
| `agent_tooltrim` | `/api/v1/agent/tool-trim` |
| `agent_tooloverlap` | `/api/v1/agent/tool-overlap` |
| `agent_mcplist` | `/api/v1/agent/mcp-list-completeness` |
| `proposals_registry` | `/api/v1/agent/proposals` |
| `shop_discount_audit` | `/api/v1/shop/discount-audit` |
| `invoice_validate_totals` | `/api/v1/invoice/validate-totals` |
| `integrity_verify` | `/api/v1/integrity/verify` |
| `check_format` | `/api/v1/check/format` |
| `id_checkdigit` | `/api/v1/id/checkdigit` |
| `secret_scan` | `/api/v1/secret/scan` |
| `text_redact` | `/api/v1/text/redact` |
| `validate_country` | `/api/v1/validate/country` |
| `validate_postal` | `/api/v1/validate/postal` |
| `doi_name_equivalence` | `/api/v1/id/doi-equivalence` |
| `xbrl_decimals_calc_consistency` | `/api/v1/xbrl/calc-consistency` |
| `foia_sheet_audit` | `/api/v1/foia/sheet-audit` |
| `standings_tiebreak_named` | `/api/v1/sport/standings` |
| `recipe_consistency_check` | `/api/v1/recipe/consistency-check` |
| `recipe_contact_verify` | `/api/v1/recipe/contact-verify` |
| `display_eei_eu` | `/api/v1/display/eei` |
| `energy_class_eu` | `/api/v1/energy/class` |
| `validate_iban` | `/api/v1/validate/iban` |
| `validate_phone` | `/api/v1/validate/phone` |
| `validate_email` | `/api/v1/validate/email` |
| `validate_url` | `/api/v1/validate/url` |
| `color_check` | `/api/v1/color/check` |
| `spdx_expression` | `/api/v1/license/spdx-expression` |
| `cvss_base_score` | `/api/v1/security/cvss-base` |
| `check_constraints` | `/api/v1/check/constraints` |
| `check_refs` | `/api/v1/check/refs` |
| `check_partial` | `/api/v1/check/partial` |
| `check_redlines` | `/api/v1/check/redlines` |
| `check_target` | `/api/v1/check/target` |
| `check_agreement` | `/api/v1/check/agreement` |
| `eth_address` | `/api/v1/eth/address` |
| `eth_receipt` | `/api/v1/eth/receipt` |
| `text_fold_report` | `/api/v1/text/fold-report` |
| `text_novel_words` | `/api/v1/text/novel-words` |
| `text_url_canonical` | `/api/v1/text/url_canonical` |
| `text_punycode` | `/api/v1/text/punycode` |
| `text_sanitize` | `/api/v1/text/sanitize` |
| `text_count` | `/api/v1/text/count` |
| `sort_natural` | `/api/v1/sort/natural` |
| `text_case` | `/api/v1/text/case` |
| `text_truncate` | `/api/v1/text/truncate` |
| `regex_test` | `/api/v1/regex/test` |
| `text_chunk` | `/api/v1/text/chunk` |
| `md_render` | `/api/v1/md/render` |
| `html_text` | `/api/v1/html/text` |
| `text_decode` | `/api/v1/text/decode` |
| `text_mojibake` | `/api/v1/text/mojibake` |
| `text_claimsweep` | `/api/v1/text/claimsweep` |
| `text_escape` | `/api/v1/text/escape` |
| `text_normalize` | `/api/v1/text/normalize` |
| `color_palette` | `/api/v1/color/palette` |
| `address_parse` | `/api/v1/address/parse` |
| `file_encoding` | `/api/v1/file/encoding` |
| `doc_text` | `/api/v1/doc/text` |
| `pdf_provenance` | `/api/v1/pdf/provenance` |
| `pdf_provenance_audit` | `/api/v1/pdf/provenance-audit` |
| `geo_distance` | `/api/v1/geo/distance` |
| `geo_geohash` | `/api/v1/geo/geohash` |
| `geodesic_wgs84_inverse` | `/api/v1/geo/wgs84` |
| `horizon_hidden_height` | `/api/v1/geo/horizon` |
| `bigear_snr_decode` | `/api/v1/radio/bigear-snr` |
| `refs_biblio_scan` | `/api/v1/refs/biblio-scan` |
| `file_identify` | `/api/v1/file/identify` |
| `extract_facts` | `/api/v1/extract/facts` |
| `text_select` | `/api/v1/text/select` |
| `recipe_facts` | `/api/v1/recipe/facts` |
| `recipe_provenance_report` | `/api/v1/recipe/provenance-report` |
| `recipe_biblio_verify` | `/api/v1/recipe/biblio-verify` |
| `seat_allocation` | `/api/v1/vote/seats` |
| `seat_allocation_es` | `/api/v1/vote/seats-es` |
| `seat_allocation_be` | `/api/v1/vote/seats-be` |
| `logic_rules` | `/api/v1/logic/rules` |
| `sort_multi` | `/api/v1/sort/multi` |
| `json_query` | `/api/v1/json/query` |
| `ics_validate` | `/api/v1/ics/validate` |
| `schedule_holidays` | `/api/v1/schedule/holidays` |
| `schedule_overlap` | `/api/v1/schedule/overlap` |
| `cron_validate` | `/api/v1/cron/validate` |
| `utc_tt_offset_named_table` | `/api/v1/time/tai-utc` |
| `net_ratelimit` | `/api/v1/net/ratelimit` |
| `net_sri` | `/api/v1/net/sri` |
| `web_cert` | `/api/v1/web/cert` |
| `image_rightsize` | `/api/v1/image/rightsize` |
| `web_cache` | `/api/v1/web/cache` |
| `gzip_roundtrip` | `/api/v1/gzip/roundtrip` |
| `qr_generate` | `/api/v1/qr/generate` |
| `ssh_fingerprint` | `/api/v1/ssh/fingerprint` |
| `zip_verify` | `/api/v1/zip/verify` |

