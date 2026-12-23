# Changelog

## 1.1.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install social-media-ad-research --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `social-media-ad-research@imzlab-social-research` keeps working and updating. To switch, first run `claude plugin marketplace remove imzlab-social-research`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- The skills, the agent and the manifests now name FuelMyAgent as the publisher everywhere.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.

## 1.1.1 (2026-12-17)

- The repository moved to the FuelMyAgent organization: https://github.com/FuelMyAgent/social-media-ad-research. GitHub redirects the old afzalbuilds address, so existing installs and clones keep working. The install commands in the README now use `FuelMyAgent/social-media-ad-research`. The marketplace name is unchanged, so the install id is still `social-media-ad-research@imzlab-social-research`.
- The author and contact in every manifest are now FuelMyAgent, info@fuelmyagent.com and https://fuelmyagent.com, and the privacy, terms and support links point to fuelmyagent.com.

## 1.1.0 (2026-12-11)

- Added three sources: LinkedIn company page posts (`linkedin-company-posts-scraper`), Google News headlines (`google-news-scraper`) and link-in-bio pages on Linktree, Beacons, Komi and eight more (`bio-link-scraper`).
- Competitor ad research can add a brand's LinkedIn posts and press coverage next to its ads on request, and the `competitor-intel-reporter` agent includes both in its report unless told "ads only".
- Checked every Actor's inputs, limits and prices against its live Apify listing. Corrected the per-run limits for YouTube (500 video links, 100 channels), transcripts (500 videos), Reddit comments (20 post links), LinkedIn ad links (100) and Google search terms (200), and the Reddit sort and timeframe options.
- If the plugin was connected before this version, disconnect and reconnect the `social-research` server once so the new tools appear.

## 1.0.0 (2026-11-25)

- First release: Meta, TikTok, LinkedIn and Google ad libraries, YouTube videos, channels and transcripts, Instagram trending Reels, Threads and Reddit, with four skills, three commands and the `competitor-intel-reporter` agent.
