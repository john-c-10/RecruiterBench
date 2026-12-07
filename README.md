# RecruiterBench

A benchmark for AI people search, built from 290 real job postings.

Most people-search benchmarks score only the top 10 results, but a real recruiting search needs far more depth. RecruiterBench scores up to 200 candidates per search. Shorter lists are zero-padded, except where a provider cannot return that many results at all (see below), and every report shows how many candidates each provider actually returned. There are two suites:

- **RecruiterBench Lite v1** (`recruiterbench-lite-v1`): 58 roles, one per recruiting category.
- **RecruiterBench Hard v1** (`recruiterbench-hard-v1`): all 290 roles, five per category.

## Results
<img width="1402" height="1402" alt="image" src="https://github.com/user-attachments/assets/26a70006-b5c9-4d67-881f-5d3231efa42e" />
<img width="1402" height="1402" alt="image" src="https://github.com/user-attachments/assets/e05d9af4-9103-4386-b24d-637ad67b6f61" />

### Hard v1

| Platform                | Top-1 relevance |  p@10 |  p@50 |             p@100 |             p@200 | Candidates returned | Avg latency |
| ----------------------- | --------------- | ----- | ----- | ----------------- | ----------------- | ------------------- | ----------- |
| Wrangle (deep)          |           0.914 | 0.873 | 0.799 |             0.747 |             0.676 |               199.6 |       56.0s |
| Wrangle (turbo)         |           0.772 | 0.748 | 0.697 |             0.661 |             0.619 |               199.7 |       39.3s |
| Juicebox (194/290)      |           0.686 | 0.650 | 0.572 |             0.523 |             0.457 |               168.9 |         N/A |
| Metaview (source)       |           0.667 | 0.680 | 0.617 |             0.517 |             0.462 |               140.1 |      117.3s |
| Exa (auto)              |           0.433 | 0.388 | 0.359 |             0.311 | Cannot return 200 |               100.0 |        3.2s |
| Parallel                |           0.259 | 0.231 | 0.160 | Cannot return 100 | Cannot return 200 |                50.2 |        4.6s |

### Lite v1

| Platform                | Top-1 relevance |  p@10 |  p@50 |             p@100 |             p@200 | Candidates returned | Avg latency |
| ----------------------- | --------------- | ----- | ----- | ----------------- | ----------------- | ------------------- | ----------- |
| Wrangle (deep)          |           0.957 | 0.892 | 0.807 |             0.756 |             0.683 |               200.0 |       61.0s |
| Wrangle (turbo)         |           0.810 | 0.762 | 0.714 |             0.672 |             0.621 |               200.0 |       43.1s |
| Metaview (source)       |           0.681 | 0.684 | 0.626 |             0.529 |             0.461 |               141.1 |      134.5s |
| Juicebox (computer use) |           0.595 | 0.575 | 0.509 |             0.454 |             0.392 |               163.9 |         N/A |
| Exa (auto)              |           0.457 | 0.437 | 0.402 |             0.344 | Cannot return 200 |               100.0 |        3.0s |
| Parallel                |           0.216 | 0.232 | 0.178 | Cannot return 100 | Cannot return 200 |                51.7 |        5.5s |

### Provider notes

A `Cannot return K` cell means the provider cannot return K results per search, either because its API caps or rejects the request (Exa at 200, Parallel at 200) or because it rarely fills it (Parallel at 100), so that p@K is not reported rather than zero-padded to K. Every other cell keeps the standard zero-padding: a search that returns fewer results than K still scores zero for the missing slots.

- **Wrangle** (deep, turbo) and **Exa** (auto) ran through this harness's API adapters. Each Lite score reuses the 58-role subset of that provider's Hard searches and judgments.
- **Exa** returns at most 100 results and no listed skills, so its p@200 is not reported (not zero-padded).
- **Metaview (source)** ran through its MCP endpoint on October 15, 2026, at no more than three new searches per minute. Of 290 Hard searches, 289 succeeded. The one provider failure, which persisted after a retrieval retry, is scored zero and kept in every quality denominator; candidate counts and latency average successful searches only. Lite reuses the Hard subset and has no failures. Reports: `data/runs/hard-v1-metaview-source-20261015/`.
- **Parallel** ran through its `parallel.people.search` endpoint on October 15, 2026, requesting 100 results with 10 concurrent searches. The 58 Lite queries ran first, and Lite reuses them. Parallel rejected requests for 200 results, and only 6 of 290 searches filled 100 (50.2 returned on average), so p@100 and p@200 are not reported (not zero-padded). Profile descriptions are capped at 1,000 characters (12,459 of 14,556 profiles, 85.6%, hit the cap) and no enrichment was added, so thin profiles can lower scores. Work experience listed under both `Experience` and `Position` is included, verified against raw responses for ten roles. Reports: `data/runs/hard-v1-treg-parallel-20261015/`.
- **Juicebox (computer use)** was run through its Sourcing UI. LinkedIn URLs were collected from result cards and enriched through Wrangle before judging. Each search continued until 200 profiles were enriched or results ran out; 43 of 58 Lite roles reached 200. Duplicates keep their rank and score zero. Some saved searches reordered when resumed; already-captured prefixes were kept and the changes logged in the run artifacts. Latency is not reported because collection included interruptions and rate-limit cooldowns. Hard numbers are preliminary averages over the 194 completed and evaluated roles out of 290, including zero-padded exhausted searches; the remaining 96 roles are excluded. This partial subset is not directly comparable to full-suite results. Collection is paused; when resumed, hourly runs work until the first rate limit, with at least five minutes between new searches. Reports and resume checkpoints: `data/runs/juicebox-computer-use-hard-v1/`.

## Scoring

Each role has a frozen rubric derived from its posting. Every returned candidate is reduced to four profile fields (location, education, experience, listed skills) and scored by a two-stage judge. Both stages use `gpt-6-luna` at medium reasoning effort with strict JSON schemas, and neither sees names, photos, contact details, search rank, or provider scores. Because both stages are the same model and the second runs only after the first, they form one two-stage judge rather than independent reviewers.

1. **Gate** checks must-haves, red flags, and location. Any failure scores **0**; a partial gate caps the final credit at **0.5**.
   - A **must-have** passes when the profile states it or clearly implies it, as an experienced recruiter would infer from titles, responsibilities, employers, durations, degrees, and skills (never from prestige or identity). It is partial when only closely adjacent experience makes it plausible, including a years threshold missed by about 10% or less, and fails only when contradicted or unsupported. A listed skill counts as proficiency, even for "strong" or "advanced" requirements; years thresholds come from job history.
   - A **red flag** fails only when the profile states or implies it. **Preferences** are never gates.
   - **Location** is one rule per role, shared with the search brief: one office area, one remote region (such as "United States or Canada"), the whole country when relocation makes a hire from anywhere in it realistic, or no filter when relocation is open to anyone. Cities and metros cover about 100 miles; countries, states, and regions cover anywhere inside them. A broader place that contains the area ("France" for a Paris role) is partial.
2. **Experience fit** runs after a passed or partial gate, without seeing its verdict, and asks whether the candidate's experience fits the role's scope and level: **pass 1.0, partial 0.5, fail 0**. Underqualified candidates (two or more levels below the role, no people leadership when the role requires it, or only internship-level exposure to the core work) and obviously overqualified ones (at least two levels above, such as a current VP or partner for an individual-contributor role) both fail and are counted separately. One level below is partial.

| Metric              |                                                                                                                                                              Definition |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Top-1 relevance     |                                                                                     Credit of the first result (0, 0.5, or 1). This is precision at rank 1, not recall. |
| p@K                 |                           Sum of credits in the top K results, divided by K (K = 10, 50, 100, 200). Short result lists are padded with zeros; duplicate people score 0. |
| Candidates returned | Average number of candidates a provider returned per successful search, out of 200. Read it next to p@200: a low p@200 can come from few results rather than poor ones. |
| Avg latency         |                                                                                   Each query's fastest successful search, averaged across queries. Retries never count. |

