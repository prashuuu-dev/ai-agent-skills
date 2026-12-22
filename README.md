# AI Agent Skills

![Skills](https://img.shields.io/badge/skills-1876-orange) ![License](https://img.shields.io/badge/license-MIT-green) ![Agents](https://img.shields.io/badge/for-Claude%20%7C%20Cursor%20%7C%20Antigravity%20%7C%20Muse-blue)

**1876 best AI agent skills for Claude, Muse, Cursor & Antigravity** — Discord bots, security, bug hunting, design, animation, coding, DevOps. Ready-to-use `SKILL.md` files, best-version rewrites (not copies): proven workflow, quality checklist, and cautions in every skill.

Keywords: ai agent skills, claude skills, agent skills, discord bot, bug hunting, security testing, prompt engineering, lavalink, esports.

## Categories

| Category | Skills | Use for |
|---|---:|---|
| discord-community | 147 | Discord bots, moderation, community |
| security-bug-hunting | 281 | Pentesting, OWASP, bug bounty |
| design-animation | 348 | UI/UX, animation, 3D, motion |
| ai-agents | 125 | Agents, prompts, MCP, workflows |
| backend-apis-databases | 117 | APIs, databases, backend |
| web-frontend | 106 | Websites, dashboards, frontend |
| video-media | 96 | Video, reels, media |
| devops-hosting | 83 | Deploy, Docker, cloud, hosting |
| business-productivity | 71 | Business, freelancing, productivity |
| music-audio | 69 | Music bots, Lavalink, audio |
| testing-quality | 43 | Testing, QA, performance |
| mobile-android | 34 | Android, mobile apps |
| esports-gaming | 32 | Esports, tournaments, gaming |
| casual | 322 | General & niche skills in sub-folders |

## Install

```bash
git clone https://github.com/prashuuu-dev/ai-agent-skills.git
# copy the skills you want into your agent's skills folder, e.g.
cp -r ai-agent-skills/discord-community/* ~/.muse/skills/   # example path — check your agent's docs
```

Or use a single skill: open its folder, copy `SKILL.md` into your project, and point your agent at it.

**Per tool:**
- **Claude / Claude Code** — copy skill folders into your skills directory or paste `SKILL.md` into the chat/project instructions.
- **Cursor** — add the `SKILL.md` content to `.muse/rules/` or reference it with `@` in chat.
- **Antigravity** — copy skill folders into the workspace skills folder, or attach `SKILL.md` to the task.
- **Muse** — copy into `~/workspace/custom-skills/<name>/SKILL.md`.
- **Any other AI agent** — paste the `SKILL.md` as instructions; it is plain Markdown.

## How to use

1. Pick a skill from the list below.
2. Give your agent the `SKILL.md` and your task.
3. The agent follows the workflow + checklist; you review the report (done / tested / unverified).

## Principles

- Inspect before building; never duplicate an existing feature.
- Few elements, clean design, no generic AI-generated look; animation visible on mobile.
- Secrets in environment variables only — never in chat, files or zips.
- Security testing only on your own or explicitly authorised systems.
- Honest reporting: confirmed vs unverified, always separated.

## Skills by category


## Useful skills


### Discord & Community (147) — `discord-community/`

* AI chat Discord bot patterns - use for reference patterns from Zero6992/chatGPT-discord-bot (GPL-2.0, Python, multi-provider AI Discord bot). Use for your projects AI chat…
* ALL IN ONE Discord Bot (Uo1428) - use for uo1428/ALL-IN-ONE-Discord-Bot- reference — discord.js v14 multipurpose bot claiming 500+ commands, MIT 281 stars. Ideas/reference only…
* Antinuke Whitelist Audit - use for antinuke Whitelist Audit: Whitelist must not grant admin/add bots; moderator-only commands
* Antinuke Whitelist Design - use for whitelist must not grant admin/add-bots; non-whitelist destructive = punish; whitelist mgmt moderator-only
* Ascii Motd Profile Banner - use for generate ASCII-only MOTD / SSH login banner / shell profile welcome messages (short/long variants, quiet mode guidance, security notices)
* Audit Log Attribution - use for antinuke: fetch audit log, match actor+action+target+time window; unknown actor = no blind ban
* AutoMod Rules - use for keyword/regex/spam/mention rules, exempt roles/channels carefully, ask before copying another server's words
* Beatra music bot patterns - use for reference for umutxyp/MusicBot Beatra (MIT, discord.js v14, yt-dlp+ffmpeg auto-download, startup self-check, sharding, filters,…
* Bot Presence & Status - use for rotating status without spam, activity types, shard-aware presence, honest online state
* Bot-dashboard sync - use for practical guidance for bot-dashboard sync work
* Category Permission Sync - use for child channels keep own overwrites unless synced; audit permissions_synced after organize/repair
* Channel Permission Overwrites - use for explicit @everyone deny + role allow + bot allow; sync_permissions only when intended; test permissions_for(member)
* claude-channels-discord-telegram - use for claude Channels for Telegram/Discord (@sshirg): text Claude sessions from chat apps. Verify availability/security before connecting accounts
* Command Cooldowns - use for per-user/guild cooldowns, owner bypass only owner IDs, clear retry message, anti-spam
* Compare Agent Variants and Learn from Evidence - use for use this method only for fuzzy, repeated, quality based work where different methods can be compared fairly. Good fits include improving…
* Components V2 cards - use for practical guidance for components v2 cards work
* Components V2 Layout - use for container/TextDisplay/Separator/MediaGallery; no legacy embeds mixed in V2 payload; test mobile width and long names
* Discord Advanced Alt Account Detection - use for discord Advanced Alt Account Detection: account age; join burst; shared signals limits; no doxxing
* Discord Advanced Attachment Handling - use for discord Advanced Attachment Handling: file size/type checks; virus-scan mindset; expiry of CDN links; re-upload vs link
* Discord Advanced Autocomplete Choices - use for discord Advanced Autocomplete Choices: slash autocomplete debounce; cached choice lists; empty-state choice; 25-choice limit
* Discord Advanced Backup Export Format - use for discord Advanced Backup Export Format: roles/channels JSON; permission snapshot; restore dry-run; diff before apply
* Discord Advanced Bot Status Rotation - use for discord Advanced Bot Status Rotation: presence text limits; status per shard; no misleading uptime; activity types
* Discord Advanced Channel Topic Design - use for discord Advanced Channel Topic Design: topic as mini-docs; pin essentials; slowmode guidance; link hygiene
* Discord Advanced Component Timeouts - use for discord Advanced Component Timeouts: collector expiry; disable stale buttons; restart-safe customId; ack within 3s
* Discord Advanced Context Menus - use for discord Advanced Context Menus: user/message context commands; permission gating; ephemeral replies; mobile UX
* Discord Advanced Economy Anti Abuse - use for discord Advanced Economy Anti Abuse: daily caps; transfer limits; alt-account flags; ledger audit trail
* Discord Advanced Embed Limits - use for discord Advanced Embed Limits: 6000-char total; field truncation; timestamp formatting; footer/author rules
* Discord Advanced Event Reminder System - use for discord Advanced Event Reminder System: scheduled events; RSVP roles; reminder timing; timezone display IST
* Discord Advanced Forum Tag Taxonomy - use for discord Advanced Forum Tag Taxonomy: required tags; tag emoji; moderated tags; duplicate-post guard
* Discord Advanced Guild Cache Strategy - use for discord Advanced Guild Cache Strategy: partial structures; fetch vs cache; memory bounds; stale member handling
* Discord Advanced Help Menu Search - use for discord Advanced Help Menu Search: category dropdowns; command search; permission-filtered help; prefix+slash parity
* Discord Advanced Level Card Render - use for discord Advanced Level Card Render: XP bar math; rank card layout; anti-spam XP cooldown; voice XP rules
* Discord Advanced Minigame Fairness - use for discord Advanced Minigame Fairness: seeded RNG; commit-reveal; cooldowns; house-edge honesty
* Discord Advanced Moderation Case System - use for discord Advanced Moderation Case System: case IDs; reason templates; appeal flow; mod-action audit log
* Discord Advanced Multi Guild Config - use for discord Advanced Multi Guild Config: per-guild settings cache; config versioning; default fallbacks; dashboard sync
* Discord Advanced Permission Overwrite Audit - use for discord Advanced Permission Overwrite Audit: role vs member overwrites; category sync drift; view-channel traps; admin bypass
* Discord Advanced Prefix Command Parsing - use for discord Advanced Prefix Command Parsing: quoted args; mention prefix; alias collisions; owner-only no-prefix guard
* Discord Advanced Quest System Design - use for discord Advanced Quest System Design: daily/weekly quests; progress events; claim expiry; anti-farm caps
* Discord Advanced Raid Mode Playbook - use for discord Advanced Raid Mode Playbook: join-rate trigger; verification gate; slowmode burst; post-raid cleanup
* Discord Advanced Rest Bucket Awareness - use for discord Advanced Rest Bucket Awareness: per-route buckets; 429 retry-after; queue outbound calls; avoid global limit
* Discord Advanced Role Color Contrast - use for discord Advanced Role Color Contrast: readable role colours; dark/light theme; hoist decisions; mentionable safety
* Discord Advanced Shop Inventory Design - use for discord Advanced Shop Inventory Design: item rarity; stock limits; refund flow; inventory pagination
* Discord Advanced Stage Speaker Flow - use for discord Advanced Stage Speaker Flow: request-to-speak; moderator queue; recording consent; fallback voice
* Discord Advanced Thread Auto Archive - use for discord Advanced Thread Auto Archive: archive durations; thread-only roles; forum tags; searchability
* Discord Advanced Voice Connection Recovery - use for discord Advanced Voice Connection Recovery: disconnect reasons; rejoin backoff; speaking state; empty-channel leave
* Discord Advanced Warning Escalation - use for discord Advanced Warning Escalation: warn thresholds; timeout ladder; kick/ban criteria; decay of old warns
* Discord Advanced Welcome Card Render - use for discord Advanced Welcome Card Render: Pillow welcome cards; avatar fallback; any-font text; cache renders
* Discord Antinuke Design - use for discord Antinuke Design: Whitelist; audit log actor; direct ban rules per the project; no honeypot unless asked
* Discord App Directory Listing - use for practical guidance for discord app directory listing work
* Discord Application Emojis - use for discord Application Emojis: Real bot emojis not image links; show the project first small previews; save only approved+bot named
* Discord AutoMod - use for discord AutoMod: Word filters ask before copy; raid joins; mention spam; escalation
* Discord Bot Monetisation Ethical - use for practical guidance for discord bot monetisation ethical work
* Discord Bot Sharding - use for discord Bot Sharding: Guild count scale; shard manager; cache limits; when not needed
* Discord Buttons Modals Selects - use for discord Buttons Modals Selects: 25-option limit; pagination; modal validation recheck on submit
* Discord Developer Portal - use for practical guidance for discord developer portal work
* Discord Embed Design - use for discord Embed Design: Few elements; clean solid; no emoji clutter in security UI; mobile readable
* Discord Emoji Downloader - use for thaTiemsz/Discord-Emoji-Downloader reference — web tool to ZIP all emojis+stickers from a Discord server, 507 stars, no license stated.…
* Discord Error UX - use for one clear error, no stack traces to users, log detail privately, defer within 3s for slow work
* Discord Forum Channels - use for practical guidance for discord forum channels work
* Discord Gaming Server Setup - use for practical guidance for discord gaming server setup work
* Discord Gateway Intents - use for choose least-privilege intents; MessageContent/GuildMembers/Presence are privileged. Missing intent = silent empty events, not errors
* Discord Intents Privileged - use for practical guidance for discord intents privileged work
* Discord Interaction Response Types - use for practical guidance for discord interaction response types work
* Discord Interaction Routing - use for stable custom_id with entity suffix (tournament/guild), global interactionCreate router, no collector-only permanent controls, restart-safe
* Discord Interaction Timeout Debug - use for discord Interaction Timeout Debug: 3s ack; deferReply/deferUpdate; followUp; customId routing after restart
* Discord Leveling Economy - use for discord Leveling Economy: XP anti-spam cooldown; economy transactions atomic; leaderboards
* Discord Logging System - use for discord Logging System: One incident one log; mentions with IDs; no everyone ping; export/search
* Discord Marketing Growth - use for practical guidance for discord marketing growth work
* Discord MCP server - use for reference for hanweg/mcp-discord (MIT, Python MCP server for Discord bot — servers/channels/members/messages/reactions/roles/moderation…
* Discord MusicBot (Sudhan) patterns - use for reference patterns from ItzSudhan/Discord-MusicBot (archived, 3247 stars, discord.js + Lavalink erela.js + Next.js dashboard). Use for…
* Discord Oauth2 Scopes - use for practical guidance for discord oauth2 scopes work
* Discord panel patterns - use for reference for Notavone/discord-panel (GPL-3.0, archived, browser dashboard for bot devs, token local only). Use for your projects…
* Discord Partner Program - use for practical guidance for discord partner program work
* Discord Permissions Hierarchy - use for discord Permissions Hierarchy: Bot top role; managed roles; preflight before provisioning; clear manager error
* Discord Rate Limits - use for discord Rate Limits: 429 backoff; bulk role/channel ops pacing; queue jobs
* Discord Scheduled Events - use for practical guidance for discord scheduled events work
* Discord Server Insights - use for practical guidance for discord server insights work
* Discord Slash Commands - use for discord Slash Commands: Options; autocomplete; defer; ephemeral errors
* Discord Stage Channels - use for practical guidance for discord stage channels work
* Discord Thread Management - use for practical guidance for discord thread management work
* Discord Ticket System - use for discord Ticket System: Panel; private channel overwrites; close transcript; staff roles
* Discord TTS bot patterns - use for reference for moonstar-x/discord-tts-bot (MIT, Node TTS bot, Google Translate TTS multi-language, per-user/guild/channel…
* Discord Verified Bot Process - use for practical guidance for discord verified bot process work
* Discord Voice Receive Basics - use for practical guidance for discord voice receive basics work
* Discord Webhook Embeds - use for practical guidance for discord webhook embeds work
* Discord Welcome Goodbye - use for discord Welcome Goodbye: Canvas/Pillow cards; any font/symbol; fallback if render fails
* discord-player framework - use for reference for Androz2091/discord-player (MIT, Node music framework, queues/filters/crossfade/plugins, Remedia engine, embedded or remote…
* discord.js v14 Components V2 - use for discord.js v14 Components V2: ContainerBuilder; flags; customId suffix scoping; persistent routing
* discord.py Cogs - use for discord.py Cogs: Cogs; listeners behaviour search before adding; prefixes; views timeout None
* discord.py persistent views - use for practical guidance for discord.py persistent views work
* DiscordDJ patterns - use for reference for Guichaguri/DiscordDJ (LGPL-2.1, archived PlugDJ-style music bot, components/playables/playlists/encoders plugin API, radio…
* DiscordFreeEmojis - use for an00nymushun/DiscordFreeEmojis reference — userscript/plugin posting emojis as links without Nitro, no license stated, 238 stars.…
* discordjs-modal-components-v2 - use for discord.js modal components beyond text inputs, v14.23+ (@cor1tech). Check docs/version before using in your projects
* Emoji & Sticker Management - use for application emojis for bots, size/format limits, show the project first, save to no bot until approved+bot named
* Emoji pack design - use for practical guidance for emoji pack design work
* Felix patterns - use for reference for engineer-man/felix (MIT, Python discord.py community bot, cogs/extensions, SQLite state, Docker compose). Use for the…
* FredBoat patterns - use for reference for freyacodes/archived-bot = FredBoat (MIT, archived, Java/Kotlin JDA Spring Boot music bot, 3M+ servers, Lavalink creator's…
* gamedev-discord-game-bots - use for practical guidance for gamedev-discord-game-bots work
* Giveaway Fairness - use for persist entries, seeded/verifiable draw, reroll rules, restart recovery, no duplicate entries
* Grow a Discord community - use for practical guidance for grow a discord community work
* Guild Onboarding - use for welcome flow, rules accept, role pick, channel order; test as new member
* Heroku Discord bot template - use for reference for JettBurns14/super-super-heroku-bot tiny discord.js Heroku template (Procfile worker, bot.js, package.json). Use only for…
* Icon System - use for consistent stroke/fill, real bot emojis in Discord, no emoji-as-UI-icons on web, accessible labels
* Jira-Integration - use for retrieves Jira tickets, analyzes requirements, updates ticket status, adds comments, or
* JMusicBot patterns - use for reference patterns from jagrosh/MusicBot (JMusicBot, Apache-2.0, Java JDA + lavaplayer, 5798 stars). Use for the project Music DJ role,…
* Kenium music bot - use for reference for Kenium Discord music bot (App Discovery , ~2K servers, no paywall/voting, Aqualink Lavalink handler, open source…
* kyrohosting-nocode-bot - use for kyroHosting no-code Discord bot creation (@kyrohosting.xyz). Verify hosting limits/pricing, bots off until the project says
* Lavalink Advanced Equalizer Presets - use for lavalink Advanced Equalizer Presets: band gains safety; preset naming; per-guild EQ; clipping avoidance
* Lavalink status monitor - use for reference for gaurav87565/Lavalink-status (MIT, discord.js v14 Lavalink v4 status bot + web monitor, channel status updates, Render…
* Mantaro patterns - use for reference for Mantaro/MantaroBot multipurpose Discord bot (GPL-3.0, archived, Java JDA, currency/games, MongoDB+Redis, Lavalink,…
* Master Bot patterns - use for reference for galnir/Master-Bot (MIT, TypeScript Sapphire + discord.js + Next.js dashboard, Lavalink, Postgres+Redis, saved playlists,…
* Modal Validation - use for validate length/required server-side on submit, recheck state inside transaction (close-mid-submit), readable errors
* Muse music bot patterns - use for reference patterns from museofficial/muse, open-source self-hosted Discord music bot (MIT, TypeScript, Docker, yt-dlp+ffmpeg, no…
* Music Bot Scale - use for sharding, per-guild player isolation, node load balance, queue burn prevention on failures (max 3)
* OAuth Discord Login - use for oAuth Discord Login: Only when asked; the project password-only no OAuth; state/CSRF
* openclaw-discord-tailscale - use for openClaw AI assistant + Discord + Tailscale dashboard (@richkuo7). Local agent pattern; security: private network only, secrets env
* Original MusicBot patterns - use for reference for Just-Some-Bots/MusicBot original Python music bot (MIT, 3285 stars, discord.py, autoplaylist when queue empty, permission…
* Performance Advanced Bot Response Latency - use for performance Advanced Bot Response Latency: deferReply fast; cache guild config; DB query count per command; ack metrics
* Pillow Now Playing Cards - use for pillow Now Playing Cards: One template all cards; cache render; any font/symbol; Discord-dark clean
* Poll System - use for one vote per user, edit vote, timed close, results after restart, anonymous option privacy
* PrimeMusic patterns - use for reference for PonnalaShiva/PrimeMusic-Lavalink (MIT, discord.js Components V2, Riffy Lavalink client, music cards, live lyrics, song…
* Quotient-Legacy (CycloneAddons) — esports bot reference - use for quotient-Legacy esports bot reference — scrims, tournaments, SS verification patterns for the project's the project / the project X…
* Reaction Roles - use for persistent message, role hierarchy check, toggle vs add-only, cleanup deleted roles
* Resend — transactional email API - use for resend transactional email API reference — verification, password reset, receipts, welcome emails. Free tier 3,000/month, 100/day. For…
* Role Hierarchy Preflight - use for bot top role must be above target roles; Administrator does not bypass hierarchy; clear error, zero partial setup
* Rovel Discord List - use for rovelstars/discord-list reference — SvelteKit bot/server/emoji/sticker listing site, GPL-3.0 238 stars, Turso/Drizzle/Netlify. Ideas…
* Rythm music bot - use for reference for Rythm Discord music bot (App Discovery , 15M servers, in-app purchases, vote skip 50%, playnow/search). Biggest competitor…
* sectool-discord-raid-defense - use for practical guidance for sectool-discord-raid-defense work
* Security Advanced Discord Token Safety - use for security Advanced Discord Token Safety: token never in zip/chat; reset on exposure; env on host only; git history purge
* Security Plus antinuke checklist - use for reference for amit717628/Security-Plus antinuke bot (MIT, discord.js v13 old). Feature checklist for your projects Security — anti…
* Select Menu Pagination - use for discord selects max 25 options; paginate/search for unlimited tournaments, keep selected entity visible
* Server Backup & Restore - use for snapshot roles/channels/overwrites by ID, restore plan, diff before apply, never blind overwrite
* slashcraft-ai-bot-builder - use for slashCraft AI Discord bot builder (@slashcraft.ai). No-code/AI bot generation; verify code export, permissions, ToS before use
* Starboard - use for threshold, self-star block, edit/delete sync, NSFW channel exclusion
* State Desync Debug - use for state Desync Debug: DB vs Discord vs dashboard truth; stale cache; refresh/reconcile; version checks
* Suggestion System - use for approve/deny with reason, thread discussion, duplicate detection, status edit not repost
* Sweetie Bot antispam patterns - use for reference patterns from ErikMcClure/sweetiebot, archived Go anti-spam/admin Discord bot (MIT). Use for the project Security/the project…
* Ticket Transcripts - use for close flow, transcript export, participant add/remove, permission check on every button
* Verify a Discord bot live before calling it done - use for name the account the browser is actually signed in to before you offer to verify anything in the Developer Portal, and confirm that…
* Victoria Lavalink client - use for reference for Yucked/Victoria Lavalink v4 wrapper for Discord.NET (no license stated, ideas only; ISRC/artwork/plugin info, stats, route…
* Voice channel management - use for practical guidance for voice channel management work
* Voice State Tracking - use for voice XP/anti-AFK, mute/deaf checks, channel move events, no farming in AFK channel
* Wavelink client - use for wavelink 3 Lavalink client for discord.py (MIT, Lavalink v4 REST, autoplay/recommendations, LavaSrc/SponsorBlock plugin support, typed).…
* Webhook Security - use for webhook URL is a secret; rotate if leaked, validate payloads, rate limit, never commit URLs
* WildBeast framework patterns - use for reference for TheSharks/WildBeast multifunctional Discord bot framework (TypeScript, Docker, extendable command system, per-server…
* zentirog-bot-builder - use for zentirog Discord Bot Builder (@zentirog), ticket button demo. Verify export/pricing/permissions
* Zerio music bot patterns - use for reference for ZerioDev/Music-bot (GPL-3.0, discord.js + discord-player, DJ mode, spotifyBridge, button player, 60+ languages incl…

### Music & Audio (69) — `music-audio/`

* Ai Advanced Voice Agent Latency - use for ai Advanced Voice Agent Latency: streaming STT/TTS; barge-in; endpointing; filler phrases sparing
* Ai Voice Agent Design - use for practical guidance for ai voice agent design work
* Animation direction — decide before the first frame - use for direct code-drawn animations like a film director — decide movement, light, camera, sound before the first frame. From @varunmahaan_…
* Article Writing - use for write articles, guides, blog posts, tutorials, newsletter issues, and other long-form content in a distinctive voice derived from…
* Artwork Cache - use for pillow card render cache, any font/symbol (Telugu etc), fallback thumbnail, render off playback path
* Audio Filters/FX - use for bassboost/nightcore/8D presets as buttons, active highlight, reset Off, volume normalization
* Autoplay/Radio - use for seed from history, avoid repeats, stop on empty channel, user toggle
* Benchmark Methodology - use for use after competitive-platform-analysis has produced a tiered competitor set. Scores each competitor across nine weighted dimensions…
* Brand - use for brand voice, visual identity, messaging frameworks, asset management, brand consistency. Activate for branded content, tone of voice,…
* Brand Voice - use for build a source-derived writing style profile from real posts, essays, launch notes, docs, or site copy, then reuse that profile across…
* Clarify voice and speak requests before building - use for name the possible meanings before you build when the user says speak voice or listening is not working
* Code animation frame capture - use for animation as web page code captured frame by frame, styles low-poly/stick/3D. Source @varunmahaan_. Decide movement/light/camera/sound first
* Crossfade - use for volume fade between tracks, gapless limits of Lavalink, disable for live streams
* Devops Advanced Vps Resource Sizing - use for devops Advanced Vps Resource Sizing: RAM per bot; Lavalink heap; swap caution; disk log rotation
* Ducking & Announcer - use for lower volume for announcements, restore after, TTS voice choice, no overlap spam
* fal.ai Media Generation - use for unified media generation via fal.ai MCP — image, video, and audio. Covers text-to-image (Nano Banana), text/image-to-video (Seedance,…
* Freefall voice agent - use for open-source Skydive-like voice control on own Mac, hold key talk. Source @varunmahaan_
* Humanizer skill - use for remove AI writing tells, sound like user. Sources @emricbuilds @iamraj4u_
* Invoice and collect payment in India - use for practical guidance for invoice and collect payment in india work
* Lavalink Advanced Artwork Fallback Chain - use for lavalink Advanced Artwork Fallback Chain: track art; album art; generated card; blurred background cache
* Lavalink Advanced Autoplay Seed Quality - use for lavalink Advanced Autoplay Seed Quality: seed from last tracks; genre drift guard; skip feedback; autoplay off switch
* Lavalink Advanced Lyrics Provider Fallback - use for lavalink Advanced Lyrics Provider Fallback: synced vs plain; provider timeout; copyright snippet limits; no-lyrics state
* Lavalink Advanced Node Auth Rotation - use for lavalink Advanced Node Auth Rotation: password rotation steps; env update; zero-downtime node swap; never file the password
* Lavalink Advanced Node Load Balancing - use for lavalink Advanced Node Load Balancing: least-loaded node; region latency; penalty scoring; failover hysteresis
* Lavalink Advanced Playlist Import Limits - use for lavalink Advanced Playlist Import Limits: batch resolve; partial failures; cap playlist size; progress message edit
* Lavalink Advanced Queue Persistence - use for lavalink Advanced Queue Persistence: save queue on restart; restore position; stale track cleanup; opt-in only
* Lavalink Advanced Requester Fairness - use for lavalink Advanced Requester Fairness: round-robin requesters; skip-vote rules; DJ role override; queue limits per user
* Lavalink Advanced Search Result Ranking - use for lavalink Advanced Search Result Ranking: official audio preference; duration sanity; live/cover demotion; duplicate detection
* Lavalink Advanced Seek And Position - use for lavalink Advanced Seek And Position: seek accuracy; position polling; lyrics offset; live-stream no-seek
* Lavalink Advanced Timescale Effects - use for lavalink Advanced Timescale Effects: nightcore/slowed params; pitch vs speed; effect stacking order; reset path
* Lavalink Advanced Track Load Failures - use for lavalink Advanced Track Load Failures: LOAD_FAILED handling; retry alternate source; user-facing error; no queue burn
* Lavalink Advanced Voice Region Issues - use for lavalink Advanced Voice Region Issues: RTC region lag; packet loss signs; reconnect vs move; user guidance
* Lavalink Advanced Volume Normalisation - use for lavalink Advanced Volume Normalisation: loudness per source; volume caps; ducking interplay; user volume memory
* Lavalink lavadsp fork - use for reference for melike2d/2d-archive lavalink fork (MIT, archived, lavadsp extra audio filters, IP rotation config warning). Historical;…
* Lavalink Node Failover - use for lavalink Node Failover: Multiple nodes; reconnect; queue preserve; clear error if no node
* Lavalink Node Healthcheck - use for /version auth check, reconnect backoff, clear 'music service not connected' error, no cards when node down
* Lavalink plugins - use for practical guidance for lavalink plugins work
* Lavalink server - use for official Lavalink server reference (lavalink-devs/Lavalink, MIT, Java 17+, Lavaplayer+Koe, DAVE, plugins, REST API, stats/load…
* Lavalink Session Resume - use for resume key, queue persistence, track position restore, avoid duplicate now-playing cards
* Lavalink v4 Setup - use for lavalink v4 Setup: Node config; plugins LavaSrc/SponsorBlock; password env only; health 401 check
* Lavalink4NET patterns - use for reference for Lavalink4NET .NET Lavalink wrapper (MIT, node clustering/load balancing, caching, custom players, voting queue,…
* librosa — audio analysis & beat tracking - use for librosa reference — Python audio/music analysis; beat tracking and onset detection so video cuts/transitions land exactly on the beat.…
* localagent-voice-wake-word-local - use for practical guidance for localagent-voice-wake-word-local work
* Lyrics Sync - use for timestamped lyrics, fallback plain, copyright-aware display, cache
* Motion Design Principles - use for ease, anticipation, follow-through, one bright spot, camera start/end/why, sound for big moves, one silence
* Music Autoplay - use for music Autoplay: Related tracks; loop modes; skip votes; DJ permissions
* Music Filters FX - use for music Filters FX: Bass/nightcore/8D buttons; active state; Lavalink filter limits
* Music Queue Design - use for music Queue Design: One edited player message; card only after track start confirmed; max failures
* Music Search Resolution - use for source prefixes, fallback search, duration/live filter, confirm track start before card
* OpenUltron — voice AI assistant for PC - use for openUltron free voice AI assistant for Windows PC reference — wake word, orb HUD, PC control, free NVIDIA/OpenRouter brain. For the…
* OpenWhispr (replaces Wispr Flow) - use for openWhispr — free Wispr Flow alternative: hotkey voice typing into any app, local Whisper/Parakeet offline or BYOK cloud. Reference only
* Oracle Free VPS Hosting - use for always Free ARM, idle reclaim warning, keep utilized, Coolify/bots/Lavalink candidate, signup only with go-ahead
* Performance Advanced Lavalink Latency - use for performance Advanced Lavalink Latency: node region; buffer settings; source load time; skip responsiveness
* Pipecat — AI voice agent - use for practical guidance for pipecat — ai voice agent work
* Playlist Import - use for spotify/YouTube playlist limits, partial failure report, deduplicate, async load with progress
* Queue Fairness - use for per-user limits, vote skip, DJ role, shuffle without losing current track
* Regex-Vs-LLM-Structured-Text - use for decision framework for parsing structured text (quizzes, forms, invoices, receipts
* replica-brand - use for names and rebrands an app clone so it is the user's own: name candidates with the trademark, domain, store and handle checks to run, a…
* Spotify via LavaSrc - use for client secret env only + rotate if exposed, ISRC matching, mirror search fallback
* Spotify YouTube Sources - use for spotify YouTube Sources: Source reliability test; secret rotation; no refresh token in files
* Taste - use for creative-direction layer for music videos and short-form edits in the angelcore /
* tasteskill 2.5 - use for tasteskill 2.5.1, the anti-slop frontend skill. Builds professional company websites at the level of figma.com and x.ai: plain copy in a…
* Video Advanced Audio Loudness - use for video Advanced Audio Loudness: LUFS targets reels/YouTube; true peak ceiling; music duck under voice; noise reduction limits
* Video Audio Mixing - use for practical guidance for video audio mixing work
* Videodb - use for ingest, index, search, edit, and monitor video and audio with the VideoDB Python SDK
* VoiceStudio (replaces ElevenLabs) - use for voiceStudio — fully local ElevenLabs alternative: voice cloning, voice design, video dubbing, dictation, transcription in 646 languages.…
* Wavelink Player Lifecycle - use for connect/move/disconnect cleanup, voice state, empty-channel timeout, one edited player message
* Web Advanced Print Stylesheet - use for web Advanced Print Stylesheet: print invoice/poster; hide nav; page breaks; QR print size
* YouTube Source Reliability - use for oAuth/refresh token env only, PO token issues, fallback sources, never store tokens in files

### Security & Bug Hunting (281) — `security-bug-hunting/`

* 5 Claude Plugins (reel reference) - use for 1. Ponytail — forces simplest solution, saves tokens. Apply principle: simplest working fix first. 2. Agent Reach — research access…
* 70 Claude plugins guide - use for curated plugins/skills/integrations categories design/marketing/dev/productivity/security/docs/infra/memory/data. Source @shwetacreates.…
* A11Y-Debugging - use for uses Chrome DevTools MCP for accessibility (a11y) debugging and auditing based on
* Accessibility - use for design, implement, and audit accessible UI to WCAG 2.2 Level AA across Web, iOS
* Accessibility Engineering - use for audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations found. Use when auditing a page or component for…
* Adapted from - use for "Apply when debugging. Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the…
* Agent Introspection Debugging - use for structured self-debugging workflow for AI agent failures using capture, diagnosis, contained recovery, and introspection reports. Use…
* Agent-Architecture-Audit - use for full-stack diagnostic for agent and LLM applications. Audits the 12-layer agent stack
* Agent-Security-Hardening - use for security hardening guidance for AI agent frameworks that process untrusted content
* Agentic-Actions-Auditor - use for audits GitHub Actions workflows for security vulnerabilities in AI agent integrations
* Agents-Sdk - use for build, debug, or review Cloudflare Agents SDK applications using the agents package
* Ai Advanced Human In Loop Design - use for ai Advanced Human In Loop Design: approve before send/pay/delete; exact-text approval; undo windows; audit trail
* Ai Advanced Mcp Server Security - use for ai Advanced Mcp Server Security: tool allowlist; path sandbox; read vs write tools; confirm destructive
* AI Agents for Beginners — Microsoft course - use for microsoft's free 18-lesson AI Agents course (MIT, ~84K stars) — design patterns, tool use, agentic RAG, multi-agent, memory, MCP/A2A,…
* Ai Function Calling Security - use for practical guidance for ai function calling security work
* Ai Prompt Injection Defense - use for practical guidance for ai prompt injection defense work
* AI-Bug-Triage - use for aI-Bug-Triage workflow and best practices
* AI-LLM-Agent-Security - use for assess authorized LLM applications, RAG systems, AI agents and tool integrations for
* AI-Threat-Testing - use for offensive AI security testing and exploitation framework. Systematically tests LLM
* Android security checklist - use for practical guidance for android security checklist work
* Android-Application-Security - use for assess authorized Android applications and devices for insecure storage, platform
* API Authorization Testing - use for 401/403 unauthenticated, role matrix, mass assignment, excessive data exposure, pagination limits
* API-Security - use for aPI security testing - GraphQL, REST API, WebSocket, and Web-LLM attack
* API-Security-Testing - use for security-test a REST, GraphQL, or gRPC API with Strix — autonomous agents that
* Application-Security-Testing - use for application security testing (AppSec) across a whole product with Strix — decide which
* Arena audit workflow - use for practical guidance for arena audit workflow work
* Artifacts - use for build, debug, or review code that uses Cloudflare Artifacts, Git-compatible versioned
* Atheris - use for sets up and runs Atheris, the coverage-guided Python fuzzer built on libFuzzer. Covers
* Audit report writing - use for practical guidance for audit report writing work
* Audit-Context-Building - use for understand a codebase before looking for bugs in it - what each function assumes
* Audit-Prep-Assistant - use for prepares codebases for security review using Trail of Bits' checklist. Helps set review
* Auth Bypass Testing - use for direct route access, session fixation, logout invalidation, password reset flow, MFA bypass checks on own app
* Authentication - use for authentication security testing - auth bypass, JWT attacks, OAuth flaws, password
* Automation-Audit-Ops - use for evidence-first automation inventory and overlap audit workflow for ECC. Use when the
* Backend Advanced Api Filtering Safety - use for backend Advanced Api Filtering Safety: allowlist fields; operator injection guard; max page size; index-backed filters
* Backend Advanced Audit Log Design - use for backend Advanced Audit Log Design: who/what/when/before-after; append-only; tamper evidence; privacy retention
* Backend Advanced Search Relevance - use for backend Advanced Search Relevance: Postgres FTS ranking; trigram fuzzy; synonyms; zero-result suggestions
* Backend Audit Trail - use for practical guidance for backend audit trail work
* Backend Auth Session Design - use for practical guidance for backend auth session design work
* Better Auth — auth framework for TypeScript - use for better Auth — TypeScript authentication/authorization framework, Auth0/Clerk alternative for the project's dashboards and websites.…
* Brownfield-Retrospective - use for run the ECC engineering process retroactively against an existing project slice. Audit
* Browser Testing with DevTools - use for tests in real browsers via Chrome DevTools MCP. Use when building or debugging anything that runs in a browser. Use when you need to…
* Bug Advanced Bisect Regression - use for bug Advanced Bisect Regression: git bisect script; good/bad bounds; flaky guard repeats; fix commit identification
* Bug Advanced Log Correlation Ids - use for bug Advanced Log Correlation Ids: request ID through logs; bot interaction ID; dashboard+bot trace; user report matching
* Bug Advanced Minimal Repro - use for bug Advanced Minimal Repro: strip to smallest case; seed data; version pin; expected vs actual
* Bug Fixing Workflow - use for bug Fixing Workflow: Confirm bug; failing test; smallest fix; run related+full tests
* Bug Hunting - use for bug Hunting: Reproduce first; narrow scope; bisect; check logs/state
* Bug Report Triage - use for reproduce, severity, impact, affected versions, fix + regression test, credit reporter
* Bug-Reproduction - use for bug-Reproduction workflow and best practices
* Bulk Skill Install From Github - use for restate the purpose the user named, such as security, testing, or the stack their
* Chrome-Devtools - use for uses Chrome DevTools via MCP for efficient debugging, troubleshooting and browser
* Ci-Security-Scanning-With-Strix - use for add security scanning to CI/CD with Strix — GitHub Actions, GitLab CI, or any pipeline
* Cicd-Supply-Chain-Security - use for assess authorized source repositories, CI/CD workflows, build runners, artifacts
* Clerk — hosted authentication - use for clerk hosted authentication reference — prebuilt sign-in/sign-up, social login, passwordless, MFA. Alternative to Better Auth when the…
* Click-Path-Audit - use for trace every user-facing button/touchpoint through its full state change sequence to find
* Cloud-Containers - use for cloud and container security testing - AWS, Azure, GCP, Docker, and Kubernetes
* Cloud-Security-Assessment - use for assess explicitly authorized AWS, Microsoft Azure and Google Cloud environments for
* Cloudflare Pages Deploy - use for cloudflare Pages Deploy: Build output; env server-side; preview auth same as prod; allow prompts warn
* Cloudflare Security Audit skill - use for cloudflare security-audit-skill — coding-agent skill for multi-phase security audits with independently verified, machine-readable…
* Code Audit Checklist - use for code Audit Checklist: Auth; input; DB scoping; races
* Code-Security - use for security guidelines for writing secure code. Use when writing code, reviewing code for
* Codeql - use for codeql workflow and best practices
* CodeRabbit - use for aI code review bugs/security before commit. Sources @shaheer__build @iamraj4u_
* Command Injection Defense - use for no shell string concat, arg arrays, allowlist commands, sandbox media tools like ffmpeg
* Container-Security - use for assess authorized container images, registries and runtimes for vulnerable packages
* Contract-First - use for coordinate frontend/backend or service-to-service work through one authoritative
* Cookie-Debugging - use for uses Chrome DevTools MCP for inspecting, debugging, and testing cookies, session
* Cross-Platform-Mobile-Security - use for assess authorized Flutter, React Native, .NET MAUI and other cross-platform mobile
* Cvss-Scoring - use for produces CVSS v4.0 vector strings from plain-text vulnerability descriptions by
* Dashboard Auth Password - use for dashboard Auth Password: Server-side hash scrypt/bcrypt; timing-safe; brute brake; secure cookie
* Dast-Ffuf - use for dast-Ffuf workflow and best practices
* Dast-Nuclei - use for dast-Nuclei workflow and best practices
* Dast-Zap - use for dast-Zap workflow and best practices
* Database Race Debug - use for database Race Debug: Transactions; FOR UPDATE; SKIP LOCKED; unique violations
* Database-Security-Assessment - use for assess authorized PostgreSQL, MySQL/MariaDB, Microsoft SQL Server, MongoDB
* Debug-Optimize-Lcp - use for guides debugging and optimizing Largest Contentful Paint (LCP) using Chrome
* Debugging and Error Recovery - use for guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday broke, behavior doesn't match…
* Dependency Vulnerability Audit - use for npm audit/pip-audit, pin versions, remove unused, check install scripts, update plan
* Design-System Affaan - use for generate a design system from an existing codebase or audit one for visual
* Devops Advanced Disaster Recovery Rto Rpo - use for devops Advanced Disaster Recovery Rto Rpo: define RTO/RPO; runbook steps; contact list; practice restore
* Devops Advanced Gitops Basics - use for devops Advanced Gitops Basics: desired state in git; reconciler; drift detection; secrets sealed
* Devops Advanced Log Retention Cost - use for devops Advanced Log Retention Cost: log levels in prod; sampling debug; retention tiers; secret scrubbing in logs
* Devops Advanced Vercel Env Scopes - use for devops Advanced Vercel Env Scopes: production vs preview env; secret rotation redeploy; build vs runtime vars; no NEXT_PUBLIC secrets
* Dfir - use for digital forensics and incident response - Windows event log analysis, PCAP forensics
* Differential-Review - use for performs security-focused differential review of code changes. Adapts analysis depth
* Doc-Coauthoring - use for guide users through a structured workflow for co-authoring documentation. Use when
* Documentation Governance Router - use for route broad documentation-governance requests to existing ECC skills and run an opt-in, read-only audit of mapped documentation roles,…
* Durable-Objects - use for build, debug, or review Cloudflare Durable Objects code for persistent state and
* ECC Skill Contribution Review Packet - use for prepare an ECC skill contribution for review by organizing repository, install-surface, cross-harness, validation, security, and commit…
* Engagement-Scoping - use for establish and verify written authorization, target allowlists, exclusions, test limits, and
* Esports Advanced Dashboard Ops Roles - use for esports Advanced Dashboard Ops Roles: management-only access; password hygiene; audit who edited; session expiry
* Esports Advanced Idp Security - use for esports Advanced Idp Security: ID/password only to IGLs; channel lock after start; leak response; rotate room
* File Upload Security - use for type/size validation server-side, random names, no execute, virus scan, signed URLs, SS image handling
* Find unplanned issues - use for 'Audit and clean the Remotion GitHub masterplan hierarchy. Use when finding open issues that lack a masterplan ancestor, identifying…
* Find-Security-Vulnerabilities-In-Code - use for find security vulnerabilities in a codebase or repository with Strix — a white-box AI
* Firebase-Apk-Scanner - use for scans Android APKs for Firebase security misconfigurations including open databases
* Firecrawl - use for scrape websites/brand assets/competitor research. Respect robots/terms, own/authorized or public only
* Firewall-Review - use for evidence-safe firewall ruleset audit reference specification — 22 documented detector
* Fix-Security-Vulnerabilities-With-Strix - use for fix security vulnerabilities found by a Strix pentest (open-source CLI or app.strix.ai
* Flaky Test Debug - use for flaky Test Debug: Timing; order dependence; shared state; standalone vs suite
* Forensics-Osquery - use for forensics-Osquery workflow and best practices
* Fp-Check - use for systematically verifies suspected security bugs to eliminate false positives, producing a
* Fuzzing Basics - use for input fuzz parsers/APIs on own code, crash capture, minimize case, fix root cause
* Fuzzing-Dictionary - use for builds and applies fuzzing dictionaries so a fuzzer can produce the keywords, magic
* Fuzzing-Obstacles - use for patches past the barriers that stop a fuzzer making progress — checksum and hash
* gap-backup-disaster-recovery - use for practical guidance for gap-backup-disaster-recovery work
* GitHub Actions CI - use for gitHub Actions CI: Test on push; secret scan; build artifact; no secrets in logs
* Hackerone - use for hackerOne bug bounty automation - parses scope CSVs, deploys parallel pentesting
* Identity-Security-Assessment - use for assess authorized enterprise identity providers and federation systems for
* Impeccable - use for "Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native…
* Implement-Patch - use for a confirmed local bug needs an invariant-level fix, variant search, tests, and
* Incident Response Playbook - use for contain, rotate secrets, preserve logs, communicate, postmortem, no blame
* Injection - use for injection vulnerability testing - SQL, NoSQL, OS Command, SSTI, XXE, and
* Inspect-In-Devtools - use for use this skill to connect to the Chrome DevTools UI for interactive debugging, UI/UX
* Instagram Agent Skill - use for 13 Claude skills that run an Instagram account — reels off 26 scored hook formulas, viral research, caption linter, humanizer, profile…
* JWT Security - use for alg confusion, expiry, audience/issuer, secret strength, revocation strategy, never store sensitive in payload
* Kubernetes-Security - use for assess authorized Kubernetes and managed clusters for API server, identity, RBAC
* Linux-Host-Security - use for assess authorized Linux servers and workstations for patch, identity, privilege, service
* LLM-Security - use for security guidelines for LLM applications based on OWASP Top 10 for LLM 2025. Use
* localagent-bug-hunting-agent-loop - use for practical guidance for localagent-bug-hunting-agent-loop work
* Log Management - use for structured logs, no secrets/PII, rotation, error alerts (GlitchTip/Sentry scrubbed)
* Login auth 20 mistakes - use for oTP rate limit/expiry/response leak, enumeration, lockout, frontend-only check, JWT secret/verify, localStorage token, refresh rotation,…
* Managed-Pentesting-With-Strix - use for run a managed pentest of a web app, API, repository, or local workspace on the
* Marketing Skills — index (53 skills, one folder) - use for index of Corey Haines' 53 marketing agent skills — CRO, copywriting, SEO, analytics, ads, growth. One index skill, not 53 folders. Use…
* MCP Server Building - use for mCP Server Building: Tools schema; auth; read-only default; rate limits
* MCP Server Patterns - use for build MCP servers with Node/TypeScript SDK — tools, resources, prompts, Zod validation, stdio vs Streamable HTTP. Use Context7 or…
* Memory-Leak-Debugging - use for diagnoses and resolves memory leaks in JavaScript/Node.js applications. Use when a
* Mobile Biometric Auth - use for practical guidance for mobile biometric auth work
* Mobile-Security - use for mobile application security testing (Android + iOS) mapped to OWASP
* Neon - use for overview of Neon, a complete set of cloud backend primitives around Lakebase Postgres: Auth, Object Storage, Functions, the AI Gateway,…
* Neon Auth - use for add authentication to a new app. Use for "add auth", "add login", Neon Auth (Managed Better Auth), identity routing, sign-up, sign-in,…
* Network-Infrastructure-Security - use for review authorized routers, switches, firewalls, VPNs, DNS, network management and
* Network-Service-Enumeration - use for inventory ports and service metadata on explicitly authorized IP addresses using
* Next.js Dashboard - use for next.js Dashboard: App router; server auth; mobile 375px check; animated flow visible
* No comments - use for remove code comments that explain or defend Remotion's own code, keeping only comments about external systems we cannot change (browser…
* Notification History Triage - use for notification History Triage: 30-min dedupe; autopay excluded silently; no OTP/secrets; never claim complete
* OpenSEO (replaces Semrush) - use for openSEO — MIT Semrush/Ahrefs alternative: keyword research, rank tracking, backlinks, site audits, AI visibility, MCP server for agents.…
* Osint - use for open-source intelligence gathering - company repository enumeration, secret
* OWASP-Top-10-Testing - use for test an application against the OWASP Top 10 with Strix — autonomous AI agents
* Package zips without leaking secrets - use for list every file that will enter the zip and read each configuration file that can hold a secret before you build it
* Passive-Reconnaissance - use for organize low-impact asset discovery for explicitly authorized domains, validate every
* Penetration-Testing-With-Strix - use for pentest a web app, API, codebase, repository, URL, domain, or IP with Strix
* Pentest Scope & Authorization - use for only own/authorized targets, written scope, no destructive/brute-force, stop conditions, report responsibly
* Pentest-Engagement - use for run a professional penetration engagement OR a network vulnerability scan from a
* Permission Bug Debug - use for permission Bug Debug: Role hierarchy vs permissions; channel overwrites; effective permissions_for checks
* PocketBase — realtime backend in 1 file - use for pocketBase — open-source realtime backend in one file (SQLite, auth, files, admin UI). Firebase alternative for the project's…
* PostHog - use for product analytics, bug/funnel drop-off detection. Privacy: no personal data without consent
* Production-Audit - use for local-evidence production readiness audit for shipped apps, pre-launch reviews
* Productivity Advanced Weekly Review - use for productivity Advanced Weekly Review: open loops capture; project next actions; calendar audit; say-no list
* Property-Based-Testing - use for writes, reviews, and debugs property-based tests — Hypothesis, fast-check, proptest
* Prove-Patch - use for a local security patch commit needs independent scoped and three-arm
* Qa Advanced Accessibility Audit Flow - use for qa Advanced Accessibility Audit Flow: keyboard-only pass; screen reader spot; contrast check; focus order
* Qa Advanced Bug Severity Triage - use for qa Advanced Bug Severity Triage: blocker/major/minor; data-loss first; workaround note; fix order
* Qa Bug Report Quality - use for practical guidance for qa bug report quality work
* Qa Security Test Cases - use for practical guidance for qa security test cases work
* Race Condition Security - use for double-spend/double-divide/duplicate registration; atomic transitions, unique constraints, locks per entity
* Railway/Render/Fly Hosting - use for free tier limits verify live, sleep/cold start, persistent disk, env secrets, cost alerts
* Recon-Nmap - use for recon-Nmap workflow and best practices
* Reconnaissance - use for domain assessment and web application mapping - subdomain discovery, port
* Regression Testing - use for regression Testing: Lock fixed bug with test; run suite before/after; flake handling standalone rerun
* Remote control agent - use for claude works on Mac mini, jobs from phone, prevent sleep setup. Source @varunmahaan_. Security: own machine only, approval for sends/deletes
* replica-architect - use for plans the stack, database schema and API for an app clone, from the recon map replica-recon wrote. Picks boring, managed tech, turns the…
* replica-backend - use for builds the backend of an app clone: auth, database migrations and access rules, payments with Stripe, email, background jobs and…
* replica-build - use for rebuilds an app screen by screen from the recon map: app shell first, then the core flow as a vertical slice, then every screen with all…
* replica-recon - use for reverse-engineers any app into a recon map: screen inventory, user flows, component list, inferred data model and a feature matrix, from…
* replica-test - use for clicks through every flow of an app clone and tests it for bugs: a test plan generated from the recon flows with happy paths and edge…
* Report progress on long jobs without going silent - use for treat a delegated build, test run, audit, install, or migration that will take more than a few minutes as a long run that needs its own…
* Report-Authoring - use for create complete, evidence-backed penetration-test reports with executive summaries
* Report-Quality-Assurance - use for perform a pre-delivery quality review of security reports for evidence accuracy, scope
* Reproduce-Bug - use for a named runtime or compiler bug in a local repository needs independent
* Run an external model audit and re-check with your own tools - use for run the external check yourself when you can reach the site or model, instead of handing the user a prepared prompt file to copy and…
* Sast-Bandit - use for sast-Bandit workflow and best practices
* Secret Management Env - use for secret Management Env: Env only; rotate exposed; placeholders in zip; never chat/file tokens
* Secret Scanning - use for rg filename-only scans, gitleaks-style patterns, rotate exposed, placeholders in zips, .env excluded
* Secrets rotation - use for practical guidance for secrets rotation work
* Secrets-Gitleaks - use for secrets-Gitleaks workflow and best practices
* sectool-auth-session-audit - use for practical guidance for sectool-auth-session-audit work
* sectool-business-logic-audit - use for practical guidance for sectool-business-logic-audit work
* sectool-codeql-queries - use for practical guidance for sectool-codeql-queries work
* sectool-dns-security-checks - use for practical guidance for sectool-dns-security-checks work
* sectool-ffuf-fuzzing-defense - use for practical guidance for sectool-ffuf-fuzzing-defense work
* sectool-file-upload-audit - use for practical guidance for sectool-file-upload-audit work
* sectool-gitleaks-secret-scan - use for practical guidance for sectool-gitleaks-secret-scan work
* sectool-http-header-audit - use for practical guidance for sectool-http-header-audit work
* sectool-idor-audit-method - use for practical guidance for sectool-idor-audit-method work
* sectool-oauth-security-audit - use for practical guidance for sectool-oauth-security-audit work
* sectool-owasp-zap-basics - use for practical guidance for sectool-owasp-zap-basics work
* sectool-pentest-report-writing - use for practical guidance for sectool-pentest-report-writing work
* sectool-semgrep-static-analysis - use for practical guidance for sectool-semgrep-static-analysis work
* sectool-xss-defense-testing - use for practical guidance for sectool-xss-defense-testing work
* Security Advanced Api Key Scoping - use for security Advanced Api Key Scoping: per-key scopes; key prefix identification; rotation overlap; usage alerts
* Security Advanced Bot Permission Least Privilege - use for security Advanced Bot Permission Least Privilege: invite scope minimal; no Administrator default; channel overrides; role position
* Security Advanced Broken Access Control - use for security Advanced Broken Access Control: horizontal vs vertical; force browse admin routes; API object ownership; test two accounts
* Security Advanced Business Logic Abuse - use for security Advanced Business Logic Abuse: negative quantities; coupon stacking; price tampering client-side; workflow skipping
* Security Advanced Clickjacking Frames - use for security Advanced Clickjacking Frames: X-Frame-Options/CSP frame-ancestors; dashboard embedding policy; test iframe embed
* Security Advanced Cookie Prefixes - use for security Advanced Cookie Prefixes: __Host- prefix; Secure HttpOnly SameSite; cookie scope path/domain; session rotation
* Security Advanced Csp Rollout - use for security Advanced Csp Rollout: report-only first; nonce scripts; inline handler removal; violation reports
* Security Advanced Enumeration Defense - use for security Advanced Enumeration Defense: uniform errors; timing side channels; forgot-password responses; ID predictability
* Security Advanced File Download Traversal - use for security Advanced File Download Traversal: path canonicalisation; allowlist IDs; content-disposition; symlink guard
* Security Advanced Mass Assignment - use for security Advanced Mass Assignment: allowlist update fields; role/isAdmin injection; DTO mapping; test extra fields
* Security Advanced Mfa Recovery Codes - use for security Advanced Mfa Recovery Codes: hashed recovery codes; regeneration; MFA reset identity proof; admin MFA policy
* Security Advanced Oauth Pkce Flow - use for security Advanced Oauth Pkce Flow: authorization code+PKCE; state/nonce; redirect URI exact match; token storage
* Security Advanced Open Redirect - use for security Advanced Open Redirect: returnUrl validation; allowlist hosts; protocol-relative URLs; login flow abuse
* Security Advanced Password Reset Flow - use for security Advanced Password Reset Flow: token expiry single-use; no account enumeration; rate limit; invalidate sessions
* Security Advanced Prototype Pollution - use for security Advanced Prototype Pollution: __proto__ keys JSON; merge library risks; Object.create null; input key filtering
* Security Advanced Race Toctou - use for security Advanced Race Toctou: check-then-act gaps; atomic updates; unique constraints; slot/registration races
* Security Advanced Rate Limit Bypass - use for security Advanced Rate Limit Bypass: IP rotation limits; account+IP combo; header spoofing XFF; distributed counters
* Security Advanced Sql Parameterisation Audit - use for security Advanced Sql Parameterisation Audit: grep string-built queries; ORM raw escapes; order-by allowlist; second-order injection
* Security Advanced Ssrf Allowlist Design - use for security Advanced Ssrf Allowlist Design: URL allowlist; DNS rebinding; metadata IP block; redirect revalidation
* Security Advanced Xss Context Encoding - use for security Advanced Xss Context Encoding: HTML vs attribute vs JS context; DOM clobbering; sanitiser config; CSP backup
* Security Advanced Zip Slip Extraction - use for security Advanced Zip Slip Extraction: entry path checks; absolute paths; symlinks in zip; size/ratio bombs
* Security and Hardening - use for hardens code against vulnerabilities. Use when auditing an input handler for vulnerabilities, when handling user input, authentication,…
* Security Audit Logging - use for practical guidance for security audit logging work
* Security Clickjacking Defense - use for practical guidance for security clickjacking defense work
* Security Code Review Checklist - use for practical guidance for security code review checklist work
* Security Container Hardening - use for practical guidance for security container hardening work
* Security Cors Configuration - use for practical guidance for security cors configuration work
* Security Dependency Supply Chain - use for practical guidance for security dependency supply chain work
* Security Headers & CSP - use for cSP, HSTS, X-Frame-Options/frame-ancestors, nosniff, Referrer-Policy; test report-only first
* Security Kubernetes Rbac - use for practical guidance for security kubernetes rbac work
* Security Mfa Implementation - use for practical guidance for security mfa implementation work
* Security Password Hashing - use for practical guidance for security password hashing work
* Security Privacy Gdpr Basics - use for practical guidance for security privacy gdpr basics work
* Security Rate Limit Design - use for practical guidance for security rate limit design work
* Security Review Skill - use for security review checklist and patterns for adding authentication, handling user input, managing secrets, creating API endpoints, or…
* Security Secrets Vault - use for practical guidance for security secrets vault work
* Security Secure Sdlc - use for practical guidance for security secure sdlc work
* Security Session Fixation - use for practical guidance for security session fixation work
* Security Threat Modelling - use for practical guidance for security threat modelling work
* Security-Bounty-Hunter - use for hunt for exploitable, bounty-worthy security issues in repositories. Focuses on remotely
* Security-Evidence-Retesting - use for manage defensible security assessment evidence, finding validation, remediation
* Security-Lab-Management - use for design, build, operate and retire isolated penetration-testing laboratories with explicit
* Security-Reporting - use for coordinate the end-to-end security reporting workflow from validated findings and
* Security-Scan - use for scan your Claude Code configuration (.claude/ directory) for security vulnerabilities
* Security-Testing - use for security-Testing workflow and best practices
* Semgrep - use for run Semgrep static analysis scans and create custom detection rules. Use when
* Semgrep-Rule-Creator - use for creates custom Semgrep rules for detecting security vulnerabilities, bug patterns, and
* Semgrep-Rule-Variant-Creator - use for creates language variants of existing Semgrep rules. Use when porting a Semgrep rule
* Seo - use for audit, plan, and implement SEO improvements across technical SEO, on-page
* SEO audit - use for sEO audit checklist for the project's public sites — meta, OG, sitemap, robots, alt text, mobile, speed; respect noindex when he wants a…
* Seo Technical Audit - use for practical guidance for seo technical audit work
* Session Cookie Security - use for secure+HttpOnly+SameSite, expiry, rotation after login, server-side invalidation on logout
* shadcn/ui - use for manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces.…
* Shannon — AI pentester - use for practical guidance for shannon — ai pentester work
* Source-Code-Scanning - use for security-focused source code review and SAST. Scans for vulnerabilities (OWASP Top
* Source-Code-Security-Review - use for review an explicitly authorized source repository for insecure code patterns, vulnerable
* Source-Driven Development - use for grounds every implementation decision in official documentation. Use when you want to verify an approach against the official docs…
* Spring Security Basics - use for practical guidance for spring security basics work
* SQL Injection Defense - use for parameterized queries only, ORM raw query audit, least-privilege DB user, error messages generic
* Strix — AI penetration testing - use for practical guidance for strix — ai penetration testing work
* Subdomain Takeover Check - use for dangling DNS CNAME to deleted services, audit records before pointing domains
* supabase - use for open-source Firebase alternative: Postgres, auth, storage, realtime. Note the project now prefers Neon
* Supply-Chain-Risk-Auditor - use for audits a project's dependencies for supply-chain risk: version-matched advisories for
* Systematic Debugging - use for encountering any bug, test failure, or unexpected behavior, before proposing fixes
* Techstack-Identification - use for oSINT-based technology stack identification. Routes to 6 domain sub-skills (frontend
* Test Collaboration Governance - use for "Inventory and govern a project's test assets. Connect requirements, business rules, risks, bugs, and cross-boundary contracts to stable…
* Test-Driven Development (TDD) - use for implementing any feature or bugfix, before writing implementation code
* Test-Driven Development Workflow - use for use this skill when writing new features, fixing bugs, or refactoring code. Enforces test-driven development with 80%+ coverage…
* the project Agent Testers — persona testers, the project style - use for clean-room rebuild inspired by pierridotite/mobile-agent-testers (MIT). No code or text copied; the idea only: many AI testers, each…
* Tls-Configuration-Review - use for review the TLS posture of explicitly authorized services, including protocol versions
* Validate-Bug - use for a bug PoC package needs an independent rerun and judgment before
* Variant-Analysis - use for hunts for the other instances of a bug already found — the variants of one root cause
* Vercel Env & Domains - use for env per environment, no secrets in frontend vars, deployment protection, rollback
* Vibe code security 19 - use for hide keys/env, admin routes, auth, own-data access, sanitize, XSS, rate limit, endpoints, CORS, headers, debug off, updates, exposed…
* vibe-coding-workflow-5step - use for 5-step vibe coding workflow for production website (@parasmadan.in): toolkit incl Heygen. Adapt with tests/security checklist, not blind…
* Visual Mode - use for guidance for working on Remotion Studio Visual Mode, sequence identity, node paths, symbolicated stacks, override IDs, and hot reload…
* Vulnerability-Assessment - use for run carefully selected, reviewed vulnerability detection templates against explicitly
* Vulnerability-Triage-Brocards - use for vulnerability-Triage-Brocards workflow and best practices
* Web Advanced Critical Css - use for web Advanced Critical Css: above-fold inline; defer rest; unused CSS audit; cache versioning
* Web-App-Penetration-Testing - use for pentest a web app or website end to end — black-box testing of a live URL, staging
* Web-Application-Testing - use for perform a structured, low-impact manual assessment of authorized web applications
* Web-Perf - use for audit, diagnose, or optimize website loading and interaction performance, Core Web
* Web-Perimeter-OWASP-2025-Audit - use for passive, non-destructive web perimeter security auditing mapped to OWASP Top
* Workers-Development - use for run, inspect, and debug Cloudflare Workers during local development with cf dev
* Workers-Profiling - use for profile or debug CPU usage and memory allocation in deployed Cloudflare Workers
* Workspace-Surface-Audit - use for audit the active repo, MCP servers, plugins, connectors, env surfaces, and harness
* X API - use for x/Twitter API integration for posting tweets, threads, reading timelines, search, and analytics. Covers OAuth auth patterns, rate…
* XSS Testing - use for reflected/stored/DOM, harmless payloads, output encoding, CSP as defense-in-depth, check admin views
* Yara-Rule-Authoring - use for yara-Rule-Authoring workflow and best practices
* YouTube auto upload - use for youTube Data API v3 + OAuth upload automation, approval prompt. Sources @venkatasai.gunda @svsgtech. Keys env, approval before upload
* Zeroize-Audit - use for detects missing zeroization of sensitive data in source code and identifies zeroization

### Design & Animation (348) — `design-animation/`

* /merge - use for wait for a Remotion pull request to become mergeable, handle merge conflicts, distinguish genuine CI failures from flakes, rerun flaky…
* 20 web tools (S-tier, not slop) — reference - use for reference list of 20 web animation/3D/UI tools from @adam_ha_yes reel, with when to pick each for the project's websites. Pick 1-2 per…
* 20 websites for vibe coders - use for figma/Penpot/Excalidraw/tldraw, shadcn/Tailwind/Magic/Aceternity, Lovable/Bolt/v0/Replit, Lucide/Iconify/Unsplash/unDraw,…
* 6 database types - use for choose DB by requirement not MySQL for everything: relational, document, key-value, column, graph, search/vector patterns. Source…
* 7 premium website tools - use for scrolltide 3D prompts, Navbar Gallery, Footer.design, CTA Gallery, Refro Styles, Supahero heroes, 3D Icons. Source @v.i.s.h.ai.…
* 9 more UI libraries - use for aceternity, Magic UI, Cult UI MIT, Smooth UI, Planes paid, 8bitcn, Spell UI, Park UI Ark+Panda, Craftwork. Source @kunaluxui. Check license
* 9 UI libraries layer stack - use for unstill.dev, React Bits, Awesmos, Arc UI, ReUI, beUI, transitions.dev, OrbUI, assistant-ui — one layer each. Source @kunaluxui. Check…
* 9 UI libraries that kill AI slop - use for practical guidance for 9 ui libraries that kill ai slop work
* Accessibility & Motion - use for prefers-reduced-motion, focus visible, keyboard nav, contrast, touch targets 44px
* Accessibility ARIA - use for practical guidance for accessibility aria work
* Accessibility automation limits - use for practical guidance for accessibility automation limits work
* Accessibility Color Contrast - use for practical guidance for accessibility color contrast work
* Accessibility-Testing - use for accessibility-Testing workflow and best practices
* Adding an Interactive Demo to Docs - use for add an interactive demo to the Remotion documentation. Use when creating a new <Demo> component for docs pages
* Agent-Harness-Construction - use for design and optimize AI agent action spaces, tool definitions, and observation
* Ai Advanced Tool Result Design - use for ai Advanced Tool Result Design: compact results; IDs not dumps; error shape for model; pagination for tools
* Ai Agent Memory Design - use for practical guidance for ai agent memory design work
* Ai Streaming Ux - use for practical guidance for ai streaming ux work
* AI Thumbnail Generator - use for aI thumbnail generator app pattern (sumit6387/thumbai) — Next.js chat UI, upload photos + prompt, Gemini image model generates…
* Alpinejs Lightweight Ui - use for practical guidance for alpinejs lightweight ui work
* Android Advanced Share Target Design - use for android Advanced Share Target Design: receive shared text/images; quick actions; shortcut publishing; intent filters
* Android App UI Design - use for android App UI Design: Clean minimal; few elements; wake word; Tenglish default the project Agent
* Android permissions UX - use for practical guidance for android permissions ux work
* Animation Advanced Button Feedback - use for animation Advanced Button Feedback: press scale; loading spinner in button; success morph; error shake sparing
* Animation Advanced Layout Animation Flip - use for animation Advanced Layout Animation Flip: FLIP technique; shared element; list reorder smooth; reduced motion
* Animation Advanced Skeleton Shimmer - use for animation Advanced Skeleton Shimmer: shimmer speed subtle; shape fidelity; no shimmer on error; content swap fade
* Animation Advanced Stagger Choreography - use for animation Advanced Stagger Choreography: stagger direction; cap total delay; group by meaning; interruptible animations
* Anthropic Canvas Design - use for create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user asks to create a…
* Antigravity 3D website stack - use for node + Stitch layouts + Spline MCP + Framer Motion, design reference sheet colors/fonts/layouts/motion. Source @iamraj4u_
* API and Interface Design - use for guides stable API and interface design. Use when designing APIs, module boundaries, or any public interface. Use when creating REST or…
* API deprecations in Remotion - use for reference for how deprecation of public Remotion APIs is represented in TypeScript source and documentation. Use when adding, reviewing,…
* API Design Patterns - use for rEST API design patterns including resource naming, status codes, pagination, filtering, error responses, versioning, and rate limiting…
* Ascii Ansi Colorizer - use for add an ANSI color layer to existing ASCII/plain-text output (gradient/rainbow/highlights) with alignment-safe rules and a required…
* Ascii Cli Logo Banner - use for entry point for ASCII CLI banners. Choose the Python built-in font skill or the figlet.js/FIGfont skill depending on needs
* Ascii Cli Logo Banner Figletjs - use for generate TAAG/FIGlet-style ASCII art banners using figlet.js (FIGfont spec), with layout controls (horizontal/vertical layout, width,…
* Ascii Cli Logo Banner Python - use for generate copy-pastable ASCII banners with a built-in font (no external font deps), including compact fallback and optional ANSI 256…
* Ascii Diagram Boxflow - use for generate plain ASCII box-flow diagrams (boxes + arrows) for environments without renderers, with alignment rules and split strategies…
* Ascii Image To Ascii - use for convert an image into ASCII art (readable + detail variants, width/charset controls, optional ANSI), for terminal previews and…
* Ascii Mini Charts - use for generate ASCII mini charts (sparkline/bar/simple line) for plain-text trend inspection, with minimal + annotated variants and…
* Ascii Progress And Spinner - use for design ASCII progress bars and spinners for CLI UX (determinate/indeterminate, TTY single-line refresh, non-interactive log fallback)…
* Ascii Table Renderer - use for render structured data as aligned ASCII tables (column width rules, truncate/wrap, border styles, compact/readable variants) for…
* Ascii Terminal Animation Pack - use for plan and generate terminal ASCII animations/screensaver-style output (FPS, refresh rules, loop policy, low-flicker guidance), with a…
* Ascii Text Art Library - use for generate a reusable ASCII-only text template library (titles, dividers, notice boxes, slogans/CTA), with naming conventions and…
* Awesome DESIGN.md - use for plain-text design system inspired by brands for AI builders. Source @iamraj4u_. Do not copy brand assets/trademarks
* Backend Advanced Api Client Sdk Design - use for backend Advanced Api Client Sdk Design: typed errors; retry policy; timeout defaults; versioning SDK vs API
* Backend Advanced Optimistic Locking - use for backend Advanced Optimistic Locking: version columns; conflict response; retry UX; divide/registration races
* Backend Advanced Sms Otp Design - use for backend Advanced Sms Otp Design: OTP expiry/attempts; rate limit per number; hash OTP storage; cost control India
* Backend Api Error Design - use for practical guidance for backend api error design work
* Backend Development Patterns - use for backend architecture patterns, API design, database optimization, and server-side best practices for Node.js, Express, and Next.js API…
* Backend Rest Api Design - use for practical guidance for backend rest api design work
* Banner Design - Multi-Format Creative Banner System - use for "Design banners for social media, ads, website heroes, creative assets, and print. Multiple art direction options with optional…
* Birthday poster design - use for practical guidance for birthday poster design work
* bolt-new-ai-builder - use for bolt.new AI website builder (Explore reels @rpn/@hamoudi_youba). Prompt/Figma to full website/ecommerce. Verify pricing/export code…
* Bot help menu design - use for practical guidance for bot help menu design work
* Brand Identity Design - use for practical guidance for brand identity design work
* Browser-Qa - use for run automated post-deploy UI verification with a browser automation MCP
* Canva Freelance Design - use for canva Freelance Design: Posts/banners/thumbnails; client brand; export sizes
* Canvas 2D animation - use for practical guidance for canvas 2d animation work
* Card Design Patterns - use for one purpose per card, no duplicate controls, consistent radius/shadow, hover/tap feedback
* Checkout - use for checkout a requested branch or ref in the Remotion repo, rename the current task to the associated PR title when running in Codex, then…
* CI/CD pipeline design - use for practical guidance for ci/cd pipeline design work
* claude-design-tool - use for claude Design AI design tool (@chriswinfield). Describe landing page, AI designs. Filter through the project taste, screenshots approval
* Clean mobile app UI - use for practical guidance for clean mobile app ui work
* CLI ASCII Logo - use for 生成 CLI 的 ASCII 艺术 Logo/Banner（支持 box drawing 边框、█ 块字符、ANSI 24-bit 渐变色）并提供可运行脚本与集成代码。适用于“做一个像 Spec Kit CLI 的终端 Logo / 彩色 ASCII banner /…
* Color Theory Practical - use for practical guidance for color theory practical work
* Container queries - use for practical guidance for container queries work
* Convert App - use for start the local @remotion/convert app and open it in the Codex browser. Use when the user invokes /convert or $convert, asks to launch…
* Copywriting - use for copywriting method for the project's surfaces — simple human Indian English for the project, Tenglish for chat, English UI for the…
* CSS Grid layouts - use for practical guidance for css grid layouts work
* CSS Transitions vs JS - use for cSS for simple state, JS for orchestrated; transform/opacity only for 60fps
* daisyUI 5 - use for official daisyUI component-library skill for Tailwind CSS. When you write HTML or JSX code, you must use it. Even if the user does not…
* Dark Color System - use for solid surfaces, one accent, contrast 4.5:1, avoid purple-gradient AI look, test dark/light
* Dark mode design - use for practical guidance for dark mode design work
* Dashboard mobile UX - use for practical guidance for dashboard mobile ux work
* data-dashboard-metrics-design - use for practical guidance for data-dashboard-metrics-design work
* data-visualisation-charts - use for practical guidance for data-visualisation-charts work
* Design - use for "Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini, Atlas Cloud, MuAPI, or…
* Design Advanced Button Hierarchy - use for design Advanced Button Hierarchy: one primary per view; secondary ghost; destructive separation; disabled vs hidden
* Design Advanced Colour Token Roles - use for design Advanced Colour Token Roles: surface/on-surface; accent sparing; semantic success/warn/error; dark theme remap
* Design Advanced Dashboard Density - use for design Advanced Dashboard Density: compact vs comfortable; scan patterns; KPI hierarchy; no chart junk
* Design Advanced Empty Error Loading Trio - use for design Advanced Empty Error Loading Trio: design all three states; retry actions; skeleton shape match; honest error words
* Design Advanced Esports Poster System - use for design Advanced Esports Poster System: matchday template; VS layout; score graphic; champion announcement variants
* Design Advanced Icon Consistency - use for design Advanced Icon Consistency: stroke width family; filled vs outline; optical size; label icons always
* Design Advanced Onboarding Flow - use for design Advanced Onboarding Flow: progressive disclosure; skip path; first-value moment; checklist onboarding
* Design Advanced Settings Page Ia - use for design Advanced Settings Page Ia: group by task; search settings; danger zone separation; autosave vs save button
* Design Advanced Table Mobile Patterns - use for design Advanced Table Mobile Patterns: card transform; sticky first column; horizontal scroll hint; priority columns
* Design Advanced Type Scale System - use for design Advanced Type Scale System: modular scale ratios; heading/body pairing; line-height rules; mobile scale shrink
* Design Advanced Visual Weight Balance - use for design Advanced Visual Weight Balance: size/colour/position weight; asymmetry with intent; whitespace grouping; focal point first
* Design Critique Process - use for practical guidance for design critique process work
* Design For Mobile First - use for practical guidance for design for mobile first work
* Design Prototyping - use for practical guidance for design prototyping work
* Design Review Checklist - use for few elements? Duplicate controls? AI look? Mobile screenshot? Animation visible? Remove clutter first
* Design System - use for token architecture, component specifications, and slide generation. Three-layer tokens (primitive→semantic→component), CSS variables,…
* Design System Governance - use for practical guidance for design system governance work
* Design to code handoff - use for practical guidance for design to code handoff work
* Design Tokens System - use for design Tokens System: Colour/type/spacing tokens; one accent; consistent components
* design-md-inspector-extension - use for dESIGN.md Inspector Chrome extension (@v.i.s.h.ai): reverse-engineer site design in one click. Reference/inspiration only, do not copy…
* Design-System - use for manage design systems in Stitch using MCP tools. Includes retrieval of assets, creating/updating design systems in Stitch, and applying…
* designspells-inspiration - use for designSpells.com inspiration for polished website micro-interactions (@ellydoesdesign). Use as reference, adapt original, few elements
* Developer personal brand - use for practical guidance for developer personal brand work
* dify - use for production AI app platform: agents, RAG, workflows. Use for building AI apps with UI
* Docs Site - use for start the Remotion docs site and open it in the Codex browser. Use when the user invokes /docs or $docs, asks to launch the local…
* Documentation and ADRs - use for records decisions and documentation, and detects when documentation has drifted from the code it describes. Use when you need to…
* Dynamic-Workflow-Mode - use for design task-local harnesses, eval gates, and reusable skill extraction for Claude
* Elements - use for installs Elements, reusable video components such as titles, backgrounds, charts and caption styles, into a Remotion project with `npx…
* Emil Kowalski Skills (adapted for the project) - use for emil Kowalski's design-engineering rules — animation decisions (curve, duration, properties), UI polish details, mobile-native feel,…
* Empty State Design - use for one clear action, helpful copy, no clutter, illustration optional not decorative overload
* Enhance Prompt for Stitch - use for transforms vague UI ideas into polished, Stitch-optimized prompts. Enhances specificity, adds UI/UX keywords, injects design system…
* Esports Advanced Match Schedule Design - use for esports Advanced Match Schedule Design: match gaps; map rotation; IDP timing; delay communication
* Esports Advanced Scrim Tier Promotion - use for esports Advanced Scrim Tier Promotion: T3 to T2 criteria; performance window; demotion rules; slot guarantee limits
* Esports Advanced Team Code Design - use for esports Advanced Team Code Design: short unambiguous codes; no O/0 confusion; per-tournament uniqueness; code rotation
* Esports Advanced Waitlist Promotion - use for esports Advanced Waitlist Promotion: waitlist order; promotion DM; confirm window; auto-fill rules
* Esports logo/brand - use for practical guidance for esports logo/brand work
* Esports Tournament Format Design - use for practical guidance for esports tournament format design work
* Esports Typography - use for bold condensed headings, readable body, no cursive for management UI, letter-spacing labels
* Experts - use for maintain Remotion's experts directory and its generated assets. Use when adding, removing, or editing experts; changing experts data or…
* Extract Static HTML - use for extract self-contained static HTML from a built web application or React components by inlining CSS and images. Use this skill whenever…
* Feedback system design - use for practical guidance for feedback system design work
* Figma Auto Layout - use for practical guidance for figma auto layout work
* Figma Components Variants - use for practical guidance for figma components variants work
* Flake - use for track Remotion CI flakes in issue #8375, increment repeated signatures, discover failed PR checks when no PR is given, and rerun flaky…
* Flexbox patterns - use for practical guidance for flexbox patterns work
* Form Error UX - use for inline errors, preserve input, focus first error, success/thank-you state, loading on submit
* Form UX Validation - use for form UX Validation: Inline errors; thank-you state; double-submit guard
* Framer Motion Patterns - use for framer Motion Patterns: Page transitions; layout animation; reduced motion respect
* Freelancing — 5 skills to learn first - use for 1. Graphic Designing — start with Canva: posts, banners, thumbnails. 2. Video Editing — Reels, YouTube, short-form. Edit what people…
* Frontend Design - use for guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction,…
* Frontend Development Patterns - use for frontend development patterns for React, Next.js, state management, performance optimization, and UI best practices. Use when building…
* Frontend Slides - use for create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. Use when the user wants to build a…
* Frontend UI Engineering - use for builds production-quality, accessible, responsive user-facing UIs. Use when building or modifying interfaces and pages, creating…
* Frontend-A11Y - use for accessibility patterns for React and Next.js — semantic HTML, ARIA attributes, form
* Frontend-Design - use for guidance for distinctive, intentional visual design when building new UI or reshaping an
* Frontend-Design-Direction - use for set an ECC-specific frontend design direction for production UI work. Use when
* gap-accessibility-wcag-checklist - use for practical guidance for gap-accessibility-wcag-checklist work
* gap-database-erd-design - use for practical guidance for gap-database-erd-design work
* gap-queue-worker-design - use for practical guidance for gap-queue-worker-design work
* gap-system-design-basics - use for practical guidance for gap-system-design-basics work
* Generate Design - use for generate new screens from text prompts or images, edit existing screens with prompts and design system tokens, and generate design…
* GitDiagram - use for change github to gitdiagram in repo URL to visualize structure. Source @aadit.yaai
* GSAP Animation Flow - use for gSAP Animation Flow: Hero entrance; stagger; scroll reveal; visible first seconds mobile
* GSAP ScrollTrigger - use for pin/scrub sparingly, mobile performance, cleanup on unmount, visible flow not subtle-only
* GSAP-Core - use for official GSAP skill for the core API — gsap.to(), from(), fromTo(), easing, duration
* GSAP-Performance - use for official GSAP skill for performance — prefer transforms, avoid layout thrashing
* GSAP-Plugins - use for official GSAP skill for GSAP plugins — registration, ScrollToPlugin, ScrollSmoother
* GSAP-React - use for official GSAP skill for React — useGSAP hook, refs, gsap.context(), cleanup. Use
* GSAP-Timeline - use for official GSAP skill for timelines — gsap.timeline(), position parameter, nesting
* GSAP-Utils - use for official GSAP skill for gsap.utils — clamp, mapRange, normalize, interpolate, random
* Hallmark - use for "Design skill for websites and new pages that look designed, not generated. Use when the user asks to build or design something new, or…
* Handle design/code feedback - use for practical guidance for handle design/code feedback work
* Hero Entrance Animation - use for headline/CTA staggered in first seconds, no layout shift, animation visible on phone open
* Hexagonal-Architecture - use for design, implement, and refactor Ports & Adapters systems with clear domain
* Home screen widgets - use for practical guidance for home screen widgets work
* Homepage Video Assets - use for rendering or replacing Remotion homepage creator strip videos, especially transparent Chrome WebM and Safari MP4 assets hosted on…
* Icon Design Grid - use for practical guidance for icon design grid work
* Image 3D Text Effect - use for practical guidance for image 3d text effect work
* Image Advanced Brand Photo Consistency - use for image Advanced Brand Photo Consistency: same grade preset; crop ratios set; logo safe area; template lock
* Image Brand Kit - use for practical guidance for image brand kit work
* Image Collage Design - use for practical guidance for image collage design work
* Image Meme Design - use for practical guidance for image meme design work
* Image Poster Layout - use for practical guidance for image poster layout work
* Image Print Ready Design - use for practical guidance for image print ready design work
* Immersive 3D Website Builder - use for turns a website PRD into an immersive, interactive 3D website, an art-directed miniature world (isometric by default, chosen to fit the…
* Import Canvas Capture - use for import a recorded Remotion Canvas Capture into a project without Studio interactions using canvas-capture import. Use when adding a…
* Interactivity Best Practices - use for best practices for writing Remotion animations that stay intuitive for agents and editable in Remotion Studio Visual Mode
* Issue - use for create, edit, or comment on Remotion GitHub issues
* jasonzhu.ai — Claude video prompt library - use for jasonzhu.ai Claude video prompt library reference — 3,300+ code-rendered video works with creator prompts, for the project's…
* jetbrains-matter-handoff - use for jetBrains Matter designer-PM-dev handoff tool (@jetbrains). Reference for dashboard handoff workflow
* langflow - use for visual drag-drop builder for LLM workflows/agents. Use for AI workflow prototypes
* Layout Grid Systems - use for practical guidance for layout grid systems work
* Lead magnet that people want - use for practical guidance for lead magnet that people want work
* Lemo-Opuscar — 99 film styles made in code - use for lemo-Opuscar reference — 99 code-made film styles (style prompt + demo film each) for short films/reels without a video model. Use when…
* libraries.dev animations - use for free AI-interface animation libraries from libraries.dev (thinking orbs, gooey, metal, image loaders). Use when adding AI…
* Linkedin Personal Brand - use for practical guidance for linkedin personal brand work
* Liquid-Glass-Design - use for iOS 26 Liquid Glass design system — dynamic glass material with blur, reflection, and
* Live test checklist design - use for practical guidance for live test checklist design work
* localagent-agent-memory-design-local - use for practical guidance for localagent-agent-memory-design-local work
* Logo Design (adapted for the project) - use for logo/identity design process — brief, rule out category clichés, 8-12 concepts to 3 black-first SVG directions, 16px/one-colour/shelf…
* Logo Design Process - use for practical guidance for logo design process work
* Loop-Design-Check - use for design a goal-oriented agent loop or review one for failure modes: spinning
* Lottie/Rive Animation - use for small file, loop control, reduced motion, fallback static, one animation library per project
* Make-Interfaces-Feel-Better - use for apply concrete design-engineering details that make interfaces feel polished. Use
* Manim — explanatory animation engine (Community Edition) - use for manim (ManimCE) reference — Python animation engine for precise explainer/diagram/math animations, 3Blue1Brown style. Use when the…
* Mcp Tool Design - use for practical guidance for mcp tool design work
* Meta MapAnything - use for photos/video to metric 3D scene. Source @rahux.ai 5 free 3D tools
* Mongodb Schema Design - use for practical guidance for mongodb schema design work
* Motion-Advanced - use for advanced motion patterns for React / Next.js — drag & drop, gestures, text animations
* motion-counter-number-animation - use for practical guidance for motion-counter-number-animation work
* motion-css-keyframe-system - use for practical guidance for motion-css-keyframe-system work
* motion-cursor-effects - use for practical guidance for motion-cursor-effects work
* motion-framer-motion-layout - use for practical guidance for motion-framer-motion-layout work
* motion-gesture-drag-ui - use for practical guidance for motion-gesture-drag-ui work
* motion-gsap-timeline-advanced - use for practical guidance for motion-gsap-timeline-advanced work
* motion-hover-magnetic-buttons - use for practical guidance for motion-hover-magnetic-buttons work
* motion-loading-intro-sequence - use for practical guidance for motion-loading-intro-sequence work
* motion-lottie-optimisation - use for practical guidance for motion-lottie-optimisation work
* motion-marquee-ticker - use for practical guidance for motion-marquee-ticker work
* motion-page-transition-design - use for practical guidance for motion-page-transition-design work
* motion-parallax-depth - use for practical guidance for motion-parallax-depth work
* Motion-Patterns - use for production-ready animation patterns for React / Next.js — button, modal, toast
* motion-performance-60fps - use for practical guidance for motion-performance-60fps work
* motion-rive-interactive - use for practical guidance for motion-rive-interactive work
* motion-scrolltrigger-pin - use for practical guidance for motion-scrolltrigger-pin work
* motion-svg-path-animation - use for practical guidance for motion-svg-path-animation work
* motion-text-reveal-animation - use for practical guidance for motion-text-reveal-animation work
* motion-video-background-web - use for practical guidance for motion-video-background-web work
* MotionSites - use for motionsites.ai high-end motion graphics references for websites. Source @iamraj4u_. Reference, do not copy assets blindly
* Nano Banana image editing - use for graphics, restore blurry/old, brand assets, paid services. Source @iamraj4u_. Keep faces unchanged when asked
* Neon Realtime - use for neon Realtime makes any SQL query live. Build realtime, reactive apps and agents on Lakebase Postgres with live SQL queries and…
* New Remotion markup - use for write or refactor editable Remotion markup with appropriate tracks, shared timing boundaries, and connected compositions
* No Pointer - use for apply Remotion Studio's pointerless interaction styling to clickable controls. Use when adding or revising Studio buttons or links that…
* Notification design - use for practical guidance for notification design work
* Open Design (adapted for the project) - use for openDesign method — brief-first design artifacts (prototypes, dashboards, decks, landing pages) driven by a written DESIGN.md design…
* open-webui - use for self-hosted ChatGPT-style AI interface for Ollama/OpenAI APIs. Use for private AI chat UI
* OTP flow UX - use for practical guidance for otp flow ux work
* Penpot — open-source design platform - use for penpot — open-source design/prototyping platform, Figma alternative with SVG/CSS standards and self-hosting. For the project's UI design…
* Photo Poster Design - use for photo Poster Design: Reference first; faces unchanged; simple background not too luxury; few elements; ask liked template if rejected twice
* Pitch Deck Design - use for practical guidance for pitch deck design work
* Player Example - use for start the @remotion/player example app and open it in the Codex browser. Use when the user invokes /player-example or $player-example,…
* Points table design - use for practical guidance for points table design work
* Points Table Design - use for points Table Design: Edit/publish; per-group IDP dropdown; clear mobile table
* Postgres Schema Design - use for postgres Schema Design: Unique constraints; FK; indexes; JSONB docs with lock
* Postgres-Patterns - use for postgreSQL database patterns for query optimization, schema design, indexing, and
* Pr Name - use for review or correct a Remotion pull request title
* Pricing page design - use for practical guidance for pricing page design work
* Prisma-Patterns - use for prisma ORM patterns for TypeScript backends — schema design, query optimization
* Product recording - use for prepare Remotion Studio for a user-recorded product demo with Canvas Capture, then import the downloaded take into packages/brand as an…
* Qa Accessibility Testing - use for practical guidance for qa accessibility testing work
* Qa Advanced Network Failure Testing - use for qa Advanced Network Failure Testing: offline mode; slow 3G; API 500s; retry UX
* Qa Regression Suite Design - use for practical guidance for qa regression suite design work
* Qa Test Plan Design - use for practical guidance for qa test plan design work
* Qa Visual Regression - use for practical guidance for qa visual regression work
* QR standee design - use for practical guidance for qr standee design work
* RAG Chatbot Design - use for rAG Chatbot Design: Chunking; citations; env key only; zero provider words in friend UI
* React Scan - use for capture and analyze Remotion Studio React render profiles through development-only WebMCP tools. Use when diagnosing unnecessary…
* React Three Rapier — real physics in React 3D - use for react Three Rapier reference — Rapier WASM physics (rigid bodies, colliders, joints) inside React Three Fiber scenes. Use when a 3D…
* React-View-Transitions - use for guide for implementing smooth, native-feeling animations using React's View
* Reel content system for dev/design - use for practical guidance for reel content system for dev/design work
* Registration flow UX - use for practical guidance for registration flow ux work
* remocn — ready-made Remotion components - use for 935 ready-made MIT Remotion components — text effects, transitions, backgrounds, captions, camera shots, templates — via shadcn…
* Remotion Best Practices - use for practical guidance for remotion best practices work
* Remotion Captions - use for transcribing, displaying and animating captions
* Remotion Create - use for practical guidance for remotion create work
* Remotion Docs - use for practical guidance for remotion docs work
* Remotion Interactivity - use for structures Remotion markup so layers, timing and styles are editable in Remotion Studio. Use when writing a new composition or…
* Remotion Maps - use for practical guidance for remotion maps work
* Remotion Markup - use for content, animation and effects best practices
* Remotion Multimedia - use for practical guidance for remotion multimedia work
* Remotion Render - use for export a Remotion video, still image, or editable OpenTimelineIO timeline
* Remotion Saas - use for practical guidance for remotion saas work
* Remotion Skill Locations - use for document Remotion skill placement. Use when adding, moving, or editing Remotion skills to decide whether a skill belongs in…
* Remotion Studio - use for practical guidance for remotion studio work
* Remotion Studio - use for start Remotion Studio from packages/example and open it in the Codex browser. Use when the user invokes /studio or $studio, asks to…
* Remotion-Video-Creation - use for best practices for Remotion - Video creation in React. 29 domain-specific rules
* replica-deploy - use for ships an app clone live on the user's own domain: a preflight gate (tests green, parity must-haves done, rebrand sweep clean, listing…
* replica-design - use for rebuilds an app's design system for a clone: colour roles, type scale, spacing, radius, shadows and every component with its states, as…
* replica-diff - use for compares an app clone against the original: a feature parity score from the feature matrix (weighted by must, should, could) with the…
* replit-design-agent - use for replit Design AI design tool (@replit). Verify pricing/export, no signup without go-ahead
* Routing UX - use for practical guidance for routing ux work
* Safety-Guard - use for guard against destructive operations with three modes: Careful intercepts dangerous
* Scroll Reveal Patterns - use for intersectionObserver, stagger, once vs repeat, reduced-motion respect, mobile visible immediately
* SEO Meta OG - use for sEO Meta OG: Title/description per page; OG image; favicon; robots/sitemap
* shadcn/ui Component Integration - use for expert guidance for integrating and building applications with shadcn/ui components, including component discovery, installation,…
* shadcn/ui patterns - use for practical guidance for shadcn/ui patterns work
* Sharp-Edges - use for identifies error-prone APIs, dangerous configurations, and footgun designs that enable
* Skeleton Loading UX - use for match final layout, shimmer subtle, timeout to error state, no infinite skeleton
* Skill-Comply - use for visualize whether skills, rules, and agent definitions are actually followed
* Slides - use for create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies
* Spacing & Layout System - use for 8pt grid, few elements one focus, clean margins, remove before adding, mobile screenshot check
* Stitch Design Taste — Semantic Design System Skill - use for semantic Design System Skill for Google Stitch. Generates agent-friendly DESIGN.md files that enforce premium, anti-generic UI standards…
* Stitch DESIGN.md Skill - use for analyze Stitch projects and synthesize a semantic design system into DESIGN.md files
* Stitch to React + Vite Dashboard - use for convert Stitch designs into production React + Vite dashboards with TanStack Query, accessible tokens from DESIGN.md, and Web3-ready…
* Stitch to React Components - use for converts Stitch designs into modular Vite and React components, or syncs/updates existing React components to align with the latest…
* Stitch to React Native Components - use for convert Stitch HTML designs to React Native components, or syncs/updates existing native components to align with the latest Stitch…
* Stitch to Remotion Walkthrough Videos - use for generate walkthrough videos from Stitch projects using Remotion with smooth transitions, zooming, and text overlays
* Stream Overlay Design - use for practical guidance for stream overlay design work
* Studio checklist - use for develop or review Remotion Studio features and UI. Apply Studio principles for optimistic updates, agent access through code or WebMCP,…
* Studio Config Option Lifecycle - use for classify and wire Remotion Studio config options as either startup-fixed or reloadable while preventing mixed lifecycle behavior across…
* Studio CSS reset - use for style Remotion Studio UI inside `.css-reset` containers without relying on inherited reset properties
* Studio Modes - use for understand the capabilities and restrictions of each Remotion Studio mode. Use when implementing or reviewing Studio actions,…
* Studio Performance - use for optimize Remotion Studio render performance by minimizing frame-reactive component surfaces, preferring imperative timeline state reads,…
* SVG animation - use for practical guidance for svg animation work
* Tailwind Clean UI - use for tailwind Clean UI: Few elements; solid surfaces; no purple gradient AI look; spacing hierarchy
* Tailwind design system - use for practical guidance for tailwind design system work
* Taste-Application - use for generate new video against a distilled style pack and cut it into a finished piece - plan
* Taste-Distillation - use for measure a set of reference videos into a reusable style pack - colour grade as a 3D
* Tencent Hunyuan 3D - use for single image to detailed 3D model, ~16GB GPU noted. Source @rahux.ai
* Terraform-Patterns - use for terraform and OpenTofu infrastructure-as-code patterns for project layout, remote
* Theme Factory Skill - use for toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10…
* Three.js-Animation - use for keyframe, skeletal and morph-target animation, procedural motion and clip blending
* Three.js-Asset-Pipeline - use for shrinking glTF assets for three.js with gltf-transform: inspect, validate and optimize
* Three.js-Fundamentals - use for three.js scene setup: scenes and fog, cameras, the renderer and tone mapping, the
* Three.js-Geometry - use for creating and shaping three.js geometry: built-in shapes, 3D text, vertex buffers and
* Three.js-Interaction - use for picking with raycasting, camera controls, transform gizmos, drag, hover and box
* Three.js-Lighting - use for light types and physical units, shadow maps, HDR environment lighting, light probes
* Three.js-Loaders - use for loading three.js assets: glTF with Draco, meshopt and KTX2 compression, other
* Three.js-Materials - use for choosing and configuring three.js materials - unlit, diffuse, specular, PBR, toon, point
* Three.js-Performance - use for measuring and optimizing three.js speed: render statistics, memory counters, fewer
* Three.js-React-Three-Fiber - use for building three.js scenes from React with React Three Fiber and drei: renderer setup
* Three.js-Textures - use for three.js textures: image loading, color spaces, UV channels and transforms, texture
* Three.js/WebGL basics - use for practical guidance for three.js/webgl basics work
* threejs-gltf-model-loading - use for practical guidance for threejs-gltf-model-loading work
* threejs-materials-lighting - use for practical guidance for threejs-materials-lighting work
* threejs-particle-systems - use for practical guidance for threejs-particle-systems work
* threejs-postprocessing - use for practical guidance for threejs-postprocessing work
* threejs-scene-setup - use for practical guidance for threejs-scene-setup work
* Thumbnail CTR Design - use for thumbnail CTR Design: One focus; big text 3 words; contrast; mobile preview
* Timeline Layout Reveal - use for capture matching 2x Remotion Studio timeline screenshots and make a before/after crop reveal in packages/brand. Use for timeline layout…
* Triaging external PRs - use for triage pull requests from contributors without write access to remotion-dev/remotion. Decides whether to review, merge, convert to an…
* Typography Pairing - use for practical guidance for typography pairing work
* UI Canvas - use for preview a UI component mockup in a local browser canvas where the human directly edits it (move, resize, edit text, delete, restyle),…
* UI Styling Skill - use for create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first…
* UI-Demo - use for record polished UI demo videos using Playwright. Use when the user asks to create a
* UI/UX Pro Max - Design Intelligence - use for "UI/UX design intelligence for web, mobile, and desktop. This skill should be used when designing, building, reviewing, or fixing…
* UniRig - use for auto skeleton/rigging for 3D models for animation. Source @rahux.ai
* Unslop - use for turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction from the product itself, then fixes…
* Update From Upstream Main - use for update the current Remotion branch with the latest canonical main branch. Use when asked to update or sync from upstream main, merge the…
* Update legal PDFs - use for regenerate the downloadable PDF copies of Remotion's Terms, Privacy Policy, DPA Statement, and DPIA Statement after editing their docs pages
* Update Remotion FFmpeg - use for update the monorepo FFmpeg archives, regenerate bindings, rebuild compositor binaries, and validate a single Remotion pull request. Use…
* Update Stars - use for update Remotion homepage GitHub star counts. Use when asked to refresh the displayed GitHub star count and push the change to main
* Update the Codex plugin - use for update Remotion's published Codex and ChatGPT directory plugin to a released Remotion version. Prepare the ZIP from the official Codex…
* Upgrade Caniuse - use for upgrade the caniuse-lite override in the Remotion repo. Use when asked to update caniuse-lite to the latest npm version
* Upgrade Mediabunny - use for upgrade Mediabunny and related @mediabunny packages across the Remotion repo. Use when asked to update Mediabunny to the latest version
* Upgrade Remotion - use for upgrade Remotion, and related packages
* Upload Element Previews - use for upload a Remotion Element's preview assets to remotion.media and replace local preview URLs. Use when given an Element slug, or when…
* Upload-to-Stitch - use for upload local assets (images, mockups, extracted HTML, design markdown) to a Stitch project. ALWAYS use this skill when you need to…
* Ux Research Methods - use for practical guidance for ux research methods work
* Video Advanced Caption Safe Zones - use for video Advanced Caption Safe Zones: platform UI overlap; bottom safe area; caption contrast box; word-by-word timing
* Video Advanced Hook First 2 Seconds - use for video Advanced Hook First 2 Seconds: pattern interrupt; promise in frame one; text hook large; no logo intro
* Video Color Grading Basics - use for practical guidance for video color grading basics work
* Video Editing - use for aI-assisted video editing workflows for cutting, structuring, and augmenting real footage. Covers the full pipeline from raw capture…
* Video Motion Graphics Basics - use for practical guidance for video motion graphics basics work
* Visual Hierarchy Design - use for practical guidance for visual hierarchy design work
* Visual-Testing - use for visual-Testing workflow and best practices
* wabi-personal-software - use for wabi personal software platform (@adrien.ninet). Feed good design references for professional sites/apps. Reference only
* watermelon-ui - use for watermelon UI (ui.watermelon...) component library from vibecode design reel (@alyshadaily). Verify license before copying components
* Web Advanced Clipboard Ux - use for web Advanced Clipboard Ux: copy feedback; permission denial fallback; copy invite links; toast timing
* Web Advanced Container Queries Layout - use for web Advanced Container Queries Layout: card adapts to container; named containers; style queries; fallback media queries
* Web Advanced Css Has Selector - use for web Advanced Css Has Selector: parent styling; form state styling; performance caution; progressive enhancement
* Web Advanced Dialog Element A11Y - use for web Advanced Dialog Element A11Y: focus trap native; esc handling; backdrop styling; return focus
* Web Advanced React Optimistic Ui - use for web Advanced React Optimistic Ui: useOptimistic; rollback on failure; pending states; double-submit guard
* Web Advanced React Suspense Data - use for web Advanced React Suspense Data: Suspense boundaries; skeleton match layout; error boundaries; streaming SSR
* Web Advanced Scroll Driven Animations - use for web Advanced Scroll Driven Animations: animation-timeline scroll/view; progress bars; parallax without JS; fallback static
* Web Advanced View Transitions - use for web Advanced View Transitions: same-document transitions; shared element morph; reduced-motion fallback; browser support
* Web Advanced Virtualised Lists - use for web Advanced Virtualised Lists: windowing long lists; row height variance; scroll restoration; accessibility roles
* Web Artifacts Builder - use for suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind…
* Web typography - use for practical guidance for web typography work
* Web-Design-Guidelines - use for review UI code for Web Interface Guidelines compliance. Use when asked to "review
* Writing Remotion Documentation - use for guides for writing and editing Remotion documentation. Use when adding docs pages, editing MDX files in packages/docs, or writing…

### Video & Media (96) — `video-media/`

* 30-day content calendar - use for practical guidance for 30-day content calendar work
* Ai Advanced Image Edit Consistency - use for ai Advanced Image Edit Consistency: reference photo identity; mask edits; style lock; reject AI look check
* Ai Advanced Video Generation Cost - use for ai Advanced Video Generation Cost: credits per second; storyboard before spend; upscale last; approval before spend
* Ai Image Generation Workflow - use for practical guidance for ai image generation workflow work
* Ai Image Prompt Craft - use for practical guidance for ai image prompt craft work
* Ai Video Generation Workflow - use for practical guidance for ai video generation workflow work
* Ai Video Prompt Craft - use for practical guidance for ai video prompt craft work
* Android Advanced Apk Size Reduction - use for android Advanced Apk Size Reduction: split APKs; resource shrink; image formats; native lib ABIs
* Android Advanced Storage Access Framework - use for android Advanced Storage Access Framework: user-picked files; persisted permissions; no broad storage; media picker
* App Store Marketing - use for practical guidance for app store marketing work
* Backend Advanced File Upload Pipeline - use for backend Advanced File Upload Pipeline: presigned URLs; type sniffing; image re-encode; virus scan
* Backend Advanced Image Processing Server - use for backend Advanced Image Processing Server: thumbnail sizes; EXIF strip; orientation fix; format conversion queue
* Basic freelance contract points - use for practical guidance for basic freelance contract points work
* Business Advanced Staff Sop Checklists - use for business Advanced Staff Sop Checklists: opening/closing checklist; cash handling; machine issue log; training videos
* Chatwoot (replaces Intercom) - use for chatwoot — open-core Intercom alternative: one inbox for website chat, email, WhatsApp, Instagram, Telegram, SMS; help center + AI…
* Cloudflare free features - use for ~25-30 free: hosting, storage, domain, SSL, DDoS, APIs, bot block, email forwarding, Workers, cache, image resize, Turnstile, cron,…
* Content Engine - use for create platform-native content systems for X, LinkedIn, TikTok, YouTube, newsletters, and repurposed multi-platform campaigns. Use when…
* Content Repurposing System - use for practical guidance for content repurposing system work
* Content-Hash-Cache-Pattern - use for cache expensive file processing results using SHA-256 content hashes
* Crosspost - use for multi-platform content distribution across X, LinkedIn, Threads, and Bluesky. Adapts content per platform using content-engine patterns.…
* Devops Advanced Backup 321 Rule - use for devops Advanced Backup 321 Rule: 3 copies 2 media 1 offsite; restore drills; backup encryption; retention policy
* Devops Advanced Container Image Slimming - use for devops Advanced Container Image Slimming: multi-stage builds; distroless/alpine; layer cache order; non-root user
* Email marketing basics - use for practical guidance for email marketing basics work
* Esports Advanced Ss Image Quality Gate - use for esports Advanced Ss Image Quality Gate: blur detection; crop guidance; retake prompt; OCR confidence threshold
* Freelance Rate Calculation - use for practical guidance for freelance rate calculation work
* freelancer-toolkit-reel - use for freelancer toolkit reel (@gautamprachi.co). General toolkit reference; verify tools before signup/spend
* Freelancing Client Work - use for freelancing Client Work: Scope; advance; revisions limit; delivery zip placeholders
* Google Pomelli - use for free AI marketing tool, video formats. Source @kunaluxui
* Handle a shared link or reel the way the user asked - use for treat a bare link with no instruction as look and summarise only. Do not save, install, or build anything from it until the user says…
* Headroom - use for strip context noise to cut token bill. Source @emricbuilds plugins reel
* heygen-ai-video - use for heyGen AI video generation in vibe-coding toolkit (@parasmadan.in). Verify credits/pricing, no spend unasked
* Htmx Hypermedia Patterns - use for practical guidance for htmx hypermedia patterns work
* Image Advanced Poster Hierarchy - use for image Advanced Poster Hierarchy: one message; date/venue scan; QR size/contrast; print vs phone view
* Image Advanced Thumbnail Faces - use for image Advanced Thumbnail Faces: expression scale; 3-word text max; contrast pop; mobile tiny preview test
* Image Background Replacement - use for practical guidance for image background replacement work
* Image generation prompt safety - use for practical guidance for image generation prompt safety work
* Image Photo Retouching - use for practical guidance for image photo retouching work
* Image Product Photo Cleanup - use for practical guidance for image product photo cleanup work
* Image Upscale Sharpen - use for practical guidance for image upscale sharpen work
* Instagram claim flow - use for practical guidance for instagram claim flow work
* Instagram Content Growth - use for instagram Content Growth: Hooks; captions human; drafts only approval before post
* Instagram Growth Organic - use for practical guidance for instagram growth organic work
* Kenney free game assets - use for kenney.nl 60,000+ CC0 assets roads/houses/cars/nature, paid projects ok no credit. Source @sanjai.builds reel
* last30days research - use for scan last 30 days Reddit/X/YouTube/TikTok parallel, scored brief. Source @iamraj4u_. Respect platform rules
* Launch a product socially - use for practical guidance for launch a product socially work
* Local SEO - use for practical guidance for local seo work
* Local Seo Google Business - use for practical guidance for local seo google business work
* Manim-Video - use for build reusable Manim explainers for technical concepts, graphs, system diagrams, and
* Market a local gaming zone - use for practical guidance for market a local gaming zone work
* Marketing Analytics Ga4 - use for practical guidance for marketing analytics ga4 work
* Mobile Camera Media Handling - use for practical guidance for mobile camera media handling work
* Muse Video Editor workflow - use for practical guidance for muse video editor workflow work
* Open Generative AI (replaces Higgsfield) - use for open-Generative-AI — free Higgsfield alternative studio, 600-800+ cloud image/video/lip-sync models in one app. Reference only; cloud…
* Openverse Earshot Real SFX - use for free media/SFX tools for content. Source @nikai.levy. Check licenses per asset
* Organise WhatsApp media - use for practical guidance for organise whatsapp media work
* Performance Advanced Core Web Vitals Fixes - use for performance Advanced Core Web Vitals Fixes: LCP image priority; CLS reserved space; INP long-task split; field vs lab data
* Performance Advanced Image Weight Budget - use for performance Advanced Image Weight Budget: hero KB budget; responsive sizes; lazy below fold; poster thumbnails
* Plan tutorial videos - use for practical guidance for plan tutorial videos work
* Platform-Factory - use for build deterministic OCI images, SBOM/provenance evidence and hardened container
* Price freelance work in packages, not hours - use for practical guidance for price freelance work in packages, not hours work
* Read social analytics - use for practical guidance for read social analytics work
* Run a short client discovery call - use for practical guidance for run a short client discovery call work
* sectool-container-image-scan - use for practical guidance for sectool-container-image-scan work
* Seo Content Strategy - use for practical guidance for seo content strategy work
* Seo Keyword Research - use for practical guidance for seo keyword research work
* Sherlock — username search across 400+ sites - use for sherlock (sherlock-project/sherlock) — checks a username across 400+ social networks. Reference only; only for the project's own…
* Short-Video-Distribution - use for ship a finished vertical video to TikTok, YouTube Shorts, and Instagram Reels. Checks
* Simple Indian English copy - use for practical guidance for simple indian english copy work
* Sitemap SEO check - use for /sitemap.xml then /sitemap_index.xml, help Google find pages. Source @tryzone.dev
* Social-Graph-Ranker - use for weighted social-graph ranking for warm intro discovery, bridge scoring, and network
* Social-Publisher - use for agent-driven scheduling and publishing of social media posts across 13 platforms via
* SS Verification OCR - use for sS Verification OCR: the project SS exactly: strict team code; IGL uploads all; 4/4 follows; no Instagram connect
* Twitch Youtube Live Growth - use for practical guidance for twitch youtube live growth work
* Video Advanced Colour Grade Skin Tones - use for video Advanced Colour Grade Skin Tones: white balance first; skin tone protection; LUT strength; export colour space
* Video Advanced Retention Editing - use for video Advanced Retention Editing: open loops; cut dead air; zoom punches; caption emphasis words
* Video Archive Organization - use for practical guidance for video archive organization work
* Video Aspect Ratio Export - use for practical guidance for video aspect ratio export work
* Video B Roll Planning - use for practical guidance for video b roll planning work
* Video Beat Sync Editing - use for practical guidance for video beat sync editing work
* Video Call Etiquette - use for practical guidance for video call etiquette work
* Video Caption Styling - use for practical guidance for video caption styling work
* Video Compression Quality - use for practical guidance for video compression quality work
* Video Editing Reels - use for video Editing Reels: Hook first 2s; captions; beat sync; export 1080x1350/9:16
* Video Live Stream Setup - use for practical guidance for video live stream setup work
* Video Reel Hook Structure - use for practical guidance for video reel hook structure work
* Video Screen Recording Tutorial - use for practical guidance for video screen recording tutorial work
* Video Subtitle Timing - use for practical guidance for video subtitle timing work
* Video Thumbnail Ab Test - use for practical guidance for video thumbnail ab test work
* Web Advanced Image Srcset Sizes - use for web Advanced Image Srcset Sizes: responsive candidates; sizes accuracy; AVIF/WebP; fetchpriority hero
* Web Advanced Infinite Scroll Pitfalls - use for web Advanced Infinite Scroll Pitfalls: footer access; scroll restoration; SEO pagination; load-more alternative
* Web Image Optimization - use for webP/AVIF, responsive sizes, lazy load below fold, alt text, OG image 1200x630
* Web Performance Core Vitals - use for web Performance Core Vitals: LCP/CLS; image sizes; bundle; font loading
* Website launch checklist (19 items) - use for pre-launch checklist for every website/Space the project ships — 19 items from @adanxai reel (item 20 excluded at the project's…
* Whatsapp Marketing Ethical - use for practical guidance for whatsapp marketing ethical work
* Write proposals that win - use for practical guidance for write proposals that win work
* Youtube Seo Growth - use for practical guidance for youtube seo growth work

### Web & Frontend (106) — `web-frontend/`

* Agentic-Browser-Testing - use for agentic-Browser-Testing workflow and best practices
* Ai Agent Planning React - use for practical guidance for ai agent planning react work
* Ai Browser Agent Safety - use for practical guidance for ai browser agent safety work
* ai-tools-by-dev-role - use for aI tools by developer role (@codehype_): frontend Vercel AI etc, stop one-tool-for-everything. Verify current tools/pricing
* Analytics privacy - use for practical guidance for analytics privacy work
* Android Advanced App Links Verification - use for android Advanced App Links Verification: assetlinks.json; deep link fallback; QR to app; web fallback page
* Animated website flow default - use for practical guidance for animated website flow default work
* Benchmark - use for measure performance baselines and detect regressions across browser Core Web
* browser-use - use for aI agent browser automation library (Python). Use for programmatic web agents
* Cloudflare Tunnel Dashboard - use for trycloudflare link changes on restart, PUBLIC_ORIGIN update, cookie secure HTTPS, laptop must stay awake
* Coding Standards & Best Practices - use for baseline cross-project coding conventions for naming, readability, immutability, and code-quality review. Use detailed frontend or…
* Communication Advanced Client Status Updates - use for communication Advanced Client Status Updates: done/doing/blocked; next date; simple words; no jargon dump
* Composition-Patterns - use for react composition patterns that scale. Use when refactoring components with
* coolify - use for self-hosted PaaS (Heroku/Vercel alternative) on own VPS: deploy apps/databases, SSL, backups. Use when the project wants bot/dashboard…
* crawl4ai - use for lLM-friendly web crawler/scraper producing clean markdown. Use for site-to-markdown extraction
* Cross-Browser-Testing - use for cross-Browser-Testing workflow and best practices
* Cypress-Automation - use for cypress-Automation workflow and best practices
* Dashboard Information Architecture - use for menu-only home, contextual sections, state-aware toggles, auto-refresh existing view not spam
* Dashboard-Builder - use for build monitoring dashboards that answer real operator questions for Grafana, SigNoz
* Deep Research - use for multi-source deep research using firecrawl and exa MCPs. Searches the web, synthesizes findings, and delivers cited reports with source…
* deepsite-huggingface - use for deepSite v2 on Hugging Face (@setupspawn). Free AI site generation in browser. Verify limits/license of output
* Deploy-To-Vercel - use for deploy applications and websites to Vercel. Use when the user requests deployment
* Devops Advanced Cdn Cache Rules - use for devops Advanced Cdn Cache Rules: cache HTML carefully; asset fingerprinting; purge on deploy; cookie bypass rules
* Devops Advanced Monitoring Golden Signals - use for devops Advanced Monitoring Golden Signals: latency traffic errors saturation; alert thresholds; dashboard per service; noise control
* Documentation Lookup (Context7) - use for use up-to-date library and framework docs via Context7 MCP instead of training data. Activates for setup questions, API references, code…
* E2E Testing Patterns - use for playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, artifact management, and flaky test strategies.…
* ECC Conventions - use for development conventions and patterns for ECC. JavaScript project with conventional commits
* Error-Handling - use for patterns for robust error handling across TypeScript, Python, and Go. Covers typed
* Exa Search - use for neural search via Exa MCP for web, code, and company research. Use when the user needs web search, code examples, company intel, people…
* Expo React Native - use for practical guidance for expo react native work
* FastAPI - use for fastAPI best practices and conventions. Use when working with FastAPI APIs, Pydantic models, dependencies, streaming responses including…
* Forms with RHF+zod - use for practical guidance for forms with rhf+zod work
* Frameworks-On-Cloudflare - use for build, migrate, and deploy web-framework applications on Cloudflare Workers. Use
* Frontend testing Vitest - use for practical guidance for frontend testing vitest work
* GlitchTip — error tracking (Sentry alternative) - use for glitchTip — open-source, Sentry-SDK-compatible error tracking + uptime, Sentry alternative for the project's bots/dashboards/sites.…
* Incremental Implementation - use for delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or change that touches more than one file,…
* Javascript Es2024 Features - use for practical guidance for javascript es2024 features work
* Javascript Memory Gc - use for practical guidance for javascript memory gc work
* Javascript Modules Bundling - use for practical guidance for javascript modules bundling work
* Javascript Promises Async Deep - use for practical guidance for javascript promises async deep work
* K6-Browser-Test - use for k6-Browser-Test workflow and best practices
* K6-Perf-Test-Website - use for k6-Perf-Test-Website workflow and best practices
* Landing page that converts - use for practical guidance for landing page that converts work
* Latency-Critical-Systems - use for optimize and verify latency-sensitive systems — realtime dashboards, market data
* Lit Web Components - use for practical guidance for lit web components work
* maxun - use for no-code web scraping: record browser actions, turn into APIs. Use for scraping without code
* Neon Functions - use for long-running, serverless Node.js HTTP functions deployed onto your Neon branch, with DATABASE_URL injected automatically and compute…
* Next.js and Turbopack - use for next.js 16+ and Turbopack — incremental bundling, FS caching, dev speed, and when to use Turbopack vs webpack
* Next.js API routes - use for practical guidance for next.js api routes work
* Next.js App Router - use for practical guidance for next.js app router work
* Nextjs-On-Cloudflare - use for build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when
* Performance Optimization - use for optimizes application performance across frontend, backend, queries, and databases. Use when performance requirements exist, when you…
* Plan Canvas - use for open plans and HTML artifacts in a local browser canvas where the human annotates elements, chats, and approves or requests changes…
* Playwright — browser testing - use for playwright browser testing reference — real-browser E2E tests, mobile viewports, screenshots, network/console checks for the project's…
* Playwright-Automation - use for playwright-Automation workflow and best practices
* Playwright-Cli - use for automate browser interactions, test web pages and work with Playwright tests
* Pricing Services India - use for pricing Services India: Bot/dashboard pricing only when asked; management tools no pricing features
* PWA basics - use for practical guidance for pwa basics work
* Qa Cross Browser Testing - use for practical guidance for qa cross browser testing work
* Qa E2E Playwright Flows - use for practical guidance for qa e2e playwright flows work
* React Bits - use for reactbits.dev 221+ animated React components, anti AI-look. Sources @iamraj4u_ @kunaluxui
* React Dashboard State - use for react Dashboard State: Server truth; optimistic only safe; loading/error states; no duplicate controls
* React hooks patterns - use for practical guidance for react hooks patterns work
* React Native Basics - use for practical guidance for react native basics work
* React Server Components - use for practical guidance for react server components work
* React-Best-Practices - use for react and Next.js performance optimization guidelines from Vercel Engineering. This
* React-Native-Patterns - use for react Native and Expo app patterns — Expo Router navigation, state separation
* React-Native-Skills - use for react Native and Expo best practices for building performant mobile apps. Use
* React-Patterns - use for react 18/19 patterns including hooks discipline, server/client component boundaries
* React-Performance - use for react and Next.js performance optimization patterns adapted from Vercel
* React-Testing - use for react component testing with React Testing Library, Vitest/Jest, MSW for network
* readdy-ai-website-builder - use for readdy AI website builder (@coding.stella). Claims editable usable code vs messy AI code. Verify export/pricing before use
* replica-launch - use for writes the launch for an app clone: the landing page built on the positioning angle, pricing set against the original's public pricing…
* Skill-Scout - use for search existing local, marketplace, GitHub, and web skill sources before creating a
* State management choice - use for practical guidance for state management choice work
* Stencil Web Components - use for practical guidance for stencil web components work
* Stitch Build Loop - use for teaches agents to iteratively build websites using Stitch with an autonomous baton-passing loop pattern
* T3 Code — control coding agents from phone/computer - use for t3 Code (pingdotgg/t3code) — open-source control plane to run Claude Code, Codex and other coding agents on your machine and control…
* TanStack Query patterns - use for practical guidance for tanstack query patterns work
* Turnstile-Spin - use for set up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend
* Typescript Generics Advanced - use for practical guidance for typescript generics advanced work
* Typescript Nodejs Patterns - use for practical guidance for typescript nodejs patterns work
* TypeScript strict patterns - use for practical guidance for typescript strict patterns work
* Typescript Utility Types - use for practical guidance for typescript utility types work
* Typescript-Patterns - use for typeScript patterns for strict, type-safe, maintainable code in modern TypeScript and
* Umami — privacy-first web analytics - use for umami — privacy-first, cookieless web analytics, Google Analytics alternative for your projects/BotVault sites. Reference only until the…
* verdant-ai-landing - use for verdent AI landing page generator (@ugcbykevi). Verify pricing/export
* Vite-Patterns - use for vite build tool patterns including config, plugins, HMR, env variables, proxy setup, SSR
* Web Advanced Charts Accessible - use for web Advanced Charts Accessible: data table fallback; colour-blind palette; direct labels; tooltip keyboard access
* Web Advanced Dark Light Toggle - use for web Advanced Dark Light Toggle: system preference; no flash script; persist choice; contrast both themes
* Web Advanced Drag Drop Accessible - use for web Advanced Drag Drop Accessible: keyboard alternative; drag handles; drop indicators; touch support
* Web Advanced Font Loading Strategy - use for web Advanced Font Loading Strategy: font-display swap; subset Telugu+Latin; preload critical; fallback metrics match
* Web Advanced Form Native Validation - use for web Advanced Form Native Validation: constraint validation; custom messages; error summary; no-JS fallback
* Web Advanced Hydration Errors - use for web Advanced Hydration Errors: server/client mismatch causes; date/locale traps; suppressHydrationWarning limits; fix root
* Web Advanced Input Modes Mobile - use for web Advanced Input Modes Mobile: inputmode numeric/tel; autocomplete tokens; OTP one-time-code; enterkeyhint
* Web Advanced Js Bundle Splitting - use for web Advanced Js Bundle Splitting: route splits; lazy heavy libs; bundle budget; tree-shaking checks
* Web Advanced Map Embed Privacy - use for web Advanced Map Embed Privacy: lazy-load maps; static map first; consent before trackers; directions links
* Web Advanced Offline Pwa Updates - use for web Advanced Offline Pwa Updates: service worker update prompt; cache versioning; offline fallback page; stale asset guard
* Web Advanced Popover Api - use for web Advanced Popover Api: native popovers; light dismiss; anchor positioning; dialog vs popover
* Web Advanced Web Share Api - use for web Advanced Web Share Api: native share sheet; fallback copy link; file share limits; secure context
* Web Components - use for practical guidance for web components work
* Web performance - use for practical guidance for web performance work
* Web Renderer Test - use for add explicitly requested web renderer tests or update existing ones for implementation changes
* Web-App-Logic - use for web application logic testing - business logic flaws, race conditions, access control
* Webapp-Testing - use for toolkit for interacting with and testing local web applications using Playwright. Supports
* WhatsApp Web Workflow - use for whatsApp Web Workflow: QR login; exact reply approval; do-not-touch sir chats; holding reply

### Backend, APIs & Databases (117) — `backend-apis-databases/`

* Agent-Runtime-Gateway-Smoke-Test - use for verify a local agent API, temporary gateway tunnel, and remote sandbox callback with
* Ai Advanced Ollama Api Integration - use for ai Advanced Ollama Api Integration: localhost API; model keep-alive; streaming tokens; fallback cloud model
* Ai Api Key Management - use for practical guidance for ai api key management work
* AI-Regression-Testing - use for regression testing strategies for AI-assisted development. Sandbox-mode API testing
* API versioning - use for practical guidance for api versioning work
* API-Connector-Builder - use for build a new API connector or provider by matching the target repo's existing integration
* API-Spectral - use for aPI-Spectral workflow and best practices
* API-Testing - use for aPI-Testing workflow and best practices
* AppFlowy (replaces Notion) - use for appFlowy — open-source Notion alternative for notes, docs, wikis, databases, projects with local AI. Reference only; self-hosted sync…
* Automation Zapier Make - use for practical guidance for automation zapier make work
* Aws Lambda Serverless - use for practical guidance for aws lambda serverless work
* Aws Rds Databases - use for practical guidance for aws rds databases work
* Backend Advanced Api Pagination Cursor - use for backend Advanced Api Pagination Cursor: cursor vs offset; stable ordering; total count cost; filter+cursor combo
* Backend Advanced Caching Invalidation Deep - use for backend Advanced Caching Invalidation Deep: TTL vs event invalidation; stale-while-revalidate; cache stampede lock; negative caching
* Backend Advanced Connection Pool Tuning - use for backend Advanced Connection Pool Tuning: pool size vs DB limit; serverless pooling; pooler modes Neon; timeout settings
* Backend Advanced Cron Scheduling Safety - use for backend Advanced Cron Scheduling Safety: single-runner lock; missed-run catch-up; timezone IST; idempotent jobs
* Backend Advanced Email Deliverability - use for backend Advanced Email Deliverability: SPF/DKIM/DMARC; bounce handling; suppression list; plain-text part
* Backend Advanced Feature Flag Cleanup - use for backend Advanced Feature Flag Cleanup: flag expiry dates; owner per flag; kill-switch flags; test both states
* Backend Advanced Graceful Shutdown - use for backend Advanced Graceful Shutdown: drain requests; finish jobs; close DB pools; SIGTERM handling bots
* Backend Advanced Idempotency Keys - use for backend Advanced Idempotency Keys: POST dedupe; key storage TTL; response replay; payment/registration use
* Backend Advanced Job Retry Backoff - use for backend Advanced Job Retry Backoff: exponential backoff+jitter; dead-letter queue; poison job quarantine; max attempts
* Backend Advanced Multi Region Latency - use for backend Advanced Multi Region Latency: DB region vs users; read replicas lag; write locality; Singapore for India
* Backend Advanced Outbox Pattern - use for backend Advanced Outbox Pattern: DB+event atomicity; relay worker; at-least-once dedupe; ordering per aggregate
* Backend Advanced Partitioning Tables - use for backend Advanced Partitioning Tables: range partition by month; partition pruning; retention drop; index per partition
* Backend Advanced Query Plan Reading - use for backend Advanced Query Plan Reading: EXPLAIN ANALYZE; seq scan causes; index-only scans; stats freshness
* Backend Advanced Soft Delete Patterns - use for backend Advanced Soft Delete Patterns: deleted_at filters; unique constraint traps; restore flow; hard-delete schedule
* Backend Advanced Transaction Isolation - use for backend Advanced Transaction Isolation: read committed vs serializable; deadlock retry; FOR UPDATE scope; short transactions
* Backend Advanced Webhook Verification - use for backend Advanced Webhook Verification: signature HMAC; timestamp tolerance; replay guard; raw body handling
* Backend Caching Strategy - use for practical guidance for backend caching strategy work
* Backend Email Sending - use for practical guidance for backend email sending work
* Backend Feature Flags - use for practical guidance for backend feature flags work
* Backend File Storage S3 - use for practical guidance for backend file storage s3 work
* Backend Graphql Patterns - use for practical guidance for backend graphql patterns work
* Backend Input Validation - use for practical guidance for backend input validation work
* Backend Logging Structured - use for practical guidance for backend logging structured work
* Backend Payment Webhooks - use for practical guidance for backend payment webhooks work
* Backend Queue Jobs - use for practical guidance for backend queue jobs work
* Backend Rate Limiting Api - use for practical guidance for backend rate limiting api work
* Backend Scaling Bottlenecks - use for practical guidance for backend scaling bottlenecks work
* Backend Search Implementation - use for practical guidance for backend search implementation work
* Backend Websocket Realtime - use for practical guidance for backend websocket realtime work
* Bun Runtime - use for bun as runtime, package manager, bundler, and test runner. When to choose Bun vs Node, migration notes, and Vercel support
* Business Logic Testing - use for workflow skip, negative quantities, coupon/slot abuse, state machine transitions server-enforced
* Change Impact Analysis - use for perform evidence-backed impact analysis before changing code, data, interfaces, or governance documents, then compare the planned impact…
* Claude-API - use for practical guidance for claude-api work
* Clickhouse-Io - use for clickHouse database patterns, query optimization, analytics, and data engineering best
* Cloud Misconfig Check - use for public buckets, open DB ports, default creds, IAM least privilege, Neon/Vercel env scope
* Cloudflare - use for discover and choose Cloudflare products for apps, APIs, AI agents, storage
* Cloudflare D1 Database - use for practical guidance for cloudflare d1 database work
* Cloudflare Pages + Functions - use for static + server functions, env vars server-side, preview vs production access, custom domain
* Cost-Aware-LLM-Pipeline - use for cost optimization patterns for LLM API usage — model routing by task complexity
* Data analyst tools roadmap - use for excel, Python, SQL, Snowflake, Databricks, Power BI, Git/GitHub. Source @databysumit. Realistic timeframe, not 7 days
* Database Sharding Basics - use for practical guidance for database sharding basics work
* Database-Migrations - use for safe, reversible database migration patterns: forward-only production changes
* Database-Testing - use for database-Testing workflow and best practices
* DB backup automation - use for practical guidance for db backup automation work
* Db Postgres Indexing - use for practical guidance for db postgres indexing work
* Db Postgres Transactions Deep - use for practical guidance for db postgres transactions deep work
* Deprecation and Migration - use for manages deprecation and migration. Use when removing old systems, APIs, or features. Use when migrating users from one implementation to…
* Devops Advanced Neon Branching Workflow - use for devops Advanced Neon Branching Workflow: branch per PR; copy-on-write; reset from parent; compute autosuspend
* Django Rest Framework - use for practical guidance for django rest framework work
* Expressjs Api Patterns - use for practical guidance for expressjs api patterns work
* Fastapi Advanced Patterns - use for practical guidance for fastapi advanced patterns work
* FastAPI patterns - use for practical guidance for fastapi patterns work
* Fastapi-Patterns - use for fastAPI best practices covering project structure, Pydantic v2 schemas, dependency
* Firebase Hosting Functions - use for practical guidance for firebase hosting functions work
* Flask Api Patterns - use for practical guidance for flask api patterns work
* free-for-dev — free tier services list - use for ripienaar/free-for-dev — huge list of services with real free tiers (not trials) for hosting, DB, backend, email, monitoring. Check here…
* gap-api-documentation-openapi - use for practical guidance for gap-api-documentation-openapi work
* Generating-Python-Installer - use for commercial-grade Python installer expert for Windows: Nuitka extreme compilation
* Go Http Api Patterns - use for practical guidance for go http api patterns work
* IDOR Testing - use for swap IDs between two own test accounts, check server-side ownership on every endpoint, UUIDs not a fix alone
* Java Jvm Tuning Basics - use for practical guidance for java jvm tuning basics work
* Lakebase Postgres - use for lakebase Postgres on Neon: connections, pooled vs direct, schema migrations, branching (reset-from-parent), autoscaling, scale-to-zero,…
* Linux server admin - use for practical guidance for linux server admin work
* localagent-api-key-env-management - use for practical guidance for localagent-api-key-env-management work
* localagent-mcp-server-basics - use for practical guidance for localagent-mcp-server-basics work
* Mailtrap-Email-Integration - use for guides agents through integrating transactional email sending via Mailtrap's Email API
* MCP Dependency Review - use for statically review MCP configuration for mutable package references before approval or CI, without executing discovered MCP servers. Use…
* MCP-Builder - use for guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs
* Memory Leak Node - use for memory Leak Node: Heap growth; listeners; caches unbounded; timers
* Mysql Optimisation - use for practical guidance for mysql optimisation work
* Mysql-Patterns - use for mySQL and MariaDB schema, query, indexing, transaction, replication, and
* Neon AI Gateway - use for one API and one credential for frontier and open-source LLMs and embedding models, built into your Neon branch and powered by…
* Neon Object Storage - use for s3-compatible object storage that branches with your database, so each branch gets its own copy of the files and the rows that point at…
* Neon Postgres Ops - use for pooled connection string env only, branches, autosuspend, backups, Singapore region for the project
* Neon Postgres Patterns - use for neon Postgres Patterns: Pooled connection; branches; read-only default; writes only the project says
* Node event loop performance - use for practical guidance for node event loop performance work
* Performance Advanced Node Profiling - use for performance Advanced Node Profiling: CPU profile flamegraph; event-loop lag; memory heap snapshot; GC pressure
* Planetscale Mysql Patterns - use for practical guidance for planetscale mysql patterns work
* Postgres Migrations - use for idempotent migrations, backup before, transaction DDL where possible, rollback plan
* Postgres query optimisation - use for practical guidance for postgres query optimisation work
* Prisma Orm Patterns - use for practical guidance for prisma orm patterns work
* Python asyncio patterns - use for practical guidance for python asyncio patterns work
* Python basics path - use for strings, functions, OOP, exception/file handling sequence. Source @devnest.learn
* Python Concurrency Threads - use for practical guidance for python concurrency threads work
* Python Dataclasses Pydantic - use for practical guidance for python dataclasses pydantic work
* Python Packaging Uv - use for practical guidance for python packaging uv work
* Python Performance Profiling - use for practical guidance for python performance profiling work
* Python Testing Pytest - use for practical guidance for python testing pytest work
* Python Typing Advanced - use for practical guidance for python typing advanced work
* Python-Patterns - use for pythonic idioms, PEP 8 standards, type hints, and best practices for building robust
* Python-Testing - use for python testing strategies using pytest, TDD methodology, fixtures, mocking
* Qa Advanced Chaos Lite Testing - use for qa Advanced Chaos Lite Testing: kill worker mid-job; DB disconnect; node down; restart recovery buttons
* Qa Api Contract Testing - use for practical guidance for qa api contract testing work
* Qa Database Testing - use for practical guidance for qa database testing work
* Qa Mocking External Apis - use for practical guidance for qa mocking external apis work
* Redis Cache Queue - use for redis Cache Queue: Cache invalidation; job queue; rate limit; when not needed
* Redis Data Structures - use for practical guidance for redis data structures work
* Redis ops - use for practical guidance for redis ops work
* Redis-Patterns - use for redis data structure patterns, caching strategies, distributed locks, rate limiting
* Reverse API Engineer — website to typed API - use for kalil0321/reverse-api-engineer method — capture a site's network traffic and generate a typed API client for sites with no official API.…
* Search-First - use for research-before-coding workflow: search npm/PyPI, MCP servers, skills, and GitHub
* sectool-api-rate-limit-test - use for practical guidance for sectool-api-rate-limit-test work
* Supabase Postgres Patterns - use for practical guidance for supabase postgres patterns work
* Supabase-Postgres-Best-Practices - use for postgres best practices maintained by Supabase, for Postgres running anywhere. Load
* WhatsApp Business API - use for whatsApp Business API: Official API only; template messages; no unofficial automation risk

### DevOps & Hosting (83) — `devops-hosting/`

* 7 GitHub repos (Outlaw list) - use for practical guidance for 7 github repos (outlaw list) work
* Ai Agent Observability - use for practical guidance for ai agent observability work
* Aws Cloudfront Cdn - use for practical guidance for aws cloudfront cdn work
* Aws Ec2 Basics - use for practical guidance for aws ec2 basics work
* Aws S3 Storage - use for practical guidance for aws s3 storage work
* Azure App Service Basics - use for practical guidance for azure app service basics work
* Bot Hosting Panels - use for free slot limits, backup restore window, renewal expiry, verify before assuming online
* Canary-Watch - use for monitors and verifies deployed URLs after releases by checking HTTP endpoints, SSE
* Cap (replaces Loom) - use for cap — open-source Loom alternative: screen/camera recording, local editing, instant share links, self-hosting with own S3. Reference only
* Cf-Cli - use for cloudflare's official cf CLI (1.0, generally available) — the recommended default CLI for
* Ci-Cd-Integration - use for ci-Cd-Integration workflow and best practices
* CI/CD and Automation - use for automates CI/CD pipeline setup. Use when setting up or modifying build and deployment pipelines. Use when you need to automate quality…
* Cloud-Defense - use for detect and break the cloud post-compromise attack chain (AWS / Azure / GCP)
* Cloudflare DNS/SSL - use for practical guidance for cloudflare dns/ssl work
* Cloudflare Kv Storage - use for practical guidance for cloudflare kv storage work
* Cloudflare Queues - use for practical guidance for cloudflare queues work
* Cloudflare R2 Storage - use for practical guidance for cloudflare r2 storage work
* Cloudflare Tunnel Local - use for cloudflare Tunnel Local: trycloudflare link changes on restart; PUBLIC_ORIGIN update; HTTPS cookie
* Cloudflare Workers - use for practical guidance for cloudflare workers work
* Cloudflare-App-Bootstrap - use for get a Cloudflare Workers app to a working local request by connecting its bindings
* Cloudflare-Email-Service - use for implement or troubleshoot Cloudflare Email Sending and Email Routing integrations
* Coolify Self-Host - use for own Vercel on VPS, apps+DB, backups, update carefully, resource limits
* Crash Log Analysis - use for crash Log Analysis: Stack trace reading; first error not last; timestamps IST; correlate deploy/change
* Devops Advanced Blue Green Deploys - use for devops Advanced Blue Green Deploys: two environments; traffic switch; DB migration compatibility; rollback speed
* Devops Advanced Canary Releases - use for devops Advanced Canary Releases: small % traffic; error budget gate; auto-rollback metrics; feature flag combo
* Devops Advanced Cloudflare Tunnel Hardening - use for devops Advanced Cloudflare Tunnel Hardening: named vs quick tunnel; Access policies; origin not public; token rotation
* Devops Advanced Cost Alerts - use for devops Advanced Cost Alerts: budget alerts; anomaly spend; free-tier guardrails; per-project tags
* Devops Advanced Dns Record Hygiene - use for devops Advanced Dns Record Hygiene: SPF/DKIM/DMARC records; CAA records; TTL before migration; apex vs www
* Devops Advanced Docker Networking - use for devops Advanced Docker Networking: bridge vs host; service discovery names; port publishing safety; internal-only DB
* Devops Advanced Free Tier Expiry Tracking - use for devops Advanced Free Tier Expiry Tracking: renewal dates calendar; idle reclaim risk Oracle; sleeping free services; upgrade triggers
* Devops Advanced Incident Communication - use for devops Advanced Incident Communication: status updates cadence; honest ETA; postmortem blameless; user-facing simple words
* Devops Advanced Object Storage Lifecycle - use for devops Advanced Object Storage Lifecycle: tiering old backups; versioning; public vs signed URLs; egress cost watch
* Devops Advanced Process Manager Pm2 - use for devops Advanced Process Manager Pm2: cluster vs fork; log rotation; startup script; memory restart threshold
* Devops Advanced Systemd Service Units - use for devops Advanced Systemd Service Units: Restart=on-failure; WorkingDirectory; EnvironmentFile permissions; journal limits
* Devops Advanced Tls Renewal Automation - use for devops Advanced Tls Renewal Automation: ACME renewal; expiry alerts 14d; wildcard DNS challenge; test renewal dry-run
* Devops Advanced Windows Hosting Bots - use for devops Advanced Windows Hosting Bots: Task Scheduler; npm.cmd vs ps1 policy; keep laptop awake; cloudflared tunnel restart
* Digitalocean Droplets - use for practical guidance for digitalocean droplets work
* Docker Compose Bots - use for docker Compose Bots: Bot+DB services; env placeholders; volumes; restart policy
* Docker-Patterns - use for docker and Docker Compose patterns for local development, hardened CLI installer
* Dockerfile best practices - use for practical guidance for dockerfile best practices work
* Esports Advanced Stream Delay Policy - use for esports Advanced Stream Delay Policy: stream delay minutes; ghosting prevention; caster info limits; VOD review
* Free Site Deploy Verify - use for check whether the free tier needs a payment card before you propose or build on it. A
* gap-error-monitoring-sentry - use for practical guidance for gap-error-monitoring-sentry work
* Gcp Cloud Run - use for practical guidance for gcp cloud run work
* Gcp Compute Basics - use for practical guidance for gcp compute basics work
* Git Workflow and Versioning - use for structures git workflow practices. Use when making any code change. Use when committing, branching, resolving conflicts, splitting…
* Git-Workflow - use for git workflow patterns including branching strategies, commit conventions, keeping
* GitHub Actions workflows - use for practical guidance for github actions workflows work
* Github-Ops - use for gitHub repository operations, automation, and management. Issue triage, PR
* Hetzner Vps Hosting - use for practical guidance for hetzner vps hosting work
* Issue 123 is blocked by issue 200. - use for "Manage GitHub Issues 2.0 relationships with gh CLI: parent issues, sub-issues, blocked-by, and blocking links."
* Issue-Review - use for review a GitHub issue the way /code-review reviews a PR. Fetches the issue with the
* Kubernetes basics - use for practical guidance for kubernetes basics work
* Kubernetes-Patterns - use for kubernetes workload patterns, resource management, RBAC, probes, autoscaling
* Linux VPS Hardening - use for sSH keys, firewall, fail2ban, updates, least-privilege user, backups off-box
* localagent-linux-agent-setup - use for practical guidance for localagent-linux-agent-setup work
* Netlify ops - use for practical guidance for netlify ops work
* Network-Config-Validation - use for pre-deployment checks for router and switch configuration, including dangerous
* Observability and Instrumentation - use for instruments code so production behavior is visible and diagnosable. Use when adding logging, metrics, tracing, or alerting. Use when…
* Observability-Driven-Testing - use for observability-Driven-Testing workflow and best practices
* openhands - use for aI software engineering agent platform. Reference for autonomous coding agents; needs LLM key + Docker to run
* Oracle Free VPS — things to run - use for practical guidance for oracle free vps — things to run work
* Pr Ready - use for resolve CI failures, merge conflicts, or local branch changes to get a PR ready
* Project-Flow-Ops - use for operate execution flow across GitHub and Linear by triaging issues and pull requests
* Qa Ci Test Pipeline - use for practical guidance for qa ci test pipeline work
* Railway Deployment - use for practical guidance for railway deployment work
* Render Deployment - use for practical guidance for render deployment work
* Render/Railway/Fly hosting - use for practical guidance for render/railway/fly hosting work
* sectool-waf-cloudflare-rules - use for practical guidance for sectool-waf-cloudflare-rules work
* Shipping and Launch - use for prepares production launches. Use when preparing to deploy to production, or when asking what needs to be in place before shipping. Use…
* Synthetic-Monitoring - use for synthetic-Monitoring workflow and best practices
* Terraform IaC basics - use for practical guidance for terraform iac basics work
* Using Git Worktrees - use for starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated…
* Vercel Deploy Env - use for vercel Deploy Env: Env vars; auto-deploy approval; rollback; noindex control
* Vercel deployment ops - use for practical guidance for vercel deployment ops work
* Vercel Edge Functions - use for practical guidance for vercel edge functions work
* Vercel Monitor - use for set up a Codex monitor for Vercel deployments and preview URLs. Use when the user invokes /vercel or $vercel, asks Codex to watch or…
* Vercel-Optimize - use for vercel cost and performance optimization on deployed projects, especially
* Verify a deployed site against its code before reporting it correct - use for read the deployed code and the source data for every price line and claim before you report the site correct
* VPS Linux Admin - use for vPS Linux Admin: systemd/pm2; logs; firewall; updates
* VPS monitoring - use for practical guidance for vps monitoring work
* Workers-Best-Practices - use for cloudflare Workers best practices for production applications. Use when writing
* Writing Skills - use for creating new skills, editing existing skills, or verifying skills work before deployment

### AI & Agents (125) — `ai-agents/`

* 500 AI Agents Projects — index - use for ashishpatel26/500-AI-Agents-Projects index — 500+ AI agent use cases with code links across LangGraph/CrewAI/AutoGen/Agno.…
* Agent Sort - use for build an evidence-backed ECC install plan for a specific repo by sorting skills, commands, rules, hooks, and extras into DAILY vs…
* Agent-Eval - use for head-to-head comparison of coding agents (Claude Code, Aider, Codex, etc.) on
* Agent-Self-Evaluation - use for use after completing any non-trivial task. The agent self-rates its output on 5 axes
* Agentic-Engineering - use for operate as an agentic engineer using eval-first execution, decomposition, and
* Agentic-Os - use for build persistent multi-agent operating systems on Claude Code. Covers kernel
* Ai Advanced Agent Loop Limits - use for ai Advanced Agent Loop Limits: max steps; cost cap; no-progress detection; human approval gates
* Ai Advanced Agent Memory Files - use for ai Advanced Agent Memory Files: durable facts vs daily notes; people pages; correcting memory; privacy in memory
* Ai Advanced Context Window Budgeting - use for ai Advanced Context Window Budgeting: token budget per section; summarise history; tool result trimming; lost-in-middle
* Ai Advanced Cost Per Task Tracking - use for ai Advanced Cost Per Task Tracking: tokens per feature; cheap model routing; cache prompts; budget alerts
* Ai Advanced Embedding Drift - use for ai Advanced Embedding Drift: model change re-embed; versioned indexes; hybrid search; metadata filters
* Ai Advanced Local Model Quantisation Choice - use for ai Advanced Local Model Quantisation Choice: Q4 vs Q8 quality; RAM math; context length cost; speed on laptop CPU
* Ai Advanced Parallel Agent Safety - use for ai Advanced Parallel Agent Safety: independent tasks only; shared file conflicts; merge results; verify claims
* Ai Advanced Prompt Regression Tests - use for ai Advanced Prompt Regression Tests: golden prompts; assert key facts; model upgrade checks; cost per run
* Ai Advanced Rag Evaluation - use for ai Advanced Rag Evaluation: retrieval recall; answer groundedness; citation checks; chunk size experiments
* Ai Advanced Skill Writing Quality - use for ai Advanced Skill Writing Quality: trigger description; workflow steps; pitfalls; reference not code dump
* Ai Advanced Structured Output Repair - use for ai Advanced Structured Output Repair: schema validation; retry with error; partial JSON salvage; enum constraints
* Ai Advanced Subagent Briefing - use for ai Advanced Subagent Briefing: self-contained task; constraints upfront; report format; no transcript reliance
* Ai Agent Architecture - use for practical guidance for ai agent architecture work
* Ai Agent Safety Guardrails - use for practical guidance for ai agent safety guardrails work
* Ai Agent Tool Error Recovery - use for practical guidance for ai agent tool error recovery work
* AI Agent Tool Use - use for aI Agent Tool Use: Verify with tools; point-by-point report; self-check before present; no naming unused skills
* Ai Chatbot Persona - use for practical guidance for ai chatbot persona work
* Ai Code Generation Review - use for practical guidance for ai code generation review work
* Ai Code Review Agent - use for practical guidance for ai code review agent work
* Ai Cost Optimisation Tokens - use for practical guidance for ai cost optimisation tokens work
* Ai Dataset Cleaning - use for practical guidance for ai dataset cleaning work
* Ai Doc Generation - use for practical guidance for ai doc generation work
* Ai Embedding Model Choice - use for practical guidance for ai embedding model choice work
* Ai Llm Evaluation Harness - use for practical guidance for ai llm evaluation harness work
* Ai Llm Finetuning Basics - use for practical guidance for ai llm finetuning basics work
* Ai Llm Routing - use for practical guidance for ai llm routing work
* Ai Local Llm Ollama - use for practical guidance for ai local llm ollama work
* Ai Local Model Quantisation - use for practical guidance for ai local model quantisation work
* Ai Multi Agent Orchestration - use for practical guidance for ai multi agent orchestration work
* Ai Multimodal Vision Apps - use for practical guidance for ai multimodal vision apps work
* Ai Prompt Evaluation - use for practical guidance for ai prompt evaluation work
* Ai Rag Chunking Strategies - use for practical guidance for ai rag chunking strategies work
* Ai Rag Pipeline - use for practical guidance for ai rag pipeline work
* Ai Speech To Text Apps - use for practical guidance for ai speech to text apps work
* Ai Structured Output - use for practical guidance for ai structured output work
* Ai Test Generation - use for practical guidance for ai test generation work
* Ai Text To Speech Apps - use for practical guidance for ai text to speech apps work
* Ai Tool Calling Patterns - use for practical guidance for ai tool calling patterns work
* Ai Vector Db Choice - use for practical guidance for ai vector db choice work
* AI-First-Engineering - use for engineering operating model for teams where AI agents generate a large share of
* AI-Qa-Review - use for aI-Qa-Review workflow and best practices
* Allow prompt batching - use for practical guidance for allow prompt batching work
* Antigravity prompt writing - use for practical guidance for antigravity prompt writing work
* Autonomous-Agent-Harness - use for transform Claude Code into a fully autonomous agent system with persistent memory
* Autonomous-Loops - use for patterns and architectures for autonomous Claude Code loops — from simple
* Code Review and Quality - use for conducts multi-axis code review. Use before merging any change. Use when reviewing code written by yourself, another agent, or a human.…
* Colibri offline LLM - use for claim large model on laptop no GPU. Source @scalebysarthak. Unverified, check repo/hardware
* Config-Gc - use for garbage collection for your Claude Code configuration. Periodically scans ~/.claude
* Context Engineering - use for optimizes agent context setup. Use when starting a new session, when agent output quality degrades, when switching between tasks, or…
* Context-Budget - use for routes live context checks to the native Codex or Claude Code meter without scanning
* Continuous-Agent-Loop - use for patterns for continuous autonomous agent loops with quality gates, evals, and recovery
* Cost-Tracking - use for track and report Claude Code token usage, spending, and budgets from the local ECC
* Council-Multi-Model - use for add one optional external Codex critique after the existing council has produced a
* Coverage-Analysis - use for coverage-Analysis workflow and best practices
* Craft Anything - use for claude plugin/MCP tools claim 320 tools. Source @emricbuilds. Verify repo/license/permissions before any install
* Data-Scraper-Agent - use for build a fully automated AI-powered data collection agent for any public source — job
* Delivery-Gate - use for stop hook that blocks Claude from finishing until quality checks pass. Detects
* Dispatching Parallel Agents - use for facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
* dmux Workflows - use for multi-agent orchestration using dmux (tmux pane manager for AI agents). Patterns for parallel agent workflows across Claude Code, Codex,…
* Enterprise-Agent-Ops - use for operational controls for long-lived or cloud-hosted agent systems — runtime lifecycle
* Executing Plans - use for executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution, or no…
* Firestore Data Modeling - use for practical guidance for firestore data modeling work
* Foundation-Models-On-Device - use for apple FoundationModels framework for on-device LLM — text generation, guided
* FreeHand minimal agent - use for microsoft minimal AI agent, one bash tool ~200-word prompt. Source @kunaluxui
* google-free-ai-tools-2026 - use for google free AI tools list incl Stitch (@ayushman.pandita). Verify each tool limits/pricing; Stitch already connected
* Graphify - use for codebase map for Claude search-first. Source @buildbya.ditya. Verify before install
* gstack — engineering team skills - use for garry Tan's gstack index — 60+ engineering-team skills for coding agents (office-hours, plan reviews, /review, /qa, /gstack-ship,…
* Hackthebox - use for hackTheBox platform operations and automations to solve challenges, machines and
* Inherit-Legacy-Style - use for prevent AI style drift on legacy projects by scanning the codebase for implicit
* Iterative-Retrieval - use for pattern for progressively refining context retrieval to solve the subagent context
* Karpathy rules CLAUDE.md - use for 4 rules stop over-engineering/silent guessing/breaking working code. Source @iamraj4u_
* LLM Cost Control - use for lLM Cost Control: Cheap model subtasks; cache; token budget approval for eval loops
* LLM-Promptfoo - use for lLM-Promptfoo workflow and best practices
* localagent-agent-backup-export - use for practical guidance for localagent-agent-backup-export work
* localagent-agent-cost-budgeting - use for practical guidance for localagent-agent-cost-budgeting work
* localagent-agent-evaluation - use for practical guidance for localagent-agent-evaluation work
* localagent-agent-persona-rules - use for practical guidance for localagent-agent-persona-rules work
* localagent-agent-progress-reporting - use for practical guidance for localagent-agent-progress-reporting work
* localagent-agent-rules-packaging - use for practical guidance for localagent-agent-rules-packaging work
* localagent-agent-sandbox-safety - use for practical guidance for localagent-agent-sandbox-safety work
* localagent-antigravity-workflow - use for practical guidance for localagent-antigravity-workflow work
* localagent-claude-code-setup - use for practical guidance for localagent-claude-code-setup work
* localagent-coding-agent-workflow - use for practical guidance for localagent-coding-agent-workflow work
* localagent-free-model-routing - use for practical guidance for localagent-free-model-routing work
* localagent-friend-agent-handover - use for practical guidance for localagent-friend-agent-handover work
* localagent-local-rag-docs - use for practical guidance for localagent-local-rag-docs work
* localagent-mcp-tool-safety - use for practical guidance for localagent-mcp-tool-safety work
* localagent-ollama-model-choice - use for practical guidance for localagent-ollama-model-choice work
* localagent-ollama-setup - use for practical guidance for localagent-ollama-setup work
* localagent-phone-agent-relay - use for practical guidance for localagent-phone-agent-relay work
* localagent-skills-folder-structure - use for practical guidance for localagent-skills-folder-structure work
* localagent-windows-agent-setup - use for practical guidance for localagent-windows-agent-setup work
* Magpie — every agent's model, one place - use for magpie (yetone/magpie) — local gateway/menu-bar app routing any coding agent to any model/plan (Claude Code on Kimi, Codex on DeepSeek)…
* MCP-Agent-Scan - use for mCP-Agent-Scan workflow and best practices
* Milnge token pools - use for aggregate free AI tiers usage tracking. Source @typo.with.harsh. ToS/account risk, never connect production keys/accounts without approval
* Module Governance - use for establish or maintain a business module's local agent instructions, domain-context links, and interface ownership when implementing a…
* Nod personal agent - use for open-source Apache-2.0 personal agent by n8n, local, approval-based. Source @lavin_creator. Reference only
* Openclaw-Persona-Forge - use for ■ OpenClaw AI Agent ■■■■■■■■■■■■■■■■■■■■■■■■
* OpenMausBot — team of agents in a chat app - use for openMausBot (milind-soni) — open-source local-first chat app where each bot is a real Claude/Codex/Grok agent with its own personality,…
* Operator-Approval-Loop - use for operator approval contract with internal filing notices for agent-drafted outbound
* Paperclip — run agents like a company - use for paperclip index — open-source control plane to run AI agents like a company (org chart, CEO/CTO agents, goals, budgets, approvals). MIT…
* Path Traversal Defense - use for normalize paths, base dir check, reject ../, zip slip on extract, symlinks
* Prompt Engineering Practical - use for prompt Engineering Practical: Exact rules; examples; output format; Antigravity combined prompt
* Prompt framework - use for role, Objective, Context, Instructions, Reasoning, Output Format. Source @iamraj4u_
* Prompt-Caching-Strategy - use for prompt-Caching-Strategy workflow and best practices
* Prompt-Optimizer - use for analyze draft prompts, detect intent and missing context, match ECC commands, skills
* Pwa Install Prompts - use for practical guidance for pwa install prompts work
* Ralph PRD Converter - use for "Convert PRDs to prd.json format for the Ralph autonomous agent system. Use when you have an existing PRD and need to convert it to…
* Ralphinho-Rfc-Pipeline - use for split an RFC into a multi-agent execution DAG — decompose into work units with
* Recursive-Decision-Ledger - use for run repeated rollouts ("Prime Gauss" style recursive prompting) while keeping an
* Roo Code - use for auto-switch AI models on quota limits. Source @iamraj4u_. Check ToS/account risk
* Skill Host Compatibility - use for lint ECC skills for Codex/Cursor-safe frontmatter and Claude-only substitutions before a skill PR
* Subagent-Driven Development - use for executing implementation plans with independent tasks in the current session
* Subscription Business Model - use for practical guidance for subscription business model work
* Taint-Trace - use for improves taint-analysis coverage and precision by using Trailmark graphs to repair
* Team-Agent-Orchestration - use for run team-based orchestration for agent squads: work items with owners and scope
* Team-Builder - use for interactive picker that discovers available agent personas via the claude agents
* Using Agent Skills - use for discovers and invokes agent skills. Use when starting a session, or when you need to decide which skill or workflow applies to the piece…
* Verification Loop Skill - use for "A comprehensive verification system for Claude Code sessions. Use when verifying a Claude Code session's work before claiming it is…

### Mobile & Android (34) — `mobile-android/`

* ADB basics safely - use for practical guidance for adb basics safely work
* Android ADB Automation - use for android ADB Automation: ADB commands; confirm before send/pay/delete; device permissions
* Android Advanced Foreground Service Rules - use for android Advanced Foreground Service Rules: service types; persistent notification; battery exemptions; Play policy
* Android Advanced Notification Channels - use for android Advanced Notification Channels: channel importance; grouping; quiet hours; action buttons
* Android Advanced Workmanager Reliability - use for android Advanced Workmanager Reliability: constraints network/charging; unique work; backoff; expedited limits
* Background work Android - use for practical guidance for background work android work
* Battery optimisation help - use for practical guidance for battery optimisation help work
* Build proper APKs - use for practical guidance for build proper apks work
* Deep links Android - use for practical guidance for deep links android work
* Draft WhatsApp replies - use for practical guidance for draft whatsapp replies work
* Group announcements - use for practical guidance for group announcements work
* Mobile Analytics Setup - use for practical guidance for mobile analytics setup work
* Mobile App Store Optimisation - use for practical guidance for mobile app store optimisation work
* Mobile Crash Reporting - use for practical guidance for mobile crash reporting work
* Mobile Deep Linking Advanced - use for practical guidance for mobile deep linking advanced work
* Mobile In App Purchases - use for practical guidance for mobile in app purchases work
* Mobile Nav Patterns - use for bottom nav vs drawer, sticky CTA, thumb reach, 375px check, no horizontal scroll
* Mobile Offline Sync - use for practical guidance for mobile offline sync work
* Mobile Push Notifications - use for practical guidance for mobile push notifications work
* Mobile screenshot self-check - use for practical guidance for mobile screenshot self-check work
* Notification history workflow - use for practical guidance for notification history workflow work
* Offline-first mobile - use for practical guidance for offline-first mobile work
* Phone buying checklist India - use for practical guidance for phone buying checklist india work
* Phone file organisation - use for practical guidance for phone file organisation work
* Qa Advanced Mobile Device Matrix - use for qa Advanced Mobile Device Matrix: low-end Android; small screens; gesture nav; font scaling large
* Qa Mobile Testing Checklist - use for practical guidance for qa mobile testing checklist work
* Responsive Mobile First - use for responsive Mobile First: 375/390 check; no horizontal scroll; sticky CTA; tap targets
* Share sheet integration - use for practical guidance for share sheet integration work
* Tasker/MacroDroid automation - use for practical guidance for tasker/macrodroid automation work
* Test on real Android devices - use for practical guidance for test on real android devices work
* Wake word on phone - use for practical guidance for wake word on phone work
* Whatsapp Advanced Broadcast Ethics - use for whatsapp Advanced Broadcast Ethics: opt-in only; frequency caps; opt-out honour; no spam lists
* Whatsapp Advanced Quick Replies System - use for whatsapp Advanced Quick Replies System: saved replies library; personalise name; approval before send; do-not-touch contacts
* WhatsApp Business catalog setup - use for practical guidance for whatsapp business catalog setup work

### Esports & Gaming (32) — `esports-gaming/`

* Business Advanced Gaming Zone Offers - use for business Advanced Gaming Zone Offers: off-peak offers; student pricing; group packs; no fake discounts
* Dispute handling - use for practical guidance for dispute handling work
* Esports Advanced Archive Season Data - use for esports Advanced Archive Season Data: season export; role cleanup; channel archive vs delete; stats retention
* Esports Advanced Cheat Report Triage - use for esports Advanced Cheat Report Triage: evidence standards; no public accusation; ban list sharing ethics; appeal
* Esports Advanced Client Handover Training - use for esports Advanced Client Handover Training: manager training doc; live checklist walkthrough; support window; rollback plan
* Esports Advanced Group Divide Fairness - use for esports Advanced Group Divide Fairness: balanced group sizes; seeded split; rematch avoidance; publish divide proof
* Esports Advanced Points Tiebreakers - use for esports Advanced Points Tiebreakers: WWCD tiebreak; kill tiebreak; head-to-head; publish rules upfront
* Esports Advanced Prize Payout Tracking - use for esports Advanced Prize Payout Tracking: winner verification; UPI payout proof; tax note; public payout post
* Esports Advanced Qualification Cutoffs - use for esports Advanced Qualification Cutoffs: top-N advance; cutoff announcement; reserve teams; tie at cutoff
* Esports Advanced Referee Workflow - use for esports Advanced Referee Workflow: referee checklist; room creation; slot verification in lobby; incident log
* Esports Advanced Registration Fraud Checks - use for esports Advanced Registration Fraud Checks: duplicate UID; same team re-register; fake screenshots; manual review queue
* Esports Advanced Registration Open Announce - use for esports Advanced Registration Open Announce: ping role only; tourneyping discipline; open/close times IST; format link
* Esports Advanced Result Screenshot Intake - use for esports Advanced Result Screenshot Intake: result format; placement+kills parse; dispute window; evidence retention
* Esports Advanced Slot List Publishing - use for esports Advanced Slot List Publishing: confirmed list format; edit-in-place updates; no slot-count spam; pin latest
* Esports Anti Cheat Policy - use for practical guidance for esports anti cheat policy work
* Esports Broadcast Production - use for practical guidance for esports broadcast production work
* Esports Caster Basics - use for practical guidance for esports caster basics work
* Esports Channel Order - use for esports Channel Order: info updates schedule rules roadmap how-to-register ss-verify register-here confirmed-teams help-chat; SS off…
* Esports Player Scouting - use for practical guidance for esports player scouting work
* Esports Prize Distribution - use for practical guidance for esports prize distribution work
* Esports Sponsorship Deck - use for practical guidance for esports sponsorship deck work
* Esports Team Management - use for practical guidance for esports team management work
* gamedev-esports-stats-tracking - use for practical guidance for gamedev-esports-stats-tracking work
* Gaming Pc Build India - use for practical guidance for gaming pc build india work
* Gaming Peripherals Guide - use for practical guidance for gaming peripherals guide work
* IDP distribution - use for practical guidance for idp distribution work
* Pitch tournament sponsorship - use for practical guidance for pitch tournament sponsorship work
* Run esports community ops - use for practical guidance for run esports community ops work
* Scrim Management - use for scrim Management: T3/T2/T1; 12 slots max; first messages verified before tick; lock full
* Scrim management - use for practical guidance for scrim management work
* Tournament archive cleanup - use for practical guidance for tournament archive cleanup work
* Tournament Slot Divide - use for tournament Slot Divide: Divide lock; already-divided check; balanced groups; remainder handling 0/1/11/12/13/25

### Business & Productivity (71) — `business-productivity/`

* Analytics-Tracking-Testing - use for analytics-Tracking-Testing workflow and best practices
* Backup & Restore Drill - use for automated DB backup, test restore, retention, encrypt, document steps
* Benchmark-Optimization-Loop - use for benchmark-Optimization-Loop workflow and best practices
* Brainstorming - use for "You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or…
* Burpsuite-Project-Parser - use for searches and explores Burp Suite project files (.burp) from the command line. Use
* Business Advanced Feedback To Action - use for business Advanced Feedback To Action: weekly review ritual; fix top complaint; close loop with customer; rating trend
* Business Advanced Local Partnerships - use for business Advanced Local Partnerships: college fests; cafe cross-promo; influencer local; track referral codes
* Cashflow Management Small Business - use for practical guidance for cashflow management small business work
* Client Email Writing - use for practical guidance for client email writing work
* Conflict Resolution Team - use for practical guidance for conflict resolution team work
* Container-Grype - use for container-Grype workflow and best practices
* Contract-Testing - use for contract-Testing workflow and best practices
* data-excel-automation - use for practical guidance for data-excel-automation work
* Detection-Sigma - use for detection-Sigma workflow and best practices
* Dev-Team - use for simulate a collaborative dev team session where multiple role-based personas (PM
* Documenso — document signing (DocuSign alternative) - use for documenso — open-source document signing platform, DocuSign alternative. Reference only; the project has no current signing need, set up…
* Document Templating - use for practical guidance for document templating work
* Documentation Writing Clear - use for practical guidance for documentation writing clear work
* Email Newsletter Growth - use for practical guidance for email newsletter growth work
* Email-Testing - use for email-Testing workflow and best practices
* Evidence-Redaction - use for review and sanitize screenshots, request/response excerpts, logs, documents and
* Exploratory-Testing - use for exploratory-Testing workflow and best practices
* gap-project-handover-checklist - use for practical guidance for gap-project-handover-checklist work
* Google-Workspace-Ops - use for operate across Google Drive, Docs, Sheets, and Slides as one workflow surface for
* Iac-Checkov - use for iac-Checkov workflow and best practices
* Invoicing Payment Terms - use for practical guidance for invoicing payment terms work
* K6-Test-Maintenance - use for k6-Test-Maintenance workflow and best practices
* Keep clients updated without spam - use for practical guidance for keep clients updated without spam work
* Living-Docs-Governance - use for keep a long-lived project's documentation from rotting by assigning existing project
* Nutrient-Document-Processing - use for process, convert, OCR, extract, redact, sign, and fill documents using the Nutrient
* Opensource-Pipeline - use for open-source pipeline: fork, sanitize, and package private projects for safe public
* Payloads-Allthethings - use for payloads-Allthethings workflow and best practices
* Payment-Testing - use for payment-Testing workflow and best practices
* Pdf - use for use this skill whenever the user wants to do anything with PDF files. This includes
* Performance-Testing - use for performance-Testing workflow and best practices
* Plan-Orchestrate - use for read a plan document, decompose it into steps, classify each step, and emit the
* Post-Patch-Validation - use for post-Patch-Validation workflow and best practices
* PRD Generator - use for "Generate a Product Requirements Document (PRD) for a new feature. Use when planning a feature, starting a new project, or when asked to…
* Productivity Advanced Decision Journal - use for productivity Advanced Decision Journal: record decision+reason; review outcome; bias check; small bets
* Project Planning Kanban - use for practical guidance for project planning kanban work
* Proposal Presentation Skills - use for practical guidance for proposal presentation skills work
* Qa Payment Flow Testing - use for practical guidance for qa payment flow testing work
* Release-Readiness - use for release-Readiness workflow and best practices
* Remote Team Communication - use for practical guidance for remote team communication work
* Review-Whitebox - use for review-Whitebox workflow and best practices
* Risk-Based-Testing - use for risk-Based-Testing workflow and best practices
* Sarif-Parsing - use for sarif-Parsing workflow and best practices
* Sbom-Syft - use for sbom-Syft workflow and best practices
* Sca-Slopsquat - use for sca-Slopsquat workflow and best practices
* Sca-Trivy - use for sca-Trivy workflow and best practices
* Selector-Drift-Recovery - use for selector-Drift-Recovery workflow and best practices
* Skill saving workflow - use for practical guidance for skill saving workflow work
* Spec-Driven Development - use for creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when…
* stirling-pdf - use for self-hosted PDF toolkit: merge/split/convert/OCR. Use for PDF operations locally
* Stitch SITE.md Skill - use for analyze a project description or site requirements and synthesize a project constitution into SITE.md for the Stitch Build Loop
* Supply-Chain-Cosign - use for supply-Chain-Cosign workflow and best practices
* Terminal-Ops - use for evidence-first repo execution workflow for ECC. Use when the user wants a command
* Test-Data-Management - use for test-Data-Management workflow and best practices
* Test-Environments - use for test-Environments workflow and best practices
* Test-Planning - use for test-Planning workflow and best practices
* Test-Reliability - use for test-Reliability workflow and best practices
* Test-Strategy - use for test-Strategy workflow and best practices
* Test-Suite-Curation - use for test-Suite-Curation workflow and best practices
* Unit-Testing - use for unit-Testing workflow and best practices
* Upi Payment Safety - use for practical guidance for upi payment safety work
* Verify price and stock on the stores the user named - use for this amends the shipped shopping skill for answers where the user names the only stores to use, such as two marketplaces and no others.…
* Webapp-Nikto - use for webapp-Nikto workflow and best practices
* Webapp-SQLmap - use for webapp-SQLmap workflow and best practices
* Workflow Self Check Before Present - use for list every visible way to start each action across the homepage, menu, navigation
* Workflow Self Check Before Presenting - use for list every visible way to start each action across the homepage, menu, navigation, cards, bottom bar, detail pages, and bot commands and…
* Wrangler - use for run or troubleshoot Wrangler CLI commands in existing projects that still have a

### Testing & Quality (43) — `testing-quality/`

* Backup Restore Plan - use for backup Restore Plan: DB backup test restore; zip placeholders; 30-day host backup windows
* Collect testimonials - use for practical guidance for collect testimonials work
* Competitive Platform Analysis - use for scoping a competitive landscape — identifying, categorising, and score-filtering a competitor set before any benchmarking begins.…
* Competitive Report Structure - use for use after benchmark-methodology has produced scored competitor profile cards. Assembles findings into a decision-grade report: landscape…
* data-ab-testing-statistics - use for practical guidance for data-ab-testing-statistics work
* data-quality-checks - use for practical guidance for data-quality-checks work
* Doubt-Driven Development - use for subjects every non-trivial decision to a fresh-context adversarial review before it stands. Use when you want every assumption…
* Finishing a Development Branch - use for implementation is complete, all tests pass, and you need to decide how to integrate the work
* Get Shit Done - use for split big builds into PLAN BUILD TEST LAUNCH phases, kill context rot. Sources @shaheer__build @iamraj4u_
* Idea Refine - use for refines raw ideas into sharp, actionable concepts through structured divergent and convergent thinking. Use when an idea is still vague,…
* K6 - use for generate, validate, and review k6 test scripts — load, stress, spike, soak, smoke
* Load balancing - use for practical guidance for load balancing work
* Module Regression Ledger - use for govern cross-module regression in large repositories with a REGRESSION.md ledger that records each module's downstream consumers and…
* Performance Advanced Db Slow Query Hunt - use for performance Advanced Db Slow Query Hunt: pg_stat_statements; top by total time; index candidates; N+1 detection
* Qa Acceptance Criteria - use for practical guidance for qa acceptance criteria work
* Qa Advanced Concurrency Testing - use for qa Advanced Concurrency Testing: parallel registrations; double divide click; race assertions; deterministic seeds
* Qa Advanced Data Migration Testing - use for qa Advanced Data Migration Testing: copy prod-like data; row counts checksum; rollback script; downtime window
* Qa Advanced Fake Time Testing - use for qa Advanced Fake Time Testing: clock mocking; registration open/close; timezone IST edges; expiry flows
* Qa Advanced Localisation Qa - use for qa Advanced Localisation Qa: Telugu text overflow; date/number formats; RTL not needed check; missing keys
* Qa Advanced Permission Matrix Testing - use for qa Advanced Permission Matrix Testing: role x action table; channel override cases; bot hierarchy cases; negative tests
* Qa Advanced Property Based Testing - use for qa Advanced Property Based Testing: invariants; generators; shrinking failures; parser/points math use
* Qa Advanced Release Smoke Suite - use for qa Advanced Release Smoke Suite: critical paths only; fresh unzip build; login+core flow; rollback trigger
* Qa Advanced Snapshot Testing Discipline - use for qa Advanced Snapshot Testing Discipline: review diffs truly; small snapshots; update policy; no blind -u
* Qa Advanced Test Pyramid Balance - use for qa Advanced Test Pyramid Balance: unit many e2e few; integration middle; contract tests; flaky quarantine
* Qa Exploratory Testing - use for practical guidance for qa exploratory testing work
* Qa Integration Testing - use for practical guidance for qa integration testing work
* Qa Load Testing Basics - use for practical guidance for qa load testing basics work
* Qa Localization Testing - use for practical guidance for qa localization testing work
* Qa Notification Testing - use for practical guidance for qa notification testing work
* Qa Offline Mode Testing - use for practical guidance for qa offline mode testing work
* Qa Performance Budget - use for practical guidance for qa performance budget work
* Qa Release Checklist - use for practical guidance for qa release checklist work
* Qa Test Data Management - use for practical guidance for qa test data management work
* Qa Unit Test Patterns - use for practical guidance for qa unit test patterns work
* Regression-Sweep - use for re-validates every previously-confirmed finding against its current target — detects
* sectool-csrf-defense-testing - use for practical guidance for sectool-csrf-defense-testing work
* sectool-ssrf-defense-testing - use for practical guidance for sectool-ssrf-defense-testing work
* sectool-tls-ssl-testing - use for practical guidance for sectool-tls-ssl-testing work
* SSRF Testing - use for uRL fetch features, internal metadata endpoints blocked, allowlist, redirect handling, DNS rebinding awareness
* Tasker MacroDroid - use for tasker MacroDroid: Triggers/actions; battery; permission scope; test on device
* Test-Driven-Development Addyosman - use for drives development with tests using the red-green-refactor loop. Use when
* Usability Testing - use for practical guidance for usability testing work
* Windows-Desktop-E2E - use for e2E testing for Windows native desktop apps (WPF, WinForms, Win32/MFC, Qt) using

## Casual / less-useful skills (325) — `casual/`

Kept for completeness, grouped in sub-folders. Grab these only when a project needs them.


### casual/data-science-and-ml (27)

* data-numpy-basics - use for practical guidance for data-numpy-basics work
* data-python-pandas - use for practical guidance for data-python-pandas work
* Huashu Design (adapted for the project) - use for huashu Design method — HTML-native design delivery: show 3 real visual directions first and let the project pick, brand-asset protocol,…
* Machine Learning Engineering Workflow - use for production machine-learning engineering workflow for data contracts, reproducible training, model evaluation, deployment, monitoring,…
* MengTo Skills (adapted for the project) - use for mengTo's agent-skills method — reference-driven web design: video-to-superprompt, HTML-to-interaction-prompts, full-page capture,…
* Ml-Adoption-Playbook - use for end-to-end methodology for AI agents and software engineers to add machine learning
* ml-anomaly-detection - use for practical guidance for ml-anomaly-detection work
* ml-classification-metrics - use for practical guidance for ml-classification-metrics work
* ml-computer-vision-basics - use for practical guidance for ml-computer-vision-basics work
* ml-cost-latency-optimisation - use for practical guidance for ml-cost-latency-optimisation work
* ml-data-labelling-quality - use for practical guidance for ml-data-labelling-quality work
* ml-embeddings-semantic-search - use for practical guidance for ml-embeddings-semantic-search work
* ml-experiment-tracking - use for practical guidance for ml-experiment-tracking work
* ml-feature-engineering - use for practical guidance for ml-feature-engineering work
* ml-model-deployment-api - use for practical guidance for ml-model-deployment-api work
* ml-model-evaluation - use for practical guidance for ml-model-evaluation work
* ml-nlp-text-classification - use for practical guidance for ml-nlp-text-classification work
* ml-ocr-document-ai - use for practical guidance for ml-ocr-document-ai work
* ml-prompt-vs-finetune - use for practical guidance for ml-prompt-vs-finetune work
* ml-recommendation-systems - use for practical guidance for ml-recommendation-systems work
* ml-regression-basics - use for practical guidance for ml-regression-basics work
* ml-scikit-learn-pipeline - use for practical guidance for ml-scikit-learn-pipeline work
* ml-supervised-basics - use for practical guidance for ml-supervised-basics work
* ml-time-series-forecasting - use for practical guidance for ml-time-series-forecasting work
* ml-xgboost-lightgbm - use for practical guidance for ml-xgboost-lightgbm work
* Pytorch-Patterns - use for pyTorch deep learning patterns and best practices for building robust, efficient, and
* Recsys-Pipeline-Architect - use for design composable recommendation, ranking, and feed pipelines using the six-stage

### casual/finance-and-crypto (17)

* Ai Advanced Eval Rubric Design - use for ai Advanced Eval Rubric Design: scored criteria; human spot-check; failure taxonomy; regression suite
* Android Advanced Biometric Prompt Ux - use for android Advanced Biometric Prompt Ux: fallback PIN; error messages; crypto binding; timeout relock
* Business Advanced Inventory Snacks Drinks - use for business Advanced Inventory Snacks Drinks: stock counts; expiry dates; supplier rates; wastage tracking
* Constant-Time-Analysis - use for detects timing side-channel vulnerabilities in cryptographic code. Use when
* Constant-Time-Testing - use for measures timing side channels in cryptographic implementations by running them
* Cryptography - use for cryptanalysis techniques — lattice attacks, padding oracles, weak-RNG exploitation
* Investor Materials - use for create and update pitch decks, one-pagers, investor memos, accelerator applications, financial models, and fundraising materials. Use…
* Investor Outreach - use for draft cold emails, warm intro blurbs, follow-ups, update emails, and investor communications for fundraising. Use when the user wants…
* Market Research - use for conduct market research, competitive analysis, investor due diligence, and industry intelligence with source attribution and…
* Mutation-Testing - use for configures mewt or muton campaigns, analyzes surviving mutants, and investigates
* Osint-Investigation - use for sparse-clue OSINT investigation methodology for extracting overlooked leads
* OWASP Top 10 Checklist - use for broken access, crypto, injection, insecure design, misconfig, vulnerable components, auth, integrity, logging, SSRF
* Skill-Stocktake - use for auditing Claude skills and commands for quality. Supports Quick Scan
* Stock Market Basics India - use for practical guidance for stock market basics india work
* Tax Basics India Freelance - use for practical guidance for tax basics india freelance work
* Video Advanced Broll Coverage - use for video Advanced Broll Coverage: shot list per line; cutaway timing; stock vs screen record; licence check
* Whatsapp Advanced Catalog Product Photos - use for whatsapp Advanced Catalog Product Photos: square crops; price clarity; stock status; order message template

### casual/game-development (36)

* Blender MCP — AI-driven Blender (MCP for Blender) - use for blender MCP (MCP for Blender) reference — AI controls Blender via MCP server + addon for 3D scene building/rendering. Heavy tool; use…
* Blender-Motion-State-Inspection - use for inspects Blender characters, rigs, poses, animation retargeting, ground contact, facing
* Cal.diy (replaces Calendly) - use for cal.diy — MIT community edition of Cal.com, self-hosted Calendly alternative for one person's booking pages. Reference only; maintainers…
* Community Led Growth - use for practical guidance for community led growth work
* Game Community Events - use for practical guidance for game community events work
* gamedev-ai-npc-behaviour - use for practical guidance for gamedev-ai-npc-behaviour work
* gamedev-anti-cheat-basics - use for practical guidance for gamedev-anti-cheat-basics work
* gamedev-game-accessibility - use for practical guidance for gamedev-game-accessibility work
* gamedev-game-analytics - use for practical guidance for gamedev-game-analytics work
* gamedev-game-design-loop - use for practical guidance for gamedev-game-design-loop work
* gamedev-game-economy-balance - use for practical guidance for gamedev-game-economy-balance work
* gamedev-game-state-management - use for practical guidance for gamedev-game-state-management work
* gamedev-godot-basics - use for practical guidance for gamedev-godot-basics work
* gamedev-leaderboard-elo - use for practical guidance for gamedev-leaderboard-elo work
* gamedev-level-design - use for practical guidance for gamedev-level-design work
* gamedev-liveops-events - use for practical guidance for gamedev-liveops-events work
* gamedev-matchmaking-lobby - use for practical guidance for gamedev-matchmaking-lobby work
* gamedev-mobile-game-ux - use for practical guidance for gamedev-mobile-game-ux work
* gamedev-multiplayer-netcode - use for practical guidance for gamedev-multiplayer-netcode work
* gamedev-phaser-web-games - use for practical guidance for gamedev-phaser-web-games work
* gamedev-physics-collision - use for practical guidance for gamedev-physics-collision work
* gamedev-pixel-art-basics - use for practical guidance for gamedev-pixel-art-basics work
* gamedev-procedural-generation - use for practical guidance for gamedev-procedural-generation work
* gamedev-save-system-cloud - use for practical guidance for gamedev-save-system-cloud work
* gamedev-sound-design-game - use for practical guidance for gamedev-sound-design-game work
* gamedev-sprite-animation - use for practical guidance for gamedev-sprite-animation work
* gamedev-tournament-bracket - use for practical guidance for gamedev-tournament-bracket work
* gamedev-unity-basics - use for practical guidance for gamedev-unity-basics work
* Godot-Patterns - use for idiomatic Godot 4 GDScript patterns - static typing, scene and node design, signals
* Godot-Testing - use for testing Godot 4 GDScript projects - a zero-dependency headless check scene
* Moderation policy writing - use for practical guidance for moderation policy writing work
* OpenProject (replaces Asana) - use for openProject — GPL project management (tasks, boards, Gantt, agile, time tracking), Asana/Jira alternative, self-hosted Community edition…
* PixelFX — 244 pixel art effects as code - use for pixelFX reference — 244 procedural pixel-art VFX/animations as code, sprite-sheet export, acted character moves. Use for pixel effects,…
* Poly Haven - use for free textures/models/HDRI lighting for Blender/3D. Source @rahux.ai
* Three.js-Shaders - use for custom GLSL vertex and fragment shaders: uniforms, varyings, shader chunks
* threejs-shader-basics - use for practical guidance for threejs-shader-basics work

### casual/general (171)

* Anthropic Algorithmic Art - use for creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating…
* Architecture-Decision-Records - use for capture architectural decisions as numbered ADR markdown files in docs/adr/ with
* Astro static sites - use for practical guidance for astro static sites work
* Blueprint - use for turn a one-line objective into a step-by-step construction plan for multi-session
* Bot uptime keepalive - use for practical guidance for bot uptime keepalive work
* Capacitor Native Bridge - use for practical guidance for capacitor native bridge work
* Cassandra Basics - use for practical guidance for cassandra basics work
* CDN caching - use for practical guidance for cdn caching work
* Chrome-Devtools-Cli - use for use this skill to write shell scripts or run shell commands to automate tasks in the
* Clickhouse Analytics - use for practical guidance for clickhouse analytics work
* Cloud cost optimisation - use for practical guidance for cloud cost optimisation work
* Code Review Reception - use for receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable -…
* Code Simplification - use for simplifies code for clarity. Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read,…
* Code-Maturity-Assessor - use for systematic code maturity assessment using Trail of Bits' 9-category framework
* Code-Tour - use for create CodeTour `.tour` files — persona-targeted, step-by-step walkthroughs with real
* Codebase-Onboarding - use for analyze an unfamiliar codebase and generate a structured onboarding guide with
* Collaborate with creators - use for practical guidance for collaborate with creators work
* Communication Advanced Saying No Politely - use for communication Advanced Saying No Politely: scope boundary; alternative offer; price for extra; written confirmation
* Composio - use for connect many apps via one integration layer. Least privilege, keys env only
* Connections-Optimizer - use for reorganize the user's X and LinkedIn network with review-first pruning, add/follow
* Continuous-Learning - use for [DEPRECATED - use continuous-learning-v2] Legacy v1 stop-hook skill extractor. v2 is
* Continuous-Learning-V2 - use for instinct-based learning system that observes sessions via hooks, creates atomic
* Conventional-Commit-Review - use for reviews staged changes and drafts a Conventional Commits-compliant commit
* Cpp Memory Management - use for practical guidance for cpp memory management work
* Cpp Modern Cpp Basics - use for practical guidance for cpp modern cpp basics work
* Credit Card Responsible Use - use for practical guidance for credit card responsible use work
* Cross Cultural Communication - use for practical guidance for cross cultural communication work
* CSRF Protection - use for sameSite cookies, CSRF tokens for state-changing, Origin check, GET must not mutate
* Cve-Risk-Score - use for retrieve CVE risk scores from NVD. Auto-invoked whenever a CVE ID is mentioned to
* data-etl-pipelines - use for practical guidance for data-etl-pipelines work
* data-privacy-anonymisation - use for practical guidance for data-privacy-anonymisation work
* data-sql-analytics - use for practical guidance for data-sql-analytics work
* Data-Throughput-Accelerator - use for diagnose and accelerate large data movement — ingestion, backfill, export, ETL
* data-warehouse-basics - use for practical guidance for data-warehouse-basics work
* Db Backup Point In Time - use for practical guidance for db backup point in time work
* Db Connection Pooling - use for practical guidance for db connection pooling work
* Db Jsonb Patterns - use for practical guidance for db jsonb patterns work
* Db Multi Tenant Isolation - use for practical guidance for db multi tenant isolation work
* Db Schema Migrations Safe - use for practical guidance for db schema migrations safe work
* Decision Making Frameworks - use for practical guidance for decision making frameworks work
* Diagnosing Superpowers - use for a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, a…
* Docx - use for use this skill whenever the user wants to create, read, edit, or manipulate Word
* Domain Context and Decision Handoff - use for govern stable domain context with a narrowly scoped CONTEXT.md when needed, and route hard-to-reverse decisions to ECC's existing…
* Domain/DNS management - use for practical guidance for domain/dns management work
* Drizzle Orm Patterns - use for practical guidance for drizzle orm patterns work
* DSA patterns - use for hash map, sliding window etc one pattern daily. Source @devnest.learn
* Duckdb Analytics - use for practical guidance for duckdb analytics work
* Dynamodb Single Table - use for practical guidance for dynamodb single table work
* Elasticsearch Search Basics - use for practical guidance for elasticsearch search basics work
* Emergency Fund Planning - use for practical guidance for emergency fund planning work
* Env Config Management - use for .env.example placeholders, validate on startup, fail clear if missing, never commit real .env
* Error Handling Patterns - use for error Handling Patterns: User-readable errors; no silent fail; retry bounds; partial-failure recovery
* Fast Anything — speed up apps - use for practical guidance for fast anything — speed up apps work
* Feedback Giving Receiving - use for practical guidance for feedback giving receiving work
* FF UID lookup ethics - use for practical guidance for ff uid lookup ethics work
* Fix Dependabot - use for fix a Dependabot PR by updating all monorepo instances of the dependency, running bun install, and pushing
* Flyio Global Apps - use for practical guidance for flyio global apps work
* Focus Deep Work - use for practical guidance for focus deep work work
* Free Tier Cost Tracking - use for track limits/expiry dates, warn before expiry, no signup/spend without go-ahead, free-for-dev check first
* gap-caching-invalidation - use for practical guidance for gap-caching-invalidation work
* gap-changelog-release-notes - use for practical guidance for gap-changelog-release-notes work
* gap-cost-tracking-india - use for practical guidance for gap-cost-tracking-india work
* gap-feature-flag-rollout - use for practical guidance for gap-feature-flag-rollout work
* gap-localisation-telugu-english - use for practical guidance for gap-localisation-telugu-english work
* gap-technical-writing-readme - use for practical guidance for gap-technical-writing-readme work
* gap-uptime-status-page - use for practical guidance for gap-uptime-status-page work
* Gatsby Static Patterns - use for practical guidance for gatsby static patterns work
* gh-stack - use for manages stacked PRs and splits multi-part work into reviewable branches with gh-stack. Use for stack creation, viewing, edits, push,…
* Go Concurrency Goroutines - use for practical guidance for go concurrency goroutines work
* Go Error Handling - use for practical guidance for go error handling work
* Goal Setting Okrs - use for practical guidance for goal setting okrs work
* Google Ads Basics - use for practical guidance for google ads basics work
* Grow Google reviews ethically - use for practical guidance for grow google reviews ethically work
* Gst Basics India - use for practical guidance for gst basics india work
* Habit Building System - use for practical guidance for habit building system work
* I18N-Sync - use for translate and synchronize application JSON locale files using source-key usage
* Illustration Style Consistency - use for practical guidance for illustration style consistency work
* Incident postmortem - use for practical guidance for incident postmortem work
* Influencer Outreach - use for practical guidance for influencer outreach work
* Information Architecture - use for practical guidance for information architecture work
* Intent-Driven-Development - use for turn ambiguous or high-impact product and engineering changes into scoped
* Ionic Hybrid Apps - use for practical guidance for ionic hybrid apps work
* Knowledge Base Wiki - use for practical guidance for knowledge base wiki work
* Loan Emi Calculation - use for practical guidance for loan emi calculation work
* Log aggregation - use for practical guidance for log aggregation work
* Mariadb Basics - use for practical guidance for mariadb basics work
* Meeting Notes Action Items - use for practical guidance for meeting notes action items work
* Memory/context management - use for practical guidance for memory/context management work
* Meta Ads Basics - use for practical guidance for meta ads basics work
* Micro-interactions - use for toggle squash, hold-to-confirm, magnetic button, tab pill glide, skeleton handoff, origin-aware menu
* MiroFish - use for open-source simulate startup idea on fake customers before building. Source @emricbuilds, claims unverified
* Mutual Funds Basics India - use for practical guidance for mutual funds basics india work
* Negotiation Basics - use for practical guidance for negotiation basics work
* Nestjs Architecture - use for practical guidance for nestjs architecture work
* Nestjs-Patterns - use for nestJS architecture patterns for modules, controllers, providers, DTO validation
* Netlify Edge Functions - use for practical guidance for netlify edge functions work
* Note Taking System - use for practical guidance for note taking system work
* Opensearch Basics - use for practical guidance for opensearch basics work
* Oracle Cloud free tier ops - use for practical guidance for oracle cloud free tier ops work
* Parallel-Execution-Optimizer - use for speed up a task by turning it into a dependency graph of parallel lanes with a lane
* Perplexity research - use for deep real-time research connector pattern. Sources @emricbuilds @iamraj4u_. Verify sources, keys env only
* Personal Budgeting India - use for practical guidance for personal budgeting india work
* Planning and Task Breakdown - use for breaks work into ordered tasks. Use when you have a spec or clear requirements and need to break work into implementable tasks. Use when…
* Powershell Windows Automation - use for practical guidance for powershell windows automation work
* Pptx - use for use this skill any time a .pptx or .potx file is involved in any way — as input, output, or
* Pr - use for open a pull request for the current feature
* Pricing Psychology - use for practical guidance for pricing psychology work
* Proactive reporting - use for practical guidance for proactive reporting work
* Product Capability - use for translate PRD intent, roadmap asks, or product discussions into an implementation-ready capability plan that exposes constraints,…
* Product Hunt Launch - use for practical guidance for product hunt launch work
* Product-Lens - use for validate the why before building through four product diagnostics — a YC-style product
* Production Incident Triage - use for production Incident Triage: Stop harm; scope users; rollback option; communicate
* Public Form Input Validation - use for list every route a stranger can reach before you call a public site ready, including
* Public Speaking Basics - use for practical guidance for public speaking basics work
* Pytm - use for practical guidance for pytm work
* Queue ops - use for practical guidance for queue ops work
* Race Condition Hunting - use for race Condition Hunting: Concurrent clicks/submits; locks; atomic transitions; unique constraints
* Rate Limit & Brute Force - use for login throttling, lockout/backoff, CAPTCHA after failures, alerting, no user enumeration
* Registration Auto Open Close - use for registration Auto Open Close: IST schedule; manual override; unlock/lock channel; no slot-count messages
* Remix Fullstack Patterns - use for practical guidance for remix fullstack patterns work
* Repo-Scan - use for bootstrap pointer that installs the external repo-scan skill from a pinned, reviewable
* Requesting Code Review - use for completing tasks, implementing major features, or before merging to verify work meets requirements
* Risk Assessment Matrix - use for practical guidance for risk assessment matrix work
* Risk-Prioritiser - use for risk-based prioritisation of confirmed attack paths. Combines exploit feasibility
* Role Cleanup Archive - use for role Cleanup Archive: Archive cleans only that cup roles; hierarchy preflight; partial delete recovery
* Root Cause Analysis - use for root Cause Analysis: 5 whys; timeline; what changed; evidence over guess
* Rules-Distill - use for scan skills to extract cross-cutting principles and distill them into rules — append
* Second Brain Organisation - use for practical guidance for second brain organisation work
* sectool-backup-ransomware-readiness - use for practical guidance for sectool-backup-ransomware-readiness work
* sectool-burp-proxy-basics - use for practical guidance for sectool-burp-proxy-basics work
* sectool-dependency-scanning-snyk - use for practical guidance for sectool-dependency-scanning-snyk work
* sectool-jwt-attack-defense - use for practical guidance for sectool-jwt-attack-defense work
* sectool-logging-detection - use for practical guidance for sectool-logging-detection work
* sectool-nmap-basics - use for practical guidance for sectool-nmap-basics work
* sectool-nuclei-templates - use for practical guidance for sectool-nuclei-templates work
* sectool-phishing-awareness-check - use for practical guidance for sectool-phishing-awareness-check work
* sectool-sqlmap-defense-awareness - use for practical guidance for sectool-sqlmap-defense-awareness work
* Shell Bash Scripting - use for practical guidance for shell bash scripting work
* Spreadsheet Automation - use for practical guidance for spreadsheet automation work
* Sql Advanced Queries - use for practical guidance for sql advanced queries work
* Sqlalchemy Patterns - use for practical guidance for sqlalchemy patterns work
* Sqlite Embedded Patterns - use for practical guidance for sqlite embedded patterns work
* SSH hardening - use for practical guidance for ssh hardening work
* SSL management - use for practical guidance for ssl management work
* Stop scope creep kindly - use for practical guidance for stop scope creep kindly work
* Story-Lifecycle - use for manage a file-based epic → story → sprint development loop without requiring an
* Storybook docs - use for practical guidance for storybook docs work
* Storytelling For Products - use for practical guidance for storytelling for products work
* Strategic Compact Skill - use for suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction.…
* Streaming Obs Setup - use for practical guidance for streaming obs setup work
* Task Prioritisation Matrix - use for practical guidance for task prioritisation matrix work
* Technical Communication Writing - use for practical guidance for technical communication writing work
* Telugu English Translation Style - use for practical guidance for telugu english translation style work
* Tenglish communication - use for practical guidance for tenglish communication work
* Terminal-Opener - use for open an executable and its argument array in a visible terminal window through a
* Time Blocking System - use for practical guidance for time blocking system work
* Token-Budget-Advisor - use for offer a choice of response depth (25%/50%/75%/100%) with token estimates before
* Turso Libsql Edge - use for practical guidance for turso libsql edge work
* Twitter X Growth - use for practical guidance for twitter x growth work
* Typeorm Patterns - use for practical guidance for typeorm patterns work
* Unit Economics Basics - use for practical guidance for unit economics basics work
* User Journey Mapping - use for practical guidance for user journey mapping work
* Using Superpowers - use for starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying…
* Verification Before Completion - use for about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and…
* Wearable companion basics - use for practical guidance for wearable companion basics work
* WebSocket scaling - use for practical guidance for websocket scaling work
* Wireframing Low Fi - use for practical guidance for wireframing low fi work
* Writing Plans - use for you have a spec or requirements for a multi-step task, before touching code
* Writing-Guidelines - use for review docs/prose for Writing Guidelines compliance. Use when asked to "review my
* Xlsx - use for use this skill any time a spreadsheet file is the primary input or output. This means any
* Zip delivery checklist - use for practical guidance for zip delivery checklist work

### casual/lifestyle-and-other (21)

* Backend Advanced Health Vs Readiness - use for backend Advanced Health Vs Readiness: liveness vs readiness; dependency checks; avoid cascade restarts; status page honesty
* Backend Health Checks - use for practical guidance for backend health checks work
* Brand Discovery - use for a brand needs to discover or articulate its identity through structured multi-session interviews. Covers purpose, positioning, audience,…
* Build portfolio case studies - use for practical guidance for build portfolio case studies work
* Codehealth-MCP - use for real-time structural Code Health via CodeScene MCP — review before edits, verify
* Config-Health - use for runtime configuration integrity monitoring for Claude Code. Detects config drift, rule
* Constraint-Driven Development - use for establishes a project's quality bar as a written contract and stops agents quietly lowering it. Interviews the user on which dimensions…
* Deployment-Patterns - use for deployment workflows, CI/CD pipeline patterns, Docker containerization, health
* Docker Bot Deployment - use for multi-stage, non-root, healthcheck, restart policy, logs, secrets via env not image
* Interview Me - use for extracts what the user actually wants instead of what they think they should want. Achieves this through one-question-at-a-time…
* Interview Preparation Tech - use for practical guidance for interview preparation tech work
* Network-Interface-Health - use for diagnose interface errors, drops, CRCs, duplex mismatches, flapping, speed
* Skill Creator (Anthropic) - use for anthropic's official skill for creating/improving agent skills — interview, draft SKILL.md, test with/without, tune description so it…
* Studio improvement loop - use for continuously improve Remotion Studio by making a video, reproducing real UX and performance issues, fixing them, and verifying the…
* Tasteforge-Video - use for file-driven multimodal image, video, and 3D-asset discovery; taste interviews
* Unified Memory - use for share durable, inspectable context and handoffs between Claude, Codex, Hermes, Cursor, OpenCode, and other agents through the local ECC…
* Uptime Monitoring - use for uptime Monitoring: Health endpoint; node checks; alert only real breakage; no repeat reminders
* Video Ffmpeg Recipes - use for practical guidance for video ffmpeg recipes work
* Video ShotCraft — cinematic promo shots in Remotion - use for video ShotCraft reference — 124 Remotion shot recipe cards / 150 motion previews for cinematic product promos, beat sync, sound design,…
* youware-ai-app-builder - use for youWare AI app builder (@themetrixofsatya), e.g. PDF resume to portfolio site. Verify pricing/data privacy before uploading docs
* Zero-Downtime Deploy - use for health check before switch, rollback, DB migration compatibility, announce maintenance

### casual/marketing-and-agency (3)

* Affiliate Marketing Basics - use for practical guidance for affiliate marketing basics work
* Brand-Guidelines - use for applies Anthropic's official brand colors and typography to any sort of artifact that may
* Onboard agency clients - use for practical guidance for onboard agency clients work

### casual/niche-languages-and-frameworks (50)

* Android-Clean-Architecture - use for clean Architecture patterns for Android and Kotlin Multiplatform projects — module
* Angular Basics - use for practical guidance for angular basics work
* Angular-Developer - use for generates Angular code and provides architectural guidance. Trigger when creating
* Animation Advanced Easing Curves - use for animation Advanced Easing Curves: ease-out entrances; ease-in exits; spring overshoot limits; duration by distance
* Backbone Legacy Migration - use for practical guidance for backbone legacy migration work
* Code to Design - use for convert frontend code (Vite, React, Angular, Vue, etc.) to a Stitch Design by chaining static HTML extraction, design system extraction,…
* crossserver-monitor-bot-pattern - use for crossServer Monitor bot pattern (@danny.eu2): notify owner on member join across servers. Privacy/consent, own servers only
* Dart-Flutter-Patterns - use for production-ready Dart and Flutter patterns covering null safety, immutable state with
* Devops Advanced Reverse Proxy Headers - use for devops Advanced Reverse Proxy Headers: X-Forwarded-For trust; real IP behind Cloudflare; host header validation; websocket upgrade
* Devops Advanced Uptime Check Design - use for devops Advanced Uptime Check Design: check from outside; keyword checks; alert escalation; false-positive guard
* Dotnet Aspnet Basics - use for practical guidance for dotnet aspnet basics work
* Emberjs Basics - use for practical guidance for emberjs basics work
* Eval Harness Skill - use for formal evaluation framework for Claude Code sessions implementing eval-driven development (EDD) principles. Use when a Claude Code…
* Extract Design System from Frontend Code - use for extract a comprehensive design system (DESIGN.md) directly from frontend source code — React, Vue, Svelte, Angular, plain HTML/CSS, or…
* Flutter Dart Basics - use for practical guidance for flutter dart basics work
* Flutter-Dart-Code-Review - use for library-agnostic Flutter/Dart code review checklist covering widget best practices, state
* Golang-Patterns - use for idiomatic Go patterns, best practices, and conventions for building robust, efficient, and
* Golang-Testing - use for go testing patterns including table-driven tests, subtests, benchmarks, fuzzing, and
* GSAP-Frameworks - use for official GSAP skill for Vue, Svelte, and other non-React frameworks — lifecycle
* Harness-Writing - use for designs and improves fuzzing harnesses for C/C++ and Rust. Covers mapping raw
* Java Spring Boot Basics - use for practical guidance for java spring boot basics work
* Jquery Legacy Maintenance - use for practical guidance for jquery legacy maintenance work
* Kotlin Android Basics - use for practical guidance for kotlin android basics work
* Kotlin-Coroutines-Flows - use for kotlin Coroutines and Flow patterns for Android and KMP — structured concurrency
* Kotlin-Patterns - use for idiomatic Kotlin patterns, best practices, and conventions for building robust, efficient
* Kotlin-Testing - use for kotlin testing patterns with Kotest, MockK, coroutine testing, property-based testing
* Laravel Api Patterns - use for practical guidance for laravel api patterns work
* Motion-Foundations - use for motion tokens, spring presets, performance rules, device adaptation, accessibility
* motion-spring-physics-ui - use for practical guidance for motion-spring-physics-ui work
* Nginx Reverse Proxy - use for nginx Reverse Proxy: Proxy headers; HTTPS; websocket; trusted proxy IPs
* Nullable new params - use for 'Fix newly added optional parameters, optional React props, and optional type/interface members in Remotion monorepo diffs by converting…
* Nuxt4-Patterns - use for nuxt 4 app patterns for hydration safety, performance, route rules, lazy loading, and
* Php Laravel Basics - use for practical guidance for php laravel basics work
* Remotion License - use for answer Remotion licensing questions, create a project for checkout, open checkout for a configured license, and manage project members…
* replica-entrepreneur - use for researches the app being cloned and reads what its real users say in public reviews (App Store, Google Play, G2, Capterra, Trustpilot,…
* Ruby Rails Basics - use for practical guidance for ruby rails basics work
* Rust Async Tokio - use for practical guidance for rust async tokio work
* Rust Error Handling - use for practical guidance for rust error handling work
* Rust Ownership Borrowing - use for practical guidance for rust ownership borrowing work
* Rust-Patterns - use for idiomatic Rust patterns, ownership, error handling, traits, concurrency, and best
* Rust-Testing - use for rust testing patterns including unit tests, integration tests, async testing
* Shopify Theme Development - use for practical guidance for shopify theme development work
* Smoked optical glass micro-interactions - use for oTP Fusion, Liquid Tabs, Reaction Dock, Face ID, Liquid Rating, Split Confirm, Live Download, Magnetic Save, Dynamic Call. Pure SDF math…
* Svelte/SvelteKit basics - use for practical guidance for svelte/sveltekit basics work
* Swift Ios Basics - use for practical guidance for swift ios basics work
* UI-To-Vue - use for the user has UI screenshots or design exports that need batch conversion
* Uncensored Local AI Multiplatform - use for techjarves/Uncensored-Local-AI-Multiplatform reference — Flutter app running GGUF models fully offline on Android/iOS/PC with local…
* Vue-Patterns - use for vue.js 3 Composition API patterns, component architecture, reactivity best practices
* Vue/Nuxt basics - use for practical guidance for vue/nuxt basics work
* Wordpress Theme Development - use for practical guidance for wordpress theme development work

## Licence

MIT — use, copy and adapt freely. Tool names belong to their owners; verify each tool's own licence before using it.

