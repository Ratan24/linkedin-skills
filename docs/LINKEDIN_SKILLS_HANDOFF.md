# LinkedIn Skills handoff for the next agent

## Start here

This file preserves the review for agents working in this repository. The complete technical report follows these notes.

- **Source reviewed** — [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) at [690673a8f3a35af334ce5b816dce40d533bad9fe](https://github.com/sergebulaev/linkedin-skills/commit/690673a8f3a35af334ce5b816dce40d533bad9fe), tag v1.1.33. Check for changes since that revision before relying on individual findings.
- **Completed** — Reviewed the 12 skills and their shared code, tested the offline suite, ran targeted simulated calls, and checked public schema, cost and policy information. The reviewed checkout matched upstream main at the time of the review.
- **Scope** — The review covered the upstream release without changing its code. The plugin was not installed in a user account. No LinkedIn account was connected and no personal voice profile, Story Bank or writing rules were created.
- **Recommendation awaiting the user's decision** — Try drafting with writing samples and source material supplied by the user. The review did not authorize publication, scraping, outreach or account connections.
- **Future work if requested** — For a writing pilot, see “Suggested pilot” below. For engineering changes, prioritize approval enforcement, publishing status, identifier handling and accurate data coverage. The findings describe the reviewed version. No fixes have been applied.

## Keeping context portable

Keep the original review tied to its release. Record follow-up work in a dated section with the revision, checks run, and decisions confirmed by the user. Keep private writing examples, customer details, credentials and raw account data out of shared repository history. The plugin stores personal writing memory separately and excludes it from Git by default.

---

# LinkedIn Skills review

[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · [v1.1.33](https://github.com/sergebulaev/linkedin-skills/tree/v1.1.33) · [690673a](https://github.com/sergebulaev/linkedin-skills/commit/690673a8f3a35af334ce5b816dce40d533bad9fe) · MIT

**Recommendation — pilot the writing workflow in draft-only mode.** The most useful feature is the separation between what you know, how you write, and the edits you want repeated. You can use all three without connecting LinkedIn. Keep automatic engagement and audience collection disabled until you establish the permissions, costs, and review process for your use case.

## What you get

This is a plugin for Claude Code and Codex. An agent reads Markdown instructions and does the interviewing, writing, qualitative review, and audience classification. Python helpers handle data storage, text comparisons, identifiers, and optional API requests. The repository does not include a trained LinkedIn model, a continuously running monitor, a lead database, or a complete social media dashboard.

| Skill | What it does | How I would use it |
|---|---|---|
| [Interviewer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-interviewer/SKILL.md) | Asks 5–8 questions about one topic or builds a reusable Story Bank in a longer interview. | Start with one real decision. Record what happened, how it was measured and who may be named. |
| [Post Writer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-post-writer/SKILL.md) | Works from notes, a transcript or a partial draft. Offers 2–3 angles from 20 opening formulas. | Ask for the angles first. Use pair mode to preserve existing lines and mark only the parts that need work. |
| [Humanizer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-humanizer/SKILL.md) | Builds a voice profile, audits drafts, compares edits, proposes personal rules and runs a separate review. | Start with 3–6 past posts. Review the proposed style rules before using them. |
| [Content Planner](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-content-planner/SKILL.md) | Maps a week of topics to audiences, formats, timing and engagement goals. Includes a founder plan. | Keep the planning structure. Adjust the suggested 3–5 posts a week and 10–20 daily comments to your capacity. |
| [Repurposer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-repurposer/SKILL.md) | Adapts a blog, video transcript, newsletter or short post to a LinkedIn post. | Supply the original. Check that the shortened version keeps all qualifications and figures. |
| [Hook Extractor](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-hook-extractor/SKILL.md) | Classifies an opening and returns a reusable structure. | Study the structure. A popular post alone cannot establish which line drove its reach. |
| [Profile Optimizer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-profile-optimizer/SKILL.md) | Reviews nine profile components, including headline, About, Featured and Experience. | Use the rewrite and checklist. Treat the claimed conversion lift as unverified. |
| [Comment Drafter](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-comment-drafter/SKILL.md) | Suggests comments, reactions and optional reshares. | Paste the original and the relevant exchange. Check that any personal experience is yours. |
| [Reply Handler](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-reply-handler/SKILL.md) | Drafts one reply or a filtered batch and identifies the top-level parent of a nested reply. | Check the addressee as well as the text. The batch can omit comments on large posts. |
| [Thread Monitor](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-thread-monitor/SKILL.md) | Reviews recent comments, looks for author replies and prioritizes follow-ups. | Run on demand. A missing reply in a limited sample is inconclusive. |
| [Engager Analytics](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-engager-analytics/SKILL.md) | Groups a supplied or fetched audience by fit. Requires your ideal customer profile before labeling prospects or suggesting DM openers. | Use permitted data. Verify titles, company size and fit. A reaction alone says little about buying intent. |
| [Employee Advocacy](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-employee-advocacy/SKILL.md) | Provides a 14-day rollout, review guidelines and measurement templates. | Use as a team playbook. Each employee should control their examples, wording and participation. |

## Where the writing workflow earns its keep

1. **Separate facts from style.** The Story Bank holds decisions, evidence, turning points and naming restrictions. The Voice Profile describes how the author writes. The [precedence rules](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/precedence.md#the-order) give confidentiality and factual accuracy priority over formulas.
2. **Leave the judgment to the author.** When the source lacks an opinion the writer is told to leave a `[MY TAKE]` marker. Pair mode supports targeted requests such as `[EXPAND]` while preserving the author's lines. Resolving the marker before approval depends on the agent.
3. **Turn edits into inspectable rules.** The [memory folder](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/memory.md) stores proposed rules separately from approved ones. It also retains examples, hook choices and a history of changes. The newest 20 approved posts stay active by default. Older examples move to an archive. This is reuse of local files, without model training.
4. **Review against those rules.** The model identifies issues. [Python](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/judge.py#L139-L193) sets severity from the rubric and applies the default pass criterion of zero severe issues and at most five mild ones. After three unsuccessful rounds the draft returns to the author. In a temporary workspace I confirmed that “maybe” left a proposed rule inactive, “yes” activated it, and three repeated severe findings led to handoff.

**The limits are visible in small examples.** The [text checks](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/grounding.py) caught a changed quote about shipping on Monday versus Friday. A two-word quote, “Sales doubled,” escaped the check because the minimum is three words. Two ways of saying onboarding became twice as fast scored as different ideas because they shared no significant words. The source comparison also grouped a change from 12% growth to 92% as a retained sentence. That helper measures textual similarity. Verify each number, quote and causal claim separately.

**House style can take over.** The [default rules](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/voice-rules.md) recommend a double period for a pause, restrict vocabulary and favor 900–1,300 characters per post. The [ranking guidance](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/algorithm-heuristics.md) acknowledges that signal weights are unconfirmed. The [benchmark table](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/industry-benchmarks.md) gives precise numbers such as a save being worth five likes, without enough evidence to reproduce the calculation. Use your own approved examples and compare results with your own recent median.

## Publishing and data findings

| Priority | Evidence | Practical consequence |
|---|---|---|
| High | [Approval helper](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/approval.py#L1-L6) formats a card. [Publishing](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L272-L344) accepts a call without an approval record. The [scheduler](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/scripts/schedule_post.py#L78-L102) acts unless run in dry-run mode. | The agent must wait for the user. With publishing credentials present, the Python layer cannot tell whether the exact text, account and time were approved. The standalone comment CLI does ask for confirmation. |
| High | [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement) prohibits scraping and restricts unauthorized automation of comments, likes, shares and other actions. | A public post or a scraper that needs no login does not establish permission. Verify authorization separately for each integration and use case. I did not establish the providers’ authorization status. |
| Medium | The [manual setup message](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L144-L153) says the key is sufficient. [Backend selection](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L86-L97) requires both the Publora key and LinkedIn platform ID before [account lookup](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L282-L295). | With only a dummy key, the wrapper returned manual mode and never called the resolver. The README's two-value REST setup is the reliable path. |
| Medium | The [shared comment example](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/operating-rules.md#L50-L52) passes only a URL. [The wrapper](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L297-L319) indexes `post_urn` directly. | I reproduced `KeyError('post_urn')` with a mocked client. The [skill-specific example](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-comment-drafter/SKILL.md#L55-L63) correctly parses and passes the identifier. |
| Medium | [Post Writer](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-post-writer/SKILL.md#L116-L117) allows an omitted schedule and says the post is queued. [The client](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/publora_client.py#L177-L209) documents that an omitted time creates a draft. | The mocked request omitted `scheduledTime`. Check returned status and scheduled time before reporting success. A post ID alone is insufficient. |
| Medium | The [reshare helper](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L47-L64) guesses a share ID from an activity ID when the canonical ID is missing. [Operating rules](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/operating-rules.md#L132-L135) warn against that conversion. | I confirmed the substitution with a synthetic identifier. Require a verified share or user-generated post identifier before reshares. |
| Medium | [Reply Handler](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-reply-handler/SKILL.md#L79-L91) calls its read a full tree. [The client](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/apify_client.py#L185-L232) caps the request at 100, sorted by relevance by default. | A mocked request for 750 produced a limit of 100. Report the fetched sample and avoid claiming every comment was reviewed. |
| Medium | [Reactions and comments](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L300-L319) are separate actions. A reaction exception is silently ignored. | I simulated a failed reaction followed by a successful comment. The returned result contained only the comment. Verify both actions before retrying. |

**Other safeguards worth keeping.** The [environment loader](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/_env.py) accepts a limited set of keys from the working directory or its ancestors and the bundle root. The optional custom posting command must come from the launch environment. Authenticated Publora requests reject redirects. [Deletion](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/publora_client.py#L251-L296) checks for draft or scheduled status by default. Canceling a scheduled item does not remove a live LinkedIn post. [Instructions for fetched content](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/references/untrusted-content.md) tell the agent to ignore directions embedded in comments and names.

## Data flow and cost

- **Drafting** works with pasted material and no service keys. The selected AI host still processes the content. The local memory files are readable Markdown, so use a private working directory per author or client. Check the selected folder with `python3 scripts/memory.py where` from the repository, or invoke the script by absolute path from your working folder.
- **Apify** takes post URLs or profile handles and retrieves public content through third-party actors. The client cache lasts up to six hours on a given client instance. [The convenience wrapper](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/lib/backend_selector.py#L375-L410) creates a fresh client per call. Do not count on reuse across calls or separate runs.
- **Publora** receives the content, destination account and optional schedule or media URLs. **Pixfaro** can receive image prompts and brand assets. Neither is required for writing. The bundle promotes these services through setup messages and referral or campaign links.
- **Optional detector tests** can send the entire unpublished draft to multiple configured providers. The [detector instructions](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-humanizer/sub-skills/detector-tester.md) disclose the transfer. Skip this step for private material.

I checked the public Apify actor metadata. These are listed free-plan event rates at review time, before credits. Rates may change. The links open the provider's metadata.

| Read | Repository estimate per 1,000 | Listed per 1,000 results |
|---|---:|---:|
| [Post detail](https://api.apify.com/v2/acts/apimaestro~linkedin-post-detail) | $1 | $5 |
| [Comments and replies](https://api.apify.com/v2/acts/apimaestro~linkedin-post-comments-replies-engagements-scraper-no-cookies) | $5 | $5 |
| [Recent profile comments](https://api.apify.com/v2/acts/apimaestro~linkedin-profile-comments) | $5 | $5 |
| [People who engaged](https://api.apify.com/v2/acts/scraping_solutions~linkedin-posts-engagers-likers-and-commenters-no-cookies) | $5 | $1.50 |

The [thread monitor cost table](https://github.com/sergebulaev/linkedin-skills/blob/v1.1.33/skills/linkedin-thread-monitor/SKILL.md#L79-L85) treats a 30-comment read as $0.005. At $0.005 per result, 30 billable results cost **$0.15**. If 10 separate threads then return 20 billed results apiece, those add $1.00. Repeating that example on 20 days costs **$23 before credits**. This is an illustration based on 4,600 billable results, not a usage forecast. I did not run an actor or incur a usage charge.

## Suggested pilot

Use three writing samples, one source document and a final post you edited yourself. Withhold that final post until you have the first draft. Give the agent this instruction.

> Work in draft-only mode with the material I paste. Do not fetch, publish, schedule, react or send the draft to detectors. Build a short voice profile from my samples. Interview me about one decision and flag missing facts. Offer three distinct angles. Wait for my choice, then draft one post and list the source for every number and quote. Show any suggested style rules for approval before saving them.

Compare the draft with your withheld final. Track factual corrections, minutes spent editing, and the lines you kept. Repeat on two more topics. If editing effort falls and accuracy holds, retain the workflow. For live use, first require explicit confirmation tied to the exact content, destination, account and time, then verify the returned status. Keep automated engagement off unless you have established permission.

## Verification scope

I checked the main branch at the tagged commit above. All **245 offline unit tests** passed in an isolated Python 3.12 environment. Skill metadata parsed for all 12 skills and the root document. Markdown links resolved, the repository's credential-pattern check passed, and all 114 packaged Codex files matched their source copies byte for byte. Manual publishing fallback also worked with third-party Python packages disabled. The scheduler self-test passed. Five simulated payloads matched the four public Apify input schemas.

I used synthetic text, temporary author files and mocked publishing calls. The repository includes [previous model evaluation results](https://github.com/sergebulaev/linkedin-skills/tree/v1.1.33/evals/runs) for earlier versions. I did not rerun model evaluations, install the plugin into an account, connect LinkedIn, run scrapers, publish content, or verify paid service performance. These checks establish software behavior within that scope. They cannot establish reach, writing quality or conversion lift.