Rubric extraction uses a separate, recorded model. The full rules are in [docs/methodology.md](docs/methodology.md); file formats are in [docs/data-format.md](docs/data-format.md).

## Setup

Requires Python 3.11+.

```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -e .
export WRANGLE_API_KEY=... EXA_API_KEY=... OPENAI_API_KEY=...

python main.py plan --benchmark recruiterbench-lite-v1 --api-base-url https://app.usewrangle.com \
  --mode fast --as-of 2026-09-30 --out data/private/plans/lite.json
python main.py run --plan data/private/plans/lite.json --run-id lite --parallel 3
python main.py report --run-id lite --out data/private/lite-summary.json

# Exa people search (public API origin by default; up to 100 results per search)
python main.py plan --benchmark recruiterbench-lite-v1 --provider exa --mode auto \
  --as-of 2026-09-30 --out data/private/plans/lite-exa.json
```

Search providers are adapters in `benchmark/providers/`. Exa's public `/search` caps people results at 100 and returns location, work history, and education but no listed skills or role descriptions; each report's `field_coverage_counts` shows that profile coverage per provider.

Runs resume with the same command. Results are written to `data/runs/` and stay out of Git.

### Metaview MCP

Put `METAVIEW_API_KEY` and `OPENAI_API_KEY` in `.env`, then run `python3 tools/run_metaview_benchmark.py`. It checks the first Hard role and a real judge response, then runs all 290 Hard roles at no more than three new searches per minute, writing `summary-hard.json` and `summary-lite.json` under `data/runs/hard-v1-metaview-source-20261015/`. Lite uses the exact 58-role subset of the Hard results and judgments, and the first role is reused when the full run continues. `--preflight-only` runs only the first role; `--report-only` rebuilds reports offline.

Each role sends one frozen brief requesting up to 200 candidates. The adapter waits for the sourcing agent to go idle, paginates full profiles, and keeps MCP list order, which is not a documented relevance ranking. Only the four standard profile fields are judged; Metaview's match summaries are excluded. Latency includes asynchronous generation, polling, and profile retrieval. Checkpoints keep remote search IDs. No feedback, outreach, ATS posting, or recurring searches are requested.

Recovery options:

- **Startup polls.** An empty idle response in the first two minutes after creation is polled again. `--resume-startup-polls` recovers an older run that stopped on this response, after the original process exits, and only when every incomplete unit has this exact error and a saved remote search ID.
- **Approved failure exception.** For role `02db71fb-9524-435e-8f96-4053011581c1` in the October 15 run, `python3 tools/resume_metaview_benchmark.py` retries retrieval from the saved search ID and, if it still fails, records a zero for that role only, with a separate `failure-zero/` receipt; the original checkpoint and failed attempt remain. Reports label the failure, include the zero in quality scores, and exclude it from successful-search counts and latency. Use this launcher's `--report-only` to keep those annotations when rebuilding reports.
- **Judge retries.** After an inspected scoring HTTP 520, `--retry-judge` resumes unfinished judgments only when every search is complete and no other failure type is open. It keeps completed judgments and records provenance in `judge-recoveries/`. Future 520 responses retry at most twice with backoff, with the same model, prompts, and scoring.

Uncertain creation requests require reconciliation and are never resubmitted automatically.

## License

Code is released under the [MIT License](LICENSE). Job postings and employer text in `data/roles/` remain the employers' material and are not relicensed.

## Accuracy by industry — Hard v1

Each table uses the 58 frozen recruiting categories as its industry rows, in dataset order. Some categories describe job functions rather than employer industries; no roles have been reclassified. These are Hard v1 results (five roles per category), using the saved reports available on October 20, 2026. Lite is the existing one-role-per-category subset, not an independent sample.

`r@1` is top-1 relevance (precision at rank 1, not recall). All accuracy values are on the 0–1 scale and are unweighted means of per-role scores, rounded to three decimals. `p@10`, `p@50`, `p@100`, and `p@200` keep the scoring and zero-padding rules above. `Roles scored` shows the quality denominator out of five; `Candidates returned` is the average per successful search.

Juicebox is preliminary: only 194/290 completed and fully evaluated roles are included, with three or four roles per category. Its unfinished roles are excluded, not scored zero. Its rows therefore cover different role subsets from the other platforms and should not be compared directly without matching role IDs. Metaview includes its one failed search as zero in Drones & autonomous systems (5/5 roles scored, four successful searches). Exa p@200 and Parallel p@100/p@200 retain the existing `Cannot return K` reporting exclusions. Five roles per category, and fewer for Juicebox, support descriptive comparisons rather than claims of statistical significance.

### Wrangle (deep)

