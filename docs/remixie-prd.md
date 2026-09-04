# Remixie — Product Requirements Document

**Working tagline:** For great businesses that suck at content.
**Product type:** AI content remixing, planning, and grid preview platform
**Status:** Draft v1
**Last updated:** 2026-09-04

---

## 1. Overview

Remixie turns saved inspiration, trends, creator pages, videos, images, or raw ideas into original branded content templates and planned social grids.

Users paste an inspo link and upload their own raw photos, videos, and assets. Remixie extracts the structure of the original content — hook, pacing, shot list, captions, text overlays, visual style, CTA, format — then remixes that structure through the user's brand voice, offer, audience, and visual identity.

Remixie is not a content generator and not a video editor. It is a brand-aware content translation system.

**Core promise:** Paste inspo. Upload your stuff. Get content that looks like you meant it.

---

## 2. Problem

Small businesses and personal brands often have valuable products, services, stories, and expertise, but their content does not reflect the quality of what they actually do.

They struggle with:

- Knowing what to post
- Turning saved inspo into their own content
- Following trends without looking like everyone else
- Creating consistent visuals
- Planning a cohesive grid
- Writing hooks, captions, CTAs, and scripts
- Matching content to offers
- Avoiding random panic-posting
- Making content look polished without becoming a full-time editor, designer, and strategist

Existing tools solve pieces of this: editing, scheduling, templates, captions, or analytics. Remixie combines the missing parts — inspo analysis, trend flipping, brand voice, content planning, offer strategy, and grid preview.

---

## 3. Target users

**Primary:**

- Personal brands
- Small business owners
- Coaches and consultants
- Beauty pros, med spas, stylists, photographers, wellness brands
- Artists and digital creators
- UGC creators
- Realtors and local service providers
- Founders with strong offers but inconsistent content
- Social media managers running multiple clients

**User archetype:** "I know what looks good when I see it, but when I make my own content, it looks random, basic, or off-brand."

---

## 4. Goals

**Product goals — help users:**

- Turn inspo into original branded templates
- Create posts, Reels, carousels, tutorials, stories, ads, and campaigns
- Plan content visually
- Preview their grid before publishing
- Maintain a consistent brand voice and style
- Connect content to business goals and offers
- Save time while increasing quality and consistency

**Business goals:**

- Become the go-to content planning tool for taste-led small brands
- Differentiate from Canva, CapCut, Planoly, Buffer, and AI caption tools
- Build defensibility through each user's Brand Brain
- Drive retention through ongoing grid planning, campaigns, and brand memory

---

## 5. Core differentiator

Remixie does not just generate content. It analyzes what the user likes, extracts the creative structure, and remakes it through their own brand.

It also reads what the user already has. Deep video and screen-recording intelligence (§6.12) is the technical moat: prompt-to-content generators are commodity, but a system that watches an 8-minute mess and finds the 23-second tutorial inside it is not.

**Positioning line:** Steal the structure. Flip the angle. Make it yours.

**Second positioning line:** You already filmed it. We'll find the post.

Remixie must never be positioned as a clone or copy tool. It is a creative structure remixer that helps users make inspired but original content.

---

## 6. Core features

### 6.1 Inspo upload

Accepted inputs: TikTok link, Instagram Reel or post link, YouTube Short link, Pinterest link, website page, creator profile, screenshot, image, uploaded video, raw text idea.

Outputs: content type detection, structural breakdown, hook and CTA extraction, visual style notes, timing and pacing map, shot list, text overlay map, content formula summary.

### 6.2 Formula extraction

Remixie breaks content into reusable parts: hook, problem, promise, scene structure, pacing, visual rhythm, text placement, caption style, emotional trigger, CTA, why it works, best-fit industries and use cases.

Example output: "This is a 5-scene educational Reel using a pain-point hook, quick proof, three mistake callouts, and a soft CTA."

### 6.3 Brand Brain

Each user creates a Brand Brain storing: business type, offers/services/products, audience, brand voice, visual style, colors, fonts, content pillars, favorite inspo, banned styles, phrases they use, phrases they hate, proof and receipts, CTAs, common objections, business goals.

The Brand Brain powers every remix.

### 6.4 Make It Mine

The primary action. Transforms an extracted structure into branded content.

- **Inputs:** inspo formula, Brand Brain, uploaded assets, selected goal, selected platform
- **Outputs:** new hook, script, captions, CTA, scene-by-scene plan, visual directions, text overlays, recommended assets, optional video/image template

