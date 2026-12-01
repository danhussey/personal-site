# Portfolio review — 8 September 2026

Reviewed the 60 repositories returned for the connected GitHub account, local project directories and registered projects, the public GitHub portfolio, and the live Bear archive. This was a portfolio/content review, not a code-quality or scientific reproduction audit of every repository.

## Editorial decisions

Lead with five research projects: compound prioritisation, endpoint spaces, glioma recurrence, ACT, and Raman spectral triage. Give Senvaro, Fact Checker, and the Oncology Drug Deployability Score their own app entries. Retain six compact entries for earlier work and evaluation tools, plus a link to all public repositories.

Related repositories are grouped. Older app versions, coursework, utilities, third-party forks, and local prototypes without a public demonstration are not given equivalent prominence. Private repositories remain private; the oncology beta and Senvaro link to their public apps.

## Sources and corrections

| Item | Decision and evidence |
| --- | --- |
| Compound prioritisation | Lead with the August [91-task MD release](https://github.com/danhussey/md-compound-prioritisation). Its [paired comparisons](https://github.com/danhussey/md-compound-prioritisation/blob/main/results/paired_bootstrap.csv) still favour linear SVR over the best repaired LLM. Link the older [framework](https://github.com/danhussey/constrained-compound-prioritisation) separately. Do not carry forward the old 50-card numbers from the GitHub profile. |
| Endpoint spaces | Summarise the [controlled GPT-2/Qwen pilot](https://github.com/danhussey/endpoint-spaces/blob/main/docs/is-j-space-special.md), preserving its limited scope. |
| Glioma recurrence | Use the [current README](https://github.com/danhussey/brain-cancer-recurrence) and link the public real-case QC output. Preserve the negative held-out finding; do not imply clinical validation. |
| ACT | The [README](https://github.com/danhussey/act_implementation) reports 18/20 Can and 17/20 vision-Lift successes for final checkpoints in small simulation pilots. |
| Raman | Describe the [spectral-screening workflow](https://github.com/danhussey/raman-feasability), not tissue detection or established biological activity. |
| Senvaro | The [live product](https://senvaro.com/) and current implementation support Australian-hosted processing. Remove the obsolete assertion that patient data never leave the practice. |
| SpecGuard | Describe [specification following](https://github.com/danhussey/specguard-chem) and [verifier/tool contracts](https://github.com/danhussey/specguard-agent). Remove the old NeurIPS submission line because its current status was not established by the reviewed sources. |
| Connectome work | The [remote README](https://github.com/danhussey/connectomic-demo) is newer than the local checkout. Describe the archival, site-aware analysis without conflating pooled and held-out-site results. |
| Writing | Match the three entries in the [live archive](https://danhussey.bearblog.dev/blog/), newest first. The previously featured ChatGPT keyboard-lag article returned a visible 404. Replace it with “Durable Advantages in the AI Era.” |
| Resume | The existing public PDF loads, but is dated May 2026. Label that date explicitly. This review did not rewrite or replace the resume, or publish a tailored local application document. |

## Verification

- All 30 distinct external HTTPS links returned HTTP 200, including the public PDF and project reports.
- Opened the blog archive and replacement article in a browser; confirmed the removed article's 404.
- Opened both added public apps; the oncology beta loaded its evidence-linked score and the Fact Checker landing screen loaded. No paid model calls or microphone recording were initiated.
- Inspected the local desktop and mobile layouts, navigation, and horizontal overflow.
- Changes are local to this website repository; no deployment or changes to GitHub profiles, other projects, or Bear content were performed.