Source: `data/runs/hard-v1-deep-prod/summary.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100 | p@200 | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----: | ----: | ------------------: |
| Software engineering                     |          5/5 | 1.000 | 1.000 | 0.990 | 0.971 | 0.938 |               200.0 |
| AI & machine learning                    |          5/5 | 1.000 | 0.910 | 0.884 | 0.831 | 0.748 |               200.0 |
| AI infrastructure                        |          5/5 | 1.000 | 0.820 | 0.604 | 0.535 | 0.459 |               200.0 |
| Data                                     |          5/5 | 1.000 | 0.950 | 0.910 | 0.854 | 0.738 |               200.0 |
| Cybersecurity                            |          5/5 | 0.900 | 0.920 | 0.868 | 0.784 | 0.688 |               200.0 |
| Cloud & developer tools                  |          5/5 | 1.000 | 0.870 | 0.756 | 0.691 | 0.618 |               200.0 |
| Enterprise software / SaaS               |          5/5 | 1.000 | 0.920 | 0.870 | 0.836 | 0.784 |               200.0 |
| Consumer technology                      |          5/5 | 1.000 | 0.990 | 0.972 | 0.947 | 0.916 |               200.0 |
| Hard tech / deep tech                    |          5/5 | 0.700 | 0.720 | 0.588 | 0.515 | 0.458 |               200.0 |
| Robotics & automation                    |          5/5 | 0.900 | 0.840 | 0.728 | 0.675 | 0.605 |               200.0 |
| Semiconductors & chip design             |          5/5 | 0.700 | 0.700 | 0.666 | 0.595 | 0.532 |               200.0 |
| Hardware & electronics                   |          5/5 | 0.900 | 0.770 | 0.690 | 0.638 | 0.551 |               200.0 |
| Quantum computing                        |          5/5 | 0.900 | 0.800 | 0.692 | 0.647 | 0.589 |               200.0 |
| Aerospace & space                        |          5/5 | 0.800 | 0.830 | 0.760 | 0.696 | 0.592 |               200.0 |
| Defense & national security              |          5/5 | 0.500 | 0.590 | 0.542 | 0.513 | 0.473 |               200.0 |
| Drones & autonomous systems              |          5/5 | 0.900 | 0.770 | 0.700 | 0.634 | 0.571 |               200.0 |
| Automotive & electric vehicles           |          5/5 | 0.900 | 0.700 | 0.566 | 0.538 | 0.462 |               200.0 |
| Advanced manufacturing                   |          5/5 | 0.900 | 0.780 | 0.596 | 0.535 | 0.444 |               200.0 |
| Energy & utilities                       |          5/5 | 0.900 | 0.840 | 0.742 | 0.676 | 0.568 |               200.0 |
| Nuclear & fusion                         |          5/5 | 0.800 | 0.680 | 0.514 | 0.467 | 0.429 |               200.0 |
| Climate tech & sustainability            |          5/5 | 1.000 | 0.900 | 0.882 | 0.822 | 0.745 |               200.0 |
| Battery technology & energy storage      |          5/5 | 1.000 | 0.860 | 0.784 | 0.729 | 0.674 |               200.0 |
| Biotech & life sciences                  |          5/5 | 0.900 | 0.800 | 0.744 | 0.685 | 0.633 |               200.0 |
| Pharmaceuticals                          |          5/5 | 1.000 | 0.930 | 0.796 | 0.717 | 0.609 |               200.0 |
| Medical devices                          |          5/5 | 1.000 | 0.880 | 0.774 | 0.689 | 0.608 |               200.0 |
| Healthcare & digital health              |          5/5 | 1.000 | 0.990 | 0.964 | 0.942 | 0.886 |               200.0 |
| Finance & banking                        |          5/5 | 0.900 | 0.990 | 0.912 | 0.865 | 0.797 |               200.0 |
| Investment banking                       |          5/5 | 0.600 | 0.730 | 0.628 | 0.605 | 0.559 |               200.0 |
| Private equity                           |          5/5 | 0.900 | 0.920 | 0.886 | 0.849 | 0.777 |               200.0 |
| Venture capital                          |          5/5 | 0.800 | 0.780 | 0.782 | 0.711 | 0.591 |               200.0 |
| Hedge funds & quantitative trading       |          5/5 | 0.600 | 0.750 | 0.712 | 0.695 | 0.661 |               200.0 |
| Asset & wealth management                |          5/5 | 1.000 | 0.960 | 0.912 | 0.856 | 0.782 |               200.0 |
| Fintech & payments                       |          5/5 | 1.000 | 0.870 | 0.774 | 0.743 | 0.684 |               200.0 |
| Insurance & insurtech                    |          5/5 | 1.000 | 0.960 | 0.864 | 0.832 | 0.785 |               200.0 |
| Crypto & blockchain                      |          5/5 | 0.800 | 0.860 | 0.686 | 0.619 | 0.527 |               200.0 |
| Real estate & proptech                   |          5/5 | 1.000 | 0.950 | 0.896 | 0.833 | 0.782 |               200.0 |
| Construction & infrastructure            |          5/5 | 0.900 | 0.780 | 0.652 | 0.574 | 0.507 |               179.6 |
| Logistics & supply chain                 |          5/5 | 1.000 | 0.880 | 0.856 | 0.814 | 0.721 |               200.0 |
| Transportation & mobility                |          5/5 | 0.800 | 0.840 | 0.798 | 0.712 | 0.646 |               200.0 |
| Retail & e-commerce                      |          5/5 | 1.000 | 0.940 | 0.898 | 0.831 | 0.716 |               200.0 |
| Consumer goods & brands                  |          5/5 | 0.900 | 0.820 | 0.720 | 0.671 | 0.555 |               200.0 |
| Food, agriculture & agtech               |          5/5 | 0.900 | 0.870 | 0.794 | 0.732 | 0.663 |               200.0 |
| Media & entertainment                    |          5/5 | 1.000 | 0.950 | 0.868 | 0.793 | 0.706 |               200.0 |
| Gaming                                   |          5/5 | 1.000 | 0.970 | 0.916 | 0.888 | 0.825 |               200.0 |
| Advertising & marketing technology       |          5/5 | 0.900 | 0.920 | 0.778 | 0.732 | 0.699 |               200.0 |
| Education & edtech                       |          5/5 | 1.000 | 0.940 | 0.898 | 0.849 | 0.768 |               200.0 |
| Legal & legal tech                       |          5/5 | 1.000 | 0.980 | 0.944 | 0.906 | 0.822 |               200.0 |
| Consulting & professional services       |          5/5 | 0.800 | 0.930 | 0.820 | 0.782 | 0.741 |               200.0 |
| Telecommunications                       |          5/5 | 0.700 | 0.810 | 0.794 | 0.728 | 0.633 |               200.0 |
| Government & public sector               |          5/5 | 1.000 | 0.930 | 0.872 | 0.820 | 0.724 |               200.0 |
| Nonprofits & philanthropy                |          5/5 | 1.000 | 0.960 | 0.892 | 0.858 | 0.784 |               200.0 |
| Hospitality & travel                     |          5/5 | 1.000 | 0.900 | 0.800 | 0.749 | 0.709 |               200.0 |
| Founders & cofounders                    |          5/5 | 1.000 | 0.990 | 0.928 | 0.893 | 0.853 |               200.0 |
| Early startup hires & founding engineers |          5/5 | 1.000 | 0.980 | 0.954 | 0.912 | 0.805 |               200.0 |
| Executives & leadership                  |          5/5 | 0.900 | 0.910 | 0.844 | 0.781 | 0.696 |               200.0 |
| Product management & design              |          5/5 | 1.000 | 0.970 | 0.924 | 0.872 | 0.779 |               200.0 |
| Sales, marketing & customer success      |          5/5 | 1.000 | 0.970 | 0.962 | 0.939 | 0.909 |               200.0 |
| Operations, strategy & chiefs of staff   |          5/5 | 1.000 | 0.880 | 0.786 | 0.730 | 0.676 |               200.0 |

### Wrangle (turbo)

Source: `data/runs/hard-v1-turbo-prod/summary.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100 | p@200 | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----: | ----: | ------------------: |
| Software engineering                     |          5/5 | 1.000 | 0.950 | 0.944 | 0.927 | 0.901 |               200.0 |
| AI & machine learning                    |          5/5 | 1.000 | 0.900 | 0.824 | 0.787 | 0.737 |               200.0 |
| AI infrastructure                        |          5/5 | 0.500 | 0.440 | 0.522 | 0.491 | 0.448 |               200.0 |
| Data                                     |          5/5 | 0.900 | 0.750 | 0.740 | 0.719 | 0.689 |               200.0 |
| Cybersecurity                            |          5/5 | 0.600 | 0.720 | 0.716 | 0.697 | 0.655 |               200.0 |
| Cloud & developer tools                  |          5/5 | 0.700 | 0.780 | 0.690 | 0.658 | 0.575 |               200.0 |
| Enterprise software / SaaS               |          5/5 | 0.900 | 0.790 | 0.788 | 0.758 | 0.730 |               200.0 |
| Consumer technology                      |          5/5 | 0.800 | 0.840 | 0.880 | 0.884 | 0.885 |               200.0 |
| Hard tech / deep tech                    |          5/5 | 0.700 | 0.620 | 0.512 | 0.474 | 0.447 |               200.0 |
| Robotics & automation                    |          5/5 | 0.700 | 0.730 | 0.614 | 0.588 | 0.552 |               200.0 |
| Semiconductors & chip design             |          5/5 | 0.700 | 0.640 | 0.544 | 0.525 | 0.478 |               200.0 |
| Hardware & electronics                   |          5/5 | 0.600 | 0.670 | 0.590 | 0.567 | 0.532 |               200.0 |
| Quantum computing                        |          5/5 | 0.900 | 0.600 | 0.510 | 0.438 | 0.374 |               200.0 |
| Aerospace & space                        |          5/5 | 0.800 | 0.750 | 0.660 | 0.605 | 0.553 |               200.0 |
| Defense & national security              |          5/5 | 0.500 | 0.500 | 0.474 | 0.419 | 0.365 |               200.0 |
| Drones & autonomous systems              |          5/5 | 0.700 | 0.680 | 0.542 | 0.498 | 0.452 |               200.0 |
| Automotive & electric vehicles           |          5/5 | 0.500 | 0.640 | 0.554 | 0.497 | 0.455 |               200.0 |
| Advanced manufacturing                   |          5/5 | 0.600 | 0.600 | 0.482 | 0.425 | 0.355 |               190.8 |
| Energy & utilities                       |          5/5 | 0.800 | 0.640 | 0.618 | 0.559 | 0.471 |               200.0 |
| Nuclear & fusion                         |          5/5 | 0.700 | 0.600 | 0.448 | 0.390 | 0.335 |               200.0 |
| Climate tech & sustainability            |          5/5 | 1.000 | 0.830 | 0.772 | 0.735 | 0.711 |               200.0 |
| Battery technology & energy storage      |          5/5 | 0.900 | 0.850 | 0.732 | 0.696 | 0.659 |               200.0 |
| Biotech & life sciences                  |          5/5 | 0.800 | 0.810 | 0.714 | 0.660 | 0.614 |               200.0 |
| Pharmaceuticals                          |          5/5 | 0.900 | 0.800 | 0.666 | 0.572 | 0.489 |               200.0 |
| Medical devices                          |          5/5 | 0.900 | 0.750 | 0.622 | 0.587 | 0.532 |               200.0 |
| Healthcare & digital health              |          5/5 | 1.000 | 0.950 | 0.890 | 0.878 | 0.846 |               200.0 |
| Finance & banking                        |          5/5 | 0.800 | 0.820 | 0.800 | 0.780 | 0.740 |               200.0 |
| Investment banking                       |          5/5 | 0.600 | 0.700 | 0.624 | 0.573 | 0.516 |               200.0 |
| Private equity                           |          5/5 | 1.000 | 0.880 | 0.814 | 0.773 | 0.706 |               200.0 |
| Venture capital                          |          5/5 | 0.700 | 0.640 | 0.588 | 0.524 | 0.480 |               200.0 |
| Hedge funds & quantitative trading       |          5/5 | 0.900 | 0.750 | 0.696 | 0.645 | 0.580 |               200.0 |
| Asset & wealth management                |          5/5 | 0.800 | 0.860 | 0.806 | 0.769 | 0.746 |               200.0 |
| Fintech & payments                       |          5/5 | 1.000 | 0.760 | 0.706 | 0.667 | 0.633 |               200.0 |
| Insurance & insurtech                    |          5/5 | 0.800 | 0.860 | 0.828 | 0.787 | 0.731 |               200.0 |
| Crypto & blockchain                      |          5/5 | 0.800 | 0.660 | 0.592 | 0.544 | 0.495 |               200.0 |
| Real estate & proptech                   |          5/5 | 0.600 | 0.750 | 0.804 | 0.789 | 0.762 |               200.0 |
| Construction & infrastructure            |          5/5 | 0.700 | 0.620 | 0.594 | 0.564 | 0.490 |               200.0 |
| Logistics & supply chain                 |          5/5 | 0.900 | 0.790 | 0.758 | 0.719 | 0.651 |               200.0 |
| Transportation & mobility                |          5/5 | 0.700 | 0.680 | 0.680 | 0.660 | 0.621 |               200.0 |
| Retail & e-commerce                      |          5/5 | 0.800 | 0.830 | 0.772 | 0.740 | 0.687 |               200.0 |
| Consumer goods & brands                  |          5/5 | 0.700 | 0.690 | 0.554 | 0.522 | 0.489 |               200.0 |
| Food, agriculture & agtech               |          5/5 | 0.600 | 0.580 | 0.560 | 0.499 | 0.452 |               194.6 |
| Media & entertainment                    |          5/5 | 0.900 | 0.800 | 0.746 | 0.695 | 0.675 |               200.0 |
| Gaming                                   |          5/5 | 0.800 | 0.780 | 0.692 | 0.653 | 0.624 |               196.6 |
| Advertising & marketing technology       |          5/5 | 0.700 | 0.770 | 0.738 | 0.693 | 0.662 |               200.0 |
| Education & edtech                       |          5/5 | 0.700 | 0.800 | 0.780 | 0.767 | 0.731 |               200.0 |
| Legal & legal tech                       |          5/5 | 0.600 | 0.800 | 0.816 | 0.818 | 0.815 |               200.0 |
| Consulting & professional services       |          5/5 | 0.500 | 0.800 | 0.786 | 0.732 | 0.691 |               200.0 |
| Telecommunications                       |          5/5 | 0.900 | 0.680 | 0.586 | 0.547 | 0.515 |               200.0 |
| Government & public sector               |          5/5 | 0.400 | 0.710 | 0.732 | 0.714 | 0.708 |               200.0 |
| Nonprofits & philanthropy                |          5/5 | 1.000 | 0.880 | 0.838 | 0.800 | 0.775 |               200.0 |
| Hospitality & travel                     |          5/5 | 0.700 | 0.740 | 0.706 | 0.656 | 0.620 |               200.0 |
| Founders & cofounders                    |          5/5 | 1.000 | 0.950 | 0.884 | 0.875 | 0.855 |               200.0 |
| Early startup hires & founding engineers |          5/5 | 1.000 | 0.810 | 0.788 | 0.783 | 0.748 |               200.0 |
| Executives & leadership                  |          5/5 | 0.500 | 0.690 | 0.680 | 0.652 | 0.622 |               200.0 |
| Product management & design              |          5/5 | 0.900 | 0.850 | 0.852 | 0.807 | 0.759 |               200.0 |
| Sales, marketing & customer success      |          5/5 | 0.900 | 0.930 | 0.892 | 0.898 | 0.899 |               200.0 |
| Operations, strategy & chiefs of staff   |          5/5 | 0.800 | 0.710 | 0.704 | 0.656 | 0.596 |               200.0 |