### 6.5 Flip It engine

Turns trends into original angles.

**Flip modes:** opposite take, niche swap, myth bust, founder story, villain angle, soft version, premium version, educational version, funny version, offer tie-in, proof-based version.

Example — trend: "Things I'd never do as a ___" → flip for a brand strategist: "Things I'd stop doing if my good business looked invisible online."

### 6.6 Content planner

Plan by week, month, campaign, offer, content pillar, platform, launch, theme, trend, or asset batch.

- **Views:** calendar, list, grid, campaign, kanban/status
- **Statuses:** Idea, Scripted, Needs assets, Ready to edit, Scheduled, Posted, Repurpose

### 6.7 Grid viewer

Preview the feed before posting.

- Drag-and-drop rearranging
- 3, 6, 9, 12, and 30-post preview
- Visual balance check
- Sales / education / proof / story ratio
- Color consistency check
- Text-heavy vs image-heavy balance
- "Does this look intentional?" score

### 6.8 Content gap scanner

Analyzes a planned grid and flags what is missing. Examples:

- "You have 8 educational posts and no proof."
- "Your offer is not visible in the next 9 posts."
- "Too many quote graphics."
- "No founder/personality content this week."
- "Your grid looks pretty, but nobody knows what you sell."
- "You need one receipt post before the sales post."

### 6.9 Campaign mode

User picks a business goal; Remixie builds a content sequence.

- **Campaign types:** book more clients, sell a digital product, launch an offer, promote an event, build authority, grow email list, announce rebrand, portfolio refresh, "look alive online again," 7-day content sprint, 30-day content plan
- **Outputs:** campaign theme, daily posts, hooks, CTAs, asset list, suggested inspo formats, grid preview, repurposing plan

### 6.10 Asset library

Users upload and tag: raw videos, b-roll, product shots, headshots, screenshots, testimonials, before/afters, logos, brand graphics, voice memos, past posts. AI recommends which assets fit which templates.

### 6.11 Template builder

Generates editable templates for Reels, TikToks, YouTube Shorts, carousels, Instagram posts, stories, Pinterest pins, tutorials, UGC ads, launch posts, educational posts, and before/after posts.

MVP produces script and template instructions. Later versions generate editable video and design files.

### 6.12 Video intelligence engine

**This is a core requirement, not an enhancement.** Every other feature in this document sits on top of it. If Remixie cannot read video well, it cannot extract formulas, cannot build templates from raw footage, and has no differentiator.

Target users upload messy real-life material: phone clips, tutorials, Looms, TikToks, IG screen recordings, product demos, talking-head footage, behind-the-scenes clips, screenshots, and "I don't know, here's the thing" chaos. Remixie must handle that as the normal case, not the edge case.

**What Remixie reads:**

| What Remixie reads | Why it matters |
|---|---|
| Scene changes | Builds the timeline/template structure |
| Shot types | Talking head, b-roll, product shot, screen demo, text slide |
| Text on screen | Extracts captions, hooks, labels, tutorial steps |
| Spoken words | Turns audio into transcript, hooks, scripts, captions |
| Pacing | Understands timing, cuts, pauses, rhythm |
| Gestures and actions | Knows what is being demonstrated |
| Screen activity | Reads clicks, scrolling, app walkthroughs, website demos |
| Visual hierarchy | Identifies what the viewer is supposed to look at |
| Brand and style | Fonts, colors, layout, filters, overlays |
| CTA moments | Detects where the content sells, teaches, or redirects |
| Reusable structure | Turns the whole thing into a template |

**Screen recordings specifically.** Remixie must understand:

- What app, site, or tool is being shown
- Where the user clicks
- What gets typed
- What changes on screen
- Which steps are repeated
- Where the tutorial starts and ends
- What moments need zoom or callouts
- What could become a cleaner tutorial

**Worked example.** A user uploads a 2-minute screen recording of themselves using Canva or ChatGPT. Remixie outputs:

1. **Clean tutorial version** — "Here's how to turn one idea into 5 posts."
2. **Short Reel version** — 6-scene vertical video with zoom-ins, captions, and CTA.
3. **Carousel version** — step-by-step slides.
4. **Caption and hook** — "Stop starting from a blank page. Do this instead."
5. **Grid placement** — whether it belongs as education, proof, tutorial, or sales support.

### 6.13 Find the Post

