# Morning Discovery — 2026-12-07

Daily edition. Reporting window: 2026-12-06 06:58 through 2026-12-07 06:58 Australia/Melbourne (AEDT, UTC+11); 2026-12-05 19:58 through 2026-12-06 19:58 UTC. Retrieval: 2026-12-07 Melbourne. Popularity figures are discovery snapshots, not final totals or measures of factual reliability. Four substantive stories, 1,457 spoken words; a shorter edition was chosen rather than padding the briefing.

## Selected stories

### 1. Science Fiction for People Who Hate Science Fiction

- [Original essay, James Wallace Harris](https://classicsofsciencefiction.com/2026/12/05/science-fiction-for-people-who-hate-science-fiction/), published December 5; page updated December 6.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50777858): 242 comments, 140 points; submitted December 5 at 21:10 UTC, within the window.
- Primary essay and actual thread inspected. Reported as literary criticism, not measured reader preferences. Community objections about Le Guin, genre boundaries and dated futures come from inspected comments; hosts' interpretations and illustrative kitchen analogy are expressly their own.

### 2. Tencent HyMath / HYM140 research artifacts

- [Linked Tencent research article](https://hy.tencent.ai/research/hymath?langVersion=en): direct HTML returned only a JavaScript shell; quantitative reporting was checked against the official released repository instead.
- [Official HYM140 results README](https://github.com/Tencent-Hunyuan/Hyra-results/blob/main/AI4Science/Results%20of%20benchmark%20HYM140/README.md).
- [Official HyProver README and workflow](https://github.com/Tencent-Hunyuan/Hyra-results/blob/main/AI4Science/hyprover/README.md).
- [Official dated release notes](https://github.com/Tencent-Hunyuan/Hyra-results/blob/main/docs/NEWS.md): benchmark collection dated December 1; HyProver entry dated November 26. Older research gaining significant discussion in the window, not a newly released study today.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50784883): 217 comments, 570 points; submitted December 6 at 16:04 UTC. Actual thread inspected.
- Counts are Tencent's released collection, not an independent correctness finding. Avoid claiming all 65 folders are independently proved solutions, making single-attempt success claims from eight-run records, or equating LLM review with formal verification. Community praise and evaluation concerns are attributed as opinions; no cross-model ranking adopted. Primary files retrieved directly from the repository's raw URLs.

### 3. LLM UI Smells & How to Avoid Them

- [Original gist](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb).
- [GitHub metadata and complete content](https://api.github.com/gists/bb865b2799d3f86d55fde62d7911afbb): created October 18, updated December 6, 2026. Metadata includes activity; update time alone does not establish which prose changed. Covered as an older critique receiving fresh discussion.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50783703): 193 comments, 434 points; submitted December 6 at 13:36 UTC. Primary text and actual thread inspected.
- Author's explanations of model behaviour are hypotheses, not experimental evidence. Human design precedents and concern about another uniform style are inspected community arguments. Uploader example and contextual privacy qualification are original host analysis rather than claims from the gist.

### 4. Gaia unveils two-billion-star map of our galaxy and beyond

- [ESA announcement](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond), published December 2, 2026; announcement body and methodological explanations inspected.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50780204): 107 comments, 304 points; submitted December 6 at 02:14 UTC. Actual discussion inspected.
- Older scientific release drawing new attention inside the window; date stated aloud. Quantities are attributed to ESA. Exoplanet candidates are distinguished from confirmed planets. Dataset access, reconstructed galactic views and planet detection questions come from inspected comments. Microphone analogy and explanation of the value of subsequent analysis are hosts' interpretation.

## Configured discovery inputs and limitations

- [Hacker News front page](https://news.ycombinator.com/) inspected. Window search of [HN Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=story) returned 37 stories above 40 points, ranked primarily by comments and secondarily points. This threshold and submission-time filter can miss low-point or older submissions receiving new comments; it is not an exhaustive measurement of discussion activity. Selected thread bodies retrieved through the item API.
- [Hugging Face Daily Papers](https://huggingface.co/papers) redirected to the December 4 listing; [weekly W49](https://huggingface.co/papers/week/2026-W49) covered November 29–December 5. Both inspected. Prominent themes remained iterative/recurrent computation, grounded video reasoning and world models, already explained in earlier editions. No independently timed fresh attention change established from these stale snapshots; no older ranking presented as today's research event. The mathematical research story was discovered through HN and verified in its official artifacts.
- [Reddit Popular](https://www.reddit.com/r/popular/) inspected as the sole Reddit discovery feed. Available snapshot was approximately two days old and lacked dependable current voting/timing evidence; no candidate elevated to a current verified trend. No subreddit substituted.
- [Last Week in AI podcast](https://lastweekin.ai/s/podcast) returned a subscription landing page; direct feed access returned HTTP 403. No new episode verified in the reporting window; none represented as fresh.
- Primary publisher/research sources checked for selected candidates. No consequential additional in-window development independently verified that warranted displacing these discussions.

## Archive and selection audit

Fetched origin/main before selection. Archive revision: `3812d227a291cb0305c36f0aab5c48f9d0b93120`. All 54 tracked dated script/source files across 27 published editions read into a coverage index, then searched for candidate subjects and identifying URLs. No previous coverage found for the four selected discoveries. This is not a guarantee against semantic matches missed by text search.

Skipped repeats and unqualified candidates:

- Local-model sufficiency discussion (345 comments) could not be read past publisher access failure and risked repeating the [December 6 open-model utility comparison](https://github.com/francesliang/ai-morning-discovery/tree/main/2026-12-06); no verified new development adopted.
- Anthropic ideals critique (273 comments) not promoted without a verified material development beyond prior criticism.
- Cryptographic rumours (156 comments), related elliptic-curve speculation, and sensational unverified hardware/security headlines not treated as established events.
- OpenSSH composite-signature implementation (121 comments) verified in commit `fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94`, but committer timestamp December 5 at 09:43 UTC is before this daily window. Excluded; not described as a new release or enabled default.
- Time to Ground, PuzzleMix Escape, Recurloop and Seoul World 2 repeat previously explained research; no material new result established. Prior [December 5](https://github.com/francesliang/ai-morning-discovery/tree/main/2026-12-05) and [December 6](https://github.com/francesliang/ai-morning-discovery/tree/main/2026-12-06) coverage inspected as part of the full archive.

## Production plan

Script speaker labels map Maya/Speaker1 to Callirrhoe and Jax/Speaker2 to Puck. Sources remain outside spoken dialogue. Research facts, community views, limitations and host interpretations distinguished. Generate with bundled Gemini TTS, existing project/model, then measure and decode final audio before updating RSS and publishing. Any completed checks are recorded below; this plan itself does not assert audio success.

## Audio and publication checks

Completed the validated speech sections using the existing Gemini model/project configuration. Intro music mixed with the configured five-second lead-in and fade. Final AAC/M4A is 4,398,411 bytes, measured at 533.014792 seconds (00:08:53); below the 900-second maximum. Whole-file PCM decode succeeded; seven three-second samples spanning intro, early dialogue, middle and ending were inspected for signal and clipping. No full listening or speech-transcription review performed; speaker configuration was checked, but audible voice/content fidelity was not independently established.

Feed parsed successfully; new episode appears once with unique date GUID, audio/mp4 MIME type and actual enclosure size/duration. Historical items and channel metadata preserved. Only script.md, sources.md, podcast.m4a and root feed.xml are intended for staging; source music, credentials and caches are excluded.