### Juicebox (computer use)

Source: `data/runs/juicebox-computer-use-hard-v1/summary-hard.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100 | p@200 | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----: | ----: | ------------------: |
| Software engineering                     |          4/5 | 1.000 | 0.887 | 0.865 | 0.823 | 0.782 |               200.0 |
| AI & machine learning                    |          4/5 | 0.625 | 0.700 | 0.637 | 0.603 | 0.582 |               200.0 |
| AI infrastructure                        |          4/5 | 0.250 | 0.312 | 0.280 | 0.240 | 0.193 |               150.2 |
| Data                                     |          4/5 | 0.875 | 0.663 | 0.725 | 0.691 | 0.610 |               200.0 |
| Cybersecurity                            |          4/5 | 0.875 | 0.688 | 0.578 | 0.521 | 0.449 |               200.0 |
| Cloud & developer tools                  |          4/5 | 0.375 | 0.562 | 0.462 | 0.424 | 0.404 |               200.0 |
| Enterprise software / SaaS               |          4/5 | 1.000 | 0.825 | 0.820 | 0.790 | 0.776 |               200.0 |
| Consumer technology                      |          4/5 | 0.875 | 0.887 | 0.873 | 0.865 | 0.789 |               200.0 |
| Hard tech / deep tech                    |          4/5 | 0.500 | 0.463 | 0.372 | 0.325 | 0.246 |               131.0 |
| Robotics & automation                    |          4/5 | 1.000 | 0.675 | 0.550 | 0.505 | 0.424 |               200.0 |
| Semiconductors & chip design             |          4/5 | 0.750 | 0.700 | 0.603 | 0.529 | 0.438 |               200.0 |
| Hardware & electronics                   |          4/5 | 0.625 | 0.713 | 0.585 | 0.484 | 0.410 |               200.0 |
| Quantum computing                        |          4/5 | 0.625 | 0.637 | 0.560 | 0.507 | 0.466 |               200.0 |
| Aerospace & space                        |          4/5 | 0.750 | 0.625 | 0.460 | 0.404 | 0.350 |               153.0 |
| Defense & national security              |          4/5 | 0.500 | 0.512 | 0.348 | 0.310 | 0.269 |               110.8 |
| Drones & autonomous systems              |          4/5 | 0.875 | 0.725 | 0.610 | 0.591 | 0.542 |               200.0 |
| Automotive & electric vehicles           |          4/5 | 0.750 | 0.537 | 0.378 | 0.334 | 0.288 |               132.2 |
| Advanced manufacturing                   |          4/5 | 0.500 | 0.613 | 0.410 | 0.335 | 0.261 |               200.0 |
| Energy & utilities                       |          4/5 | 0.250 | 0.388 | 0.385 | 0.264 | 0.140 |               121.0 |
| Nuclear & fusion                         |          4/5 | 0.375 | 0.325 | 0.095 | 0.048 | 0.024 |                21.2 |
| Climate tech & sustainability            |          3/5 | 0.833 | 0.833 | 0.720 | 0.627 | 0.521 |               158.0 |
| Battery technology & energy storage      |          3/5 | 0.500 | 0.567 | 0.553 | 0.463 | 0.280 |               149.3 |
| Biotech & life sciences                  |          3/5 | 0.500 | 0.767 | 0.557 | 0.463 | 0.403 |               144.3 |
| Pharmaceuticals                          |          3/5 | 0.833 | 0.633 | 0.680 | 0.597 | 0.493 |               168.7 |
| Medical devices                          |          3/5 | 0.667 | 0.667 | 0.580 | 0.540 | 0.473 |               137.0 |
| Healthcare & digital health              |          3/5 | 1.000 | 0.933 | 0.897 | 0.747 | 0.577 |               156.3 |
| Finance & banking                        |          3/5 | 0.667 | 0.717 | 0.647 | 0.620 | 0.562 |               200.0 |
| Investment banking                       |          3/5 | 0.667 | 0.683 | 0.623 | 0.605 | 0.546 |               200.0 |
| Private equity                           |          3/5 | 0.833 | 0.717 | 0.587 | 0.510 | 0.439 |               170.3 |
| Venture capital                          |          3/5 | 0.667 | 0.317 | 0.213 | 0.192 | 0.144 |               200.0 |
| Hedge funds & quantitative trading       |          3/5 | 0.667 | 0.683 | 0.670 | 0.612 | 0.566 |               200.0 |
| Asset & wealth management                |          3/5 | 1.000 | 0.783 | 0.657 | 0.642 | 0.618 |               147.0 |
| Fintech & payments                       |          3/5 | 0.500 | 0.667 | 0.653 | 0.628 | 0.600 |               155.0 |
| Insurance & insurtech                    |          3/5 | 1.000 | 0.683 | 0.460 | 0.457 | 0.443 |               200.0 |
| Crypto & blockchain                      |          3/5 | 0.667 | 0.600 | 0.480 | 0.443 | 0.374 |               200.0 |
| Real estate & proptech                   |          3/5 | 0.667 | 0.767 | 0.753 | 0.707 | 0.563 |               166.0 |
| Construction & infrastructure            |          3/5 | 0.500 | 0.433 | 0.330 | 0.303 | 0.223 |               117.0 |
| Logistics & supply chain                 |          3/5 | 0.500 | 0.750 | 0.767 | 0.747 | 0.726 |               200.0 |
| Transportation & mobility                |          3/5 | 0.167 | 0.650 | 0.707 | 0.640 | 0.533 |               200.0 |
| Retail & e-commerce                      |          3/5 | 0.500 | 0.633 | 0.603 | 0.590 | 0.520 |               200.0 |
| Consumer goods & brands                  |          3/5 | 0.833 | 0.533 | 0.260 | 0.140 | 0.070 |                28.7 |
| Food, agriculture & agtech               |          3/5 | 0.667 | 0.350 | 0.313 | 0.300 | 0.297 |                69.0 |
| Media & entertainment                    |          3/5 | 0.833 | 0.567 | 0.483 | 0.408 | 0.342 |               151.3 |
| Gaming                                   |          3/5 | 0.833 | 0.800 | 0.653 | 0.648 | 0.537 |               183.3 |
| Advertising & marketing technology       |          3/5 | 0.833 | 0.767 | 0.720 | 0.707 | 0.661 |               200.0 |
| Education & edtech                       |          3/5 | 0.667 | 0.717 | 0.650 | 0.603 | 0.456 |               108.7 |
| Legal & legal tech                       |          3/5 | 1.000 | 0.767 | 0.827 | 0.757 | 0.559 |               200.0 |
| Consulting & professional services       |          3/5 | 0.500 | 0.683 | 0.630 | 0.540 | 0.497 |               200.0 |
| Telecommunications                       |          3/5 | 0.167 | 0.583 | 0.553 | 0.477 | 0.346 |               159.0 |
| Government & public sector               |          3/5 | 0.833 | 0.683 | 0.710 | 0.677 | 0.605 |               177.3 |
| Nonprofits & philanthropy                |          3/5 | 0.667 | 0.750 | 0.643 | 0.633 | 0.563 |               179.7 |
| Hospitality & travel                     |          3/5 | 0.833 | 0.550 | 0.163 | 0.083 | 0.042 |                77.7 |
| Founders & cofounders                    |          3/5 | 0.667 | 0.650 | 0.677 | 0.700 | 0.670 |               200.0 |
| Early startup hires & founding engineers |          3/5 | 0.667 | 0.700 | 0.690 | 0.615 | 0.593 |               200.0 |
| Executives & leadership                  |          3/5 | 0.667 | 0.583 | 0.710 | 0.715 | 0.655 |               200.0 |
| Product management & design              |          3/5 | 1.000 | 0.750 | 0.747 | 0.737 | 0.696 |               200.0 |
| Sales, marketing & customer success      |          3/5 | 0.667 | 0.850 | 0.800 | 0.712 | 0.637 |               157.3 |
| Operations, strategy & chiefs of staff   |          3/5 | 0.833 | 0.667 | 0.510 | 0.470 | 0.455 |               200.0 |

### Metaview (source)

Source: `data/runs/hard-v1-metaview-source-20261015/summary-hard.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100 | p@200 | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----: | ----: | ------------------: |
| Software engineering                     |          5/5 | 0.800 | 0.900 | 0.902 | 0.769 | 0.810 |               196.8 |
| AI & machine learning                    |          5/5 | 0.700 | 0.700 | 0.682 | 0.517 | 0.487 |               178.4 |
| AI infrastructure                        |          5/5 | 0.300 | 0.470 | 0.396 | 0.304 | 0.259 |               122.8 |
| Data                                     |          5/5 | 0.800 | 0.650 | 0.674 | 0.606 | 0.604 |               189.8 |
| Cybersecurity                            |          5/5 | 0.500 | 0.580 | 0.532 | 0.453 | 0.385 |               128.8 |
| Cloud & developer tools                  |          5/5 | 0.600 | 0.730 | 0.690 | 0.612 | 0.512 |               149.8 |
| Enterprise software / SaaS               |          5/5 | 0.800 | 0.790 | 0.774 | 0.680 | 0.705 |               191.0 |
| Consumer technology                      |          5/5 | 0.900 | 0.780 | 0.826 | 0.717 | 0.712 |               184.6 |
| Hard tech / deep tech                    |          5/5 | 0.500 | 0.520 | 0.368 | 0.253 | 0.194 |                61.2 |
| Robotics & automation                    |          5/5 | 0.600 | 0.560 | 0.546 | 0.499 | 0.459 |               160.6 |
| Semiconductors & chip design             |          5/5 | 0.600 | 0.570 | 0.564 | 0.471 | 0.374 |               111.4 |
| Hardware & electronics                   |          5/5 | 0.500 | 0.550 | 0.530 | 0.397 | 0.343 |               129.4 |
| Quantum computing                        |          5/5 | 0.700 | 0.570 | 0.516 | 0.467 | 0.384 |               112.6 |
| Aerospace & space                        |          5/5 | 0.600 | 0.580 | 0.618 | 0.546 | 0.445 |               152.6 |
| Defense & national security              |          5/5 | 0.500 | 0.490 | 0.388 | 0.285 | 0.267 |                89.6 |
| Drones & autonomous systems              |          5/5 | 0.200 | 0.410 | 0.448 | 0.372 | 0.332 |               150.0 |
| Automotive & electric vehicles           |          5/5 | 0.600 | 0.570 | 0.384 | 0.295 | 0.263 |                88.4 |
| Advanced manufacturing                   |          5/5 | 0.500 | 0.530 | 0.402 | 0.331 | 0.200 |                78.2 |
| Energy & utilities                       |          5/5 | 0.800 | 0.630 | 0.480 | 0.413 | 0.310 |                89.4 |
| Nuclear & fusion                         |          5/5 | 0.600 | 0.590 | 0.368 | 0.249 | 0.185 |                56.4 |
| Climate tech & sustainability            |          5/5 | 0.500 | 0.680 | 0.616 | 0.474 | 0.413 |               124.2 |
| Battery technology & energy storage      |          5/5 | 0.500 | 0.690 | 0.554 | 0.482 | 0.428 |               117.6 |
| Biotech & life sciences                  |          5/5 | 0.400 | 0.710 | 0.536 | 0.447 | 0.416 |               117.0 |
| Pharmaceuticals                          |          5/5 | 0.800 | 0.790 | 0.692 | 0.490 | 0.310 |                79.2 |
| Medical devices                          |          5/5 | 0.800 | 0.590 | 0.468 | 0.391 | 0.239 |                80.6 |
| Healthcare & digital health              |          5/5 | 0.800 | 0.850 | 0.870 | 0.731 | 0.775 |               195.4 |
| Finance & banking                        |          5/5 | 0.600 | 0.800 | 0.756 | 0.717 | 0.604 |               165.8 |
| Investment banking                       |          5/5 | 0.700 | 0.600 | 0.468 | 0.293 | 0.326 |                84.4 |
| Private equity                           |          5/5 | 0.600 | 0.690 | 0.724 | 0.639 | 0.612 |               186.8 |
| Venture capital                          |          5/5 | 0.600 | 0.580 | 0.482 | 0.429 | 0.355 |               124.8 |
| Hedge funds & quantitative trading       |          5/5 | 0.700 | 0.660 | 0.590 | 0.454 | 0.425 |               131.4 |
| Asset & wealth management                |          5/5 | 0.800 | 0.710 | 0.692 | 0.573 | 0.528 |               166.6 |
| Fintech & payments                       |          5/5 | 0.600 | 0.680 | 0.500 | 0.357 | 0.367 |               119.8 |
| Insurance & insurtech                    |          5/5 | 0.600 | 0.790 | 0.734 | 0.559 | 0.527 |               160.8 |
| Crypto & blockchain                      |          5/5 | 0.700 | 0.540 | 0.454 | 0.372 | 0.308 |               121.4 |
| Real estate & proptech                   |          5/5 | 0.700 | 0.830 | 0.810 | 0.693 | 0.710 |               196.4 |
| Construction & infrastructure            |          5/5 | 0.700 | 0.550 | 0.378 | 0.276 | 0.204 |                64.8 |
| Logistics & supply chain                 |          5/5 | 0.700 | 0.780 | 0.720 | 0.587 | 0.513 |               127.6 |
| Transportation & mobility                |          5/5 | 0.700 | 0.730 | 0.598 | 0.516 | 0.443 |               126.8 |
| Retail & e-commerce                      |          5/5 | 0.900 | 0.840 | 0.796 | 0.674 | 0.513 |               147.6 |
| Consumer goods & brands                  |          5/5 | 0.700 | 0.710 | 0.518 | 0.471 | 0.381 |               106.6 |
| Food, agriculture & agtech               |          5/5 | 0.700 | 0.690 | 0.560 | 0.444 | 0.334 |               109.6 |
| Media & entertainment                    |          5/5 | 0.800 | 0.730 | 0.598 | 0.370 | 0.346 |               134.0 |
| Gaming                                   |          5/5 | 0.700 | 0.770 | 0.762 | 0.743 | 0.692 |               184.4 |
| Advertising & marketing technology       |          5/5 | 0.700 | 0.730 | 0.782 | 0.705 | 0.588 |               154.8 |
| Education & edtech                       |          5/5 | 0.700 | 0.720 | 0.744 | 0.589 | 0.613 |               194.8 |
| Legal & legal tech                       |          5/5 | 0.700 | 0.760 | 0.686 | 0.624 | 0.570 |               174.2 |
| Consulting & professional services       |          5/5 | 0.800 | 0.790 | 0.754 | 0.628 | 0.567 |               176.8 |
| Telecommunications                       |          5/5 | 0.600 | 0.640 | 0.560 | 0.492 | 0.452 |               157.2 |
| Government & public sector               |          5/5 | 0.700 | 0.750 | 0.768 | 0.715 | 0.627 |               182.4 |
| Nonprofits & philanthropy                |          5/5 | 1.000 | 0.840 | 0.690 | 0.618 | 0.557 |               152.8 |
| Hospitality & travel                     |          5/5 | 0.600 | 0.710 | 0.656 | 0.533 | 0.457 |               129.4 |
| Founders & cofounders                    |          5/5 | 0.700 | 0.820 | 0.824 | 0.688 | 0.574 |               149.6 |
| Early startup hires & founding engineers |          5/5 | 0.800 | 0.740 | 0.734 | 0.685 | 0.661 |               197.4 |
| Executives & leadership                  |          5/5 | 0.800 | 0.650 | 0.596 | 0.521 | 0.479 |               156.0 |
| Product management & design              |          5/5 | 0.800 | 0.660 | 0.638 | 0.578 | 0.581 |               191.8 |
| Sales, marketing & customer success      |          5/5 | 0.900 | 0.850 | 0.846 | 0.695 | 0.622 |               160.8 |
| Operations, strategy & chiefs of staff   |          5/5 | 0.500 | 0.640 | 0.540 | 0.504 | 0.474 |               154.8 |