The flagship application of the video intelligence engine, and the feature most worth building around.

Plenty of tools generate content from a prompt. Remixie's move is different: look at an 8-minute mess the user already recorded and say, *"There's a good 23-second tutorial hiding in here. I found it."*

Small business owners do not always need more content ideas. They need the app to look at what they already have and pull the usable content out of it.

**Input:** raw footage, screen recording, or an unstructured clip dump.

**Outputs:**

- Best clip moments, timestamped
- Recommended cuts
- Hook options
- Text overlay map
- Tutorial steps
- B-roll suggestions
- CTA
- Format recommendation: "post this as a Reel / carousel / story / email"

**Why it matters strategically.** Make It Mine requires the user to bring taste (an inspo link). Find the Post requires only that they have a camera roll. It is the lower-friction entry point and the stronger retention loop, because footage accumulates whether or not the user is inspired.

---

## 7. MVP scope

Two entry points into one engine:

> **Bring inspo:** paste link or upload inspo video → extract formula → apply Brand Brain → generate 3–9 branded content templates → preview in grid.
>
> **Bring footage:** upload raw video or screen recording → Find the Post → apply Brand Brain → generate templates → preview in grid.

Both paths run through the same video intelligence engine and the same Brand Brain. The difference is only what the user brings.

**MVP features:** onboarding, Brand Brain setup, inspo link or upload input, **video intelligence engine (6.12)**, **Find the Post (6.13)**, formula extraction, Make It Mine output, Flip It variations, basic planner, grid preview, export as text/script/template brief, save templates to library.

**MVP video intelligence floor.** The engine ships when it can reliably do: scene detection, transcript, on-screen text extraction, shot-type classification, pacing map, and CTA-moment detection — on both talking-head footage and screen recordings. Gesture recognition and fine-grained click tracking can degrade gracefully in MVP; the rest cannot.

**MVP content types:** Reels/TikToks/Shorts, Instagram carousel, static post.

**MVP platforms:** Instagram, TikTok, YouTube Shorts. Pinterest optional, later.

---

## 8. V1 features (post-MVP)

Editable video timeline, Canva export, CapCut export, auto-generated captions and overlays, AI b-roll matching, multi-platform resizing, team/client workspaces, approval workflow, scheduling integrations, analytics import, trend discovery feed, competitor/creator monitoring, monthly content report.

**Video intelligence, V1 depth:** auto zoom and callout placement on screen-recording steps, click and keystroke tracking, repeated-step detection for cleaner tutorials, automatic rough-cut rendering of a Find the Post result, batch analysis across a whole camera roll dump.

---

## 9. User flow

1. User creates account.
2. User completes Brand Brain setup.
3. User pastes inspo link or uploads image/video.
4. Remixie analyzes content structure.
5. User uploads raw assets or selects from library.
6. User chooses content goal.
7. User clicks **Make It Mine**.
8. Remixie generates original branded outputs.
9. User edits copy, visuals, colors, fonts, CTA.
10. User places content into planner.
11. User previews grid.
12. Remixie scans for gaps.
13. User exports or schedules.

---

## 10. User stories

- As a **hairstylist**, I want to paste a Reel I like, upload clips from my salon, and get a similar-but-original Reel template so I can promote my services without spending three hours figuring out what to post.
- As a **consultant**, I want Remixie to flip a trending format into my niche so I can participate in trends without sounding generic.
- As a **small business owner**, I want to preview my next 9 posts so my grid looks intentional and my offer is visible.
- As a **course creator**, I want to upload an 8-minute screen recording of my own workflow and have Remixie find the 23-second tutorial inside it, so I get a post out of footage I already have.
- As a **med spa owner**, I want to dump twelve unedited phone clips from a treatment day and get back the three moments actually worth posting, with cuts and captions.

---

## 11. Key screens

Welcome/onboarding · Brand Brain setup · Dashboard · Paste Inspo · **Upload Footage** · **Find the Post results (timeline with marked moments)** · Formula Breakdown · Make It Mine editor · Flip It variations · Content planner · Grid preview · Asset library · Campaign builder · Template detail · Export/share.

The Find the Post results screen is the one that has to feel like magic. It should show the source video's timeline with the recommended moments marked, each expandable into its format options (Reel / carousel / story / email). If the user's first reaction is "oh, that's the good part" — the product works.

---

## 12. Brand voice