### Exa (auto)

Source: `data/runs/hard-v1-exa/summary.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100 | p@200             | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----: | ----------------: | ------------------: |
| Software engineering                     |          5/5 | 0.500 | 0.370 | 0.342 | 0.288 | Cannot return 200 |               100.0 |
| AI & machine learning                    |          5/5 | 0.700 | 0.370 | 0.346 | 0.306 | Cannot return 200 |               100.0 |
| AI infrastructure                        |          5/5 | 0.200 | 0.220 | 0.218 | 0.187 | Cannot return 200 |               100.0 |
| Data                                     |          5/5 | 0.500 | 0.430 | 0.418 | 0.351 | Cannot return 200 |               100.0 |
| Cybersecurity                            |          5/5 | 0.400 | 0.270 | 0.226 | 0.167 | Cannot return 200 |               100.0 |
| Cloud & developer tools                  |          5/5 | 0.200 | 0.200 | 0.210 | 0.187 | Cannot return 200 |               100.0 |
| Enterprise software / SaaS               |          5/5 | 0.700 | 0.540 | 0.592 | 0.520 | Cannot return 200 |               100.0 |
| Consumer technology                      |          5/5 | 0.600 | 0.560 | 0.532 | 0.483 | Cannot return 200 |                99.6 |
| Hard tech / deep tech                    |          5/5 | 0.300 | 0.230 | 0.168 | 0.120 | Cannot return 200 |               100.0 |
| Robotics & automation                    |          5/5 | 0.300 | 0.310 | 0.282 | 0.206 | Cannot return 200 |               100.0 |
| Semiconductors & chip design             |          5/5 | 0.400 | 0.330 | 0.240 | 0.162 | Cannot return 200 |               100.0 |
| Hardware & electronics                   |          5/5 | 0.300 | 0.330 | 0.250 | 0.222 | Cannot return 200 |               100.0 |
| Quantum computing                        |          5/5 | 0.300 | 0.280 | 0.284 | 0.246 | Cannot return 200 |               100.0 |
| Aerospace & space                        |          5/5 | 0.700 | 0.450 | 0.398 | 0.322 | Cannot return 200 |               100.0 |
| Defense & national security              |          5/5 | 0.100 | 0.310 | 0.288 | 0.258 | Cannot return 200 |               100.0 |
| Drones & autonomous systems              |          5/5 | 0.100 | 0.100 | 0.084 | 0.081 | Cannot return 200 |               100.0 |
| Automotive & electric vehicles           |          5/5 | 0.500 | 0.340 | 0.294 | 0.276 | Cannot return 200 |               100.0 |
| Advanced manufacturing                   |          5/5 | 0.200 | 0.090 | 0.094 | 0.071 | Cannot return 200 |               100.0 |
| Energy & utilities                       |          5/5 | 0.500 | 0.360 | 0.300 | 0.247 | Cannot return 200 |               100.0 |
| Nuclear & fusion                         |          5/5 | 0.300 | 0.120 | 0.072 | 0.051 | Cannot return 200 |                99.8 |
| Climate tech & sustainability            |          5/5 | 0.400 | 0.390 | 0.374 | 0.309 | Cannot return 200 |                99.8 |
| Battery technology & energy storage      |          5/5 | 0.500 | 0.340 | 0.320 | 0.248 | Cannot return 200 |               100.0 |
| Biotech & life sciences                  |          5/5 | 0.500 | 0.290 | 0.226 | 0.167 | Cannot return 200 |               100.0 |
| Pharmaceuticals                          |          5/5 | 0.400 | 0.450 | 0.368 | 0.274 | Cannot return 200 |               100.0 |
| Medical devices                          |          5/5 | 0.300 | 0.230 | 0.214 | 0.174 | Cannot return 200 |               100.0 |
| Healthcare & digital health              |          5/5 | 0.900 | 0.720 | 0.704 | 0.641 | Cannot return 200 |               100.0 |
| Finance & banking                        |          5/5 | 0.800 | 0.750 | 0.648 | 0.575 | Cannot return 200 |                99.8 |
| Investment banking                       |          5/5 | 0.400 | 0.340 | 0.340 | 0.313 | Cannot return 200 |               100.0 |
| Private equity                           |          5/5 | 0.600 | 0.410 | 0.344 | 0.305 | Cannot return 200 |               100.0 |
| Venture capital                          |          5/5 | 0.000 | 0.200 | 0.222 | 0.211 | Cannot return 200 |               100.0 |
| Hedge funds & quantitative trading       |          5/5 | 0.400 | 0.410 | 0.360 | 0.301 | Cannot return 200 |               100.0 |
| Asset & wealth management                |          5/5 | 0.500 | 0.550 | 0.504 | 0.436 | Cannot return 200 |                99.8 |
| Fintech & payments                       |          5/5 | 0.400 | 0.390 | 0.414 | 0.341 | Cannot return 200 |               100.0 |
| Insurance & insurtech                    |          5/5 | 0.700 | 0.630 | 0.590 | 0.518 | Cannot return 200 |               100.0 |
| Crypto & blockchain                      |          5/5 | 0.300 | 0.300 | 0.258 | 0.232 | Cannot return 200 |               100.0 |
| Real estate & proptech                   |          5/5 | 0.500 | 0.450 | 0.458 | 0.426 | Cannot return 200 |               100.0 |
| Construction & infrastructure            |          5/5 | 0.200 | 0.180 | 0.188 | 0.164 | Cannot return 200 |                99.8 |
| Logistics & supply chain                 |          5/5 | 0.300 | 0.340 | 0.278 | 0.241 | Cannot return 200 |                99.8 |
| Transportation & mobility                |          5/5 | 0.500 | 0.430 | 0.424 | 0.371 | Cannot return 200 |               100.0 |
| Retail & e-commerce                      |          5/5 | 0.300 | 0.340 | 0.366 | 0.328 | Cannot return 200 |               100.0 |
| Consumer goods & brands                  |          5/5 | 0.300 | 0.340 | 0.300 | 0.237 | Cannot return 200 |               100.0 |
| Food, agriculture & agtech               |          5/5 | 0.100 | 0.260 | 0.246 | 0.202 | Cannot return 200 |               100.0 |
| Media & entertainment                    |          5/5 | 0.300 | 0.580 | 0.444 | 0.365 | Cannot return 200 |               100.0 |
| Gaming                                   |          5/5 | 0.500 | 0.520 | 0.552 | 0.509 | Cannot return 200 |               100.0 |
| Advertising & marketing technology       |          5/5 | 0.400 | 0.460 | 0.456 | 0.433 | Cannot return 200 |               100.0 |
| Education & edtech                       |          5/5 | 0.700 | 0.610 | 0.548 | 0.508 | Cannot return 200 |               100.0 |
| Legal & legal tech                       |          5/5 | 0.500 | 0.520 | 0.438 | 0.358 | Cannot return 200 |               100.0 |
| Consulting & professional services       |          5/5 | 0.300 | 0.330 | 0.366 | 0.345 | Cannot return 200 |                99.8 |
| Telecommunications                       |          5/5 | 0.500 | 0.230 | 0.232 | 0.192 | Cannot return 200 |                99.8 |
| Government & public sector               |          5/5 | 0.500 | 0.480 | 0.400 | 0.347 | Cannot return 200 |                99.8 |
| Nonprofits & philanthropy                |          5/5 | 0.400 | 0.530 | 0.528 | 0.502 | Cannot return 200 |                99.8 |
| Hospitality & travel                     |          5/5 | 0.600 | 0.420 | 0.356 | 0.301 | Cannot return 200 |               100.0 |
| Founders & cofounders                    |          5/5 | 0.700 | 0.620 | 0.652 | 0.613 | Cannot return 200 |               100.0 |
| Early startup hires & founding engineers |          5/5 | 0.400 | 0.350 | 0.324 | 0.293 | Cannot return 200 |               100.0 |
| Executives & leadership                  |          5/5 | 0.500 | 0.340 | 0.300 | 0.241 | Cannot return 200 |               100.0 |
| Product management & design              |          5/5 | 0.700 | 0.460 | 0.460 | 0.384 | Cannot return 200 |               100.0 |
| Sales, marketing & customer success      |          5/5 | 0.700 | 0.640 | 0.592 | 0.540 | Cannot return 200 |               100.0 |
| Operations, strategy & chiefs of staff   |          5/5 | 0.300 | 0.470 | 0.410 | 0.353 | Cannot return 200 |               100.0 |

### Parallel

Source: `data/runs/hard-v1-treg-parallel-20261015/summary-hard.json`.

| Industry / category                      | Roles scored | r@1   | p@10  | p@50  | p@100             | p@200             | Candidates returned |
| ---------------------------------------- | -----------: | ----: | ----: | ----: | ----------------: | ----------------: | ------------------: |
| Software engineering                     |          5/5 | 0.300 | 0.280 | 0.220 | Cannot return 100 | Cannot return 200 |                40.8 |
| AI & machine learning                    |          5/5 | 0.500 | 0.440 | 0.338 | Cannot return 100 | Cannot return 200 |                77.4 |
| AI infrastructure                        |          5/5 | 0.300 | 0.130 | 0.096 | Cannot return 100 | Cannot return 200 |                56.8 |
| Data                                     |          5/5 | 0.100 | 0.180 | 0.122 | Cannot return 100 | Cannot return 200 |                49.0 |
| Cybersecurity                            |          5/5 | 0.300 | 0.150 | 0.074 | Cannot return 100 | Cannot return 200 |                42.8 |
| Cloud & developer tools                  |          5/5 | 0.300 | 0.180 | 0.114 | Cannot return 100 | Cannot return 200 |                40.8 |
| Enterprise software / SaaS               |          5/5 | 0.400 | 0.200 | 0.152 | Cannot return 100 | Cannot return 200 |                55.0 |
| Consumer technology                      |          5/5 | 0.200 | 0.390 | 0.230 | Cannot return 100 | Cannot return 200 |                44.4 |
| Hard tech / deep tech                    |          5/5 | 0.400 | 0.190 | 0.084 | Cannot return 100 | Cannot return 200 |                26.2 |
| Robotics & automation                    |          5/5 | 0.200 | 0.150 | 0.082 | Cannot return 100 | Cannot return 200 |                34.8 |
| Semiconductors & chip design             |          5/5 | 0.100 | 0.200 | 0.206 | Cannot return 100 | Cannot return 200 |                86.4 |
| Hardware & electronics                   |          5/5 | 0.200 | 0.140 | 0.056 | Cannot return 100 | Cannot return 200 |                39.2 |
| Quantum computing                        |          5/5 | 0.400 | 0.200 | 0.130 | Cannot return 100 | Cannot return 200 |                42.6 |
| Aerospace & space                        |          5/5 | 0.200 | 0.220 | 0.190 | Cannot return 100 | Cannot return 200 |                74.8 |
| Defense & national security              |          5/5 | 0.200 | 0.140 | 0.096 | Cannot return 100 | Cannot return 200 |                56.8 |
| Drones & autonomous systems              |          5/5 | 0.400 | 0.180 | 0.090 | Cannot return 100 | Cannot return 200 |                39.6 |
| Automotive & electric vehicles           |          5/5 | 0.100 | 0.140 | 0.074 | Cannot return 100 | Cannot return 200 |                47.6 |
| Advanced manufacturing                   |          5/5 | 0.100 | 0.220 | 0.126 | Cannot return 100 | Cannot return 200 |                46.6 |
| Energy & utilities                       |          5/5 | 0.200 | 0.130 | 0.034 | Cannot return 100 | Cannot return 200 |                18.2 |
| Nuclear & fusion                         |          5/5 | 0.300 | 0.160 | 0.094 | Cannot return 100 | Cannot return 200 |                36.6 |
| Climate tech & sustainability            |          5/5 | 0.500 | 0.190 | 0.126 | Cannot return 100 | Cannot return 200 |                30.2 |
| Battery technology & energy storage      |          5/5 | 0.400 | 0.350 | 0.200 | Cannot return 100 | Cannot return 200 |                52.8 |
| Biotech & life sciences                  |          5/5 | 0.000 | 0.250 | 0.242 | Cannot return 100 | Cannot return 200 |                58.2 |
| Pharmaceuticals                          |          5/5 | 0.200 | 0.170 | 0.200 | Cannot return 100 | Cannot return 200 |                71.4 |
| Medical devices                          |          5/5 | 0.500 | 0.210 | 0.110 | Cannot return 100 | Cannot return 200 |                62.8 |
| Healthcare & digital health              |          5/5 | 0.600 | 0.590 | 0.494 | Cannot return 100 | Cannot return 200 |                61.0 |
| Finance & banking                        |          5/5 | 0.100 | 0.170 | 0.144 | Cannot return 100 | Cannot return 200 |                77.2 |
| Investment banking                       |          5/5 | 0.400 | 0.230 | 0.184 | Cannot return 100 | Cannot return 200 |                64.4 |
| Private equity                           |          5/5 | 0.200 | 0.230 | 0.152 | Cannot return 100 | Cannot return 200 |                52.6 |
| Venture capital                          |          5/5 | 0.000 | 0.080 | 0.090 | Cannot return 100 | Cannot return 200 |                53.4 |
| Hedge funds & quantitative trading       |          5/5 | 0.100 | 0.250 | 0.150 | Cannot return 100 | Cannot return 200 |                38.0 |
| Asset & wealth management                |          5/5 | 0.100 | 0.290 | 0.136 | Cannot return 100 | Cannot return 200 |                36.6 |
| Fintech & payments                       |          5/5 | 0.300 | 0.230 | 0.178 | Cannot return 100 | Cannot return 200 |                51.0 |
| Insurance & insurtech                    |          5/5 | 0.100 | 0.180 | 0.150 | Cannot return 100 | Cannot return 200 |                53.0 |
| Crypto & blockchain                      |          5/5 | 0.100 | 0.180 | 0.100 | Cannot return 100 | Cannot return 200 |                45.2 |
| Real estate & proptech                   |          5/5 | 0.300 | 0.300 | 0.226 | Cannot return 100 | Cannot return 200 |                35.8 |
| Construction & infrastructure            |          5/5 | 0.200 | 0.150 | 0.104 | Cannot return 100 | Cannot return 200 |                59.2 |
| Logistics & supply chain                 |          5/5 | 0.200 | 0.210 | 0.140 | Cannot return 100 | Cannot return 200 |                61.8 |
| Transportation & mobility                |          5/5 | 0.200 | 0.190 | 0.116 | Cannot return 100 | Cannot return 200 |                29.8 |
| Retail & e-commerce                      |          5/5 | 0.200 | 0.170 | 0.130 | Cannot return 100 | Cannot return 200 |                54.8 |
| Consumer goods & brands                  |          5/5 | 0.500 | 0.240 | 0.164 | Cannot return 100 | Cannot return 200 |                46.6 |
| Food, agriculture & agtech               |          5/5 | 0.200 | 0.090 | 0.092 | Cannot return 100 | Cannot return 200 |                30.4 |
| Media & entertainment                    |          5/5 | 0.300 | 0.350 | 0.294 | Cannot return 100 | Cannot return 200 |                61.4 |
| Gaming                                   |          5/5 | 0.300 | 0.340 | 0.230 | Cannot return 100 | Cannot return 200 |                50.6 |
| Advertising & marketing technology       |          5/5 | 0.100 | 0.240 | 0.176 | Cannot return 100 | Cannot return 200 |                60.0 |
| Education & edtech                       |          5/5 | 0.300 | 0.300 | 0.260 | Cannot return 100 | Cannot return 200 |                49.0 |
| Legal & legal tech                       |          5/5 | 0.200 | 0.240 | 0.154 | Cannot return 100 | Cannot return 200 |                52.4 |
| Consulting & professional services       |          5/5 | 0.600 | 0.440 | 0.256 | Cannot return 100 | Cannot return 200 |                43.0 |
| Telecommunications                       |          5/5 | 0.100 | 0.080 | 0.086 | Cannot return 100 | Cannot return 200 |                55.6 |
| Government & public sector               |          5/5 | 0.200 | 0.230 | 0.132 | Cannot return 100 | Cannot return 200 |                40.0 |
| Nonprofits & philanthropy                |          5/5 | 0.400 | 0.280 | 0.226 | Cannot return 100 | Cannot return 200 |                42.0 |
| Hospitality & travel                     |          5/5 | 0.200 | 0.310 | 0.190 | Cannot return 100 | Cannot return 200 |                34.2 |
| Founders & cofounders                    |          5/5 | 0.600 | 0.400 | 0.204 | Cannot return 100 | Cannot return 200 |                33.8 |
| Early startup hires & founding engineers |          5/5 | 0.300 | 0.250 | 0.168 | Cannot return 100 | Cannot return 200 |                66.4 |
| Executives & leadership                  |          5/5 | 0.200 | 0.200 | 0.120 | Cannot return 100 | Cannot return 200 |                38.2 |
| Product management & design              |          5/5 | 0.200 | 0.180 | 0.182 | Cannot return 100 | Cannot return 200 |                77.4 |
| Sales, marketing & customer success      |          5/5 | 0.400 | 0.410 | 0.256 | Cannot return 100 | Cannot return 200 |                70.8 |
| Operations, strategy & chiefs of staff   |          5/5 | 0.000 | 0.150 | 0.108 | Cannot return 100 | Cannot return 200 |                53.8 |