Remixie should feel clever, useful, taste-led, slightly spicy, clear, and supportive. Not corporate. Not fake guru. Not so cute it reads unserious.

Voice examples:

- "Your grid looks good, but your offer is hiding."
- "This trend has a good skeleton. Let's give it your face."
- "You have enough inspo. Now we make the thing."
- "Pretty, but currently unclear."
- "This post needs a reason to exist."

---

## 13. Success metrics

**Activation:** completes Brand Brain · submits first inspo link *or* first footage upload · generates first remix · **completes first Find the Post run** · saves first post to grid.

**Engagement:** inspo links analyzed · **videos and screen recordings analyzed** · **video minutes processed** · templates generated · posts planned · grid rearrangements · campaigns created.

**Retention:** WAU · MAU · repeat Brand Brain usage · posts planned per month · templates exported per month.

**Business:** free-to-paid conversion · team workspace upgrades · campaign mode usage · churn · ARPU.

**Quality:** user rates output as "feels like my brand" · edits required per template · user publishes generated content · user connects Remixie output to sales/traffic/leads · **clip acceptance rate: share of Find the Post runs where the user accepts a recommended moment without adjusting its in/out points**.

Clip acceptance rate is the single most important quality number in the product. It measures whether the differentiator is real.

---

## 14. Pricing

| Tier | Price | Includes |
|---|---|---|
| Free | $0 | 3 inspo remixes/month, basic Brand Brain, basic grid preview |
| Creator | $19/mo | 50 remixes/month, full Brand Brain, grid planner, export scripts/templates |
| Business | $49/mo | High-limit remixes, campaign mode, asset library, content gap scanner, multi-platform outputs |
| Agency | $99–$199/mo | Multiple brands/clients, approval workflows, team seats, client portals |

**Manual validation offer — Remixie Content Kit:** send 3 inspo links plus raw assets, get 3–9 custom content templates. Price: $97–$297.

**Note on metering.** With video intelligence as a core requirement, "remixes per month" is no longer the right unit — an 8-minute screen recording costs many times what a 15-second Reel costs to analyze. Tiers likely need a video-minutes allowance alongside the remix count. See open question 5.

---

## 15. Legal and ethical guardrails

Remixie must avoid direct copying.

- Do not reproduce exact captions, scripts, edits, or layouts from creators
- Extract structure, not finished creative
- Include an originality score
- Encourage "inspired by" transformation
- Flag copyrighted audio and direct brand imitation
- Apply Make It Mine transformations by default
- Avoid creator impersonation
- Avoid duplicating watermarks, logos, faces, or protected assets

**Approved positioning language:** "Remixie helps you learn from content structures and create original branded versions using your own materials."

**Never say:** "Clone any creator's content."

### Screen recording privacy

Screen recordings are the highest-risk input type in the product. A user recording their own workflow routinely captures things they did not mean to share: client names, email inboxes, DMs, browser tabs, API keys, billing pages, patient or customer records.

Requirements:

- Detect and flag likely sensitive regions (email clients, messaging apps, credential fields, spreadsheets of personal data) and warn before any frame is used in an output
- Never surface a flagged frame as a recommended clip or b-roll without explicit user confirmation
- Offer blur/redact on detected regions
- Be explicit in the privacy policy about what is sent to model providers, how long uploads are retained, and whether footage is ever used for training. Default: not used for training
- Give users hard delete on source footage, and make it actually delete derived frames and transcripts too

This is not only an ethics item. A med spa or consultant uploading client-visible footage is a regulatory exposure, and getting this wrong once is the kind of thing that ends a small tool's reputation.

---

## 16. Competitive positioning

| Tool | Job |
|---|---|
| Canva | Helps users design |
| CapCut | Helps users edit |
| Planoly | Helps users plan |
| Buffer | Helps users schedule |
| ChatGPT | Helps users write |
| **Remixie** | **Helps users turn taste into a repeatable content system** |

---

## 17. MVP build recommendation

Start as a lightweight web app.

- Next.js or React
- Supabase for auth, database, storage
- Multimodal model for analysis and generation
- UploadThing or S3-style media uploads
- Basic grid planner UI
- Export to PDF/text/Canva brief first; video rendering later

The MVP does not need to render finished videos. Content breakdowns, scripts, shot lists, captions, overlay text, template instructions, and grid plans are enough to validate demand.

**Video pipeline.** The video intelligence engine (§6.12) is the one place worth spending real engineering time, and it is not a single model call. Expected shape:

1. **Ingest and normalize** — transcode, extract audio track, sample frames.
2. **Cheap deterministic pass first** — scene/shot boundary detection and OCR of on-screen text via conventional tooling, not a model. This is fast, cheap, and more reliable than asking a model to do it.
3. **Transcription** — speech-to-text with word-level timestamps. Timestamps are non-negotiable; Find the Post needs them to recommend cuts.
4. **Multimodal pass second** — send sampled keyframes plus the timestamped transcript to the model for shot classification, visual hierarchy, brand/style notes, CTA-moment detection, and structural summary. Sampling keyframes rather than streaming full video is what keeps per-remix cost survivable.
5. **Structure assembly** — merge into the timeline object every downstream feature reads.

Steps 2 and 3 run in parallel. Everything else in the product consumes the output of step 5, which means the timeline object is the most important data structure in the system — design it before building features on top of it.

**Async by default.** A 2-minute video will not analyze inside a request cycle, and an 8-minute one certainly will not. Uploads go to a job queue with visible progress. Do not design a UI that assumes synchronous results.

---

## 18. North star

Remixie should become the place a business owner goes when they think: "I know this could look good. I just need someone to translate it into my brand."

**One-liner:** Remixie turns inspo, trends, videos, screen recordings, and raw assets into branded content templates, tutorials, and planned grids for great businesses that suck at content.

---

## Appendix — open questions

These are gaps flagged during review of the draft. Not blockers for the PRD, but they need answers before build.

1. ~~**Inspo ingestion is the whole product and the hardest part.**~~ **Resolved.** Upload-first is now the committed path, and video/screen-recording intelligence (§6.12) is a core requirement rather than a fallback. Link ingestion becomes an additive convenience where a public embed path exists, not a dependency. This also removes most of the ToS exposure, since the primary input is footage the user owns.
2. **"Originality score" is unspecified.** It appears in the guardrails as a feature but has no definition, inputs, or threshold. Either define it or cut it from MVP and keep the qualitative transformation guardrails.
3. **Grid preview implies published-post data.** "Preview your grid" only works if existing posts are visible. Clarify whether MVP grids are planned-posts-only, or whether users manually upload their current feed.
4. **Free tier at 3 remixes may undercut activation.** The activation metric requires a first remix that "feels like my brand," which usually takes 2–3 attempts. Consider 3 remixes plus unlimited Flip It variations on those remixes.
5. **Pricing tiers are not yet tied to unit cost, and video makes this urgent.** Multimodal video analysis is now the dominant COGS and it scales with duration, not with remix count. An 8-minute screen recording is not one $19/50th of a subscription. Model cost per video-minute (transcode + transcription + keyframe sampling + model calls) before locking tiers, and consider metering video minutes separately from remixes.
6. **Campaign mode and content gap scanner both depend on a mature Brand Brain.** Neither works well on a thin profile. Define the minimum Brand Brain completeness required before those features unlock.
7. **No churn hypothesis.** The PRD assumes grid planning drives retention, but planners are notoriously abandoned. Worth naming the specific recurring hook (weekly gap scan? a Monday campaign prompt?) that pulls users back. Find the Post is a stronger candidate than the planner: footage accumulates on its own, so "upload this week's clips" is a habit with a natural trigger, where "maintain your content calendar" is a chore.
8. **What counts as "the good part"?** Find the Post's entire value is judgment about which 23 seconds matter, and that judgment is currently undefined. Is the best moment the clearest explanation, the most visually interesting, the most emotionally charged, or the one closest to the user's offer? Different answers produce a different product. Recommendation: score candidate moments against the Brand Brain's content pillars and offers, not against generic "engaging-ness."
9. **How much video, how long, and what does the user do while they wait?** Define upload ceilings (duration, file size, count per batch) and target analysis latency. If an 8-minute recording takes four minutes to process, the waiting experience is a design problem, not just an infrastructure one.
10. **Screen recording redaction has no defined detection method.** §15 requires flagging sensitive on-screen regions, but detecting an open inbox or a visible API key is its own hard problem. Decide whether MVP does automated detection, a mandatory user review step before outputs are generated, or both. A review step is the honest MVP answer.
11. **Quality bar for "found the post" is unmeasured.** Add an explicit success metric: percentage of Find the Post runs where the user accepts at least one recommended moment without changing its in/out points. That single number tells you whether the differentiator actually works.
