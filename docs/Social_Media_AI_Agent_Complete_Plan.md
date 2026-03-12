# 🤖 Personal Social Media AI Agent
## Complete n8n Automation Blueprint

> **Your AI-powered social media manager** — fully automated, runs daily, posts to 10+ platforms, generates captions, manages approvals, and maintains complete records. Your only job: change one dropdown from `Waiting → Approved`.

---

## 📑 Table of Contents

1. [System Overview & Architecture](#1-system-overview--architecture)
2. [Google Drive Folder Structure](#2-google-drive-folder-structure)
3. [Google Sheets — Master Tracker Schema](#3-google-sheets--master-tracker-schema)
4. [n8n Flow A — Daily Content Discovery](#4-n8n-flow-a--daily-content-discovery)
5. [n8n Flow B — Approval Checker & Posting](#5-n8n-flow-b--approval-checker--posting)
6. [n8n Flow C — Nightly Cleanup & Reports](#6-n8n-flow-c--nightly-cleanup--reports)
7. [Platform Routing Logic](#7-platform-routing-logic)
8. [AI Prompt Templates](#8-ai-prompt-templates)
9. [n8n JSON Generation Prompt (for AI)](#9-n8n-json-generation-prompt-for-ai)
10. [Setup Checklist](#10-setup-checklist)
11. [Optimal Posting Times](#11-optimal-posting-times)
12. [Advanced Features](#12-advanced-features)
13. [Troubleshooting Guide](#13-troubleshooting-guide)
14. [Node Count Summary](#14-node-count-summary)

---

## 1. System Overview & Architecture

Your Personal Social Media AI Agent is a fully automated n8n workflow that replaces your entire social media management team. It runs on schedule, processes content from Google Drive, generates AI-powered captions, routes posts to the correct platforms based on category, and maintains a complete audit trail in Google Sheets.

### The 3-Phase Engine

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PHASE 1 — CONTENT DISCOVERY                      │
│                        Runs: 8:00 AM Daily                          │
│                                                                     │
│  Init Posts Folder  →  AI Analysis  →  AI Caption  →  Sheet Row    │
│         ↓                                                ↓          │
│   Move to In Progress                           Status = Waiting    │
│         ↓                                                ↓          │
│                        Notify You (Telegram/Email)                  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓  (You approve in Sheet)
┌─────────────────────────────────────────────────────────────────────┐
│                  PHASE 2 — APPROVAL & POSTING                       │
│                     Runs: Every 2 Hours                             │
│                                                                     │
│  Sheet: Status=Approved  →  Route by Category  →  Post to All      │
│                                    ↓               Platforms        │
│                            Career / Social / All        ↓           │
│                                                  Update Sheet       │
│                                                  Move to Done       │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│                  PHASE 3 — CLEANUP & REPORTS                        │
│                       Runs: 11:30 PM Nightly                        │
│                                                                     │
│  Retry Failed Posts  →  Catch Orphaned Files  →  Weekly Summary     │
└─────────────────────────────────────────────────────────────────────┘
```

### Complete System Data Flow

```
YOU DROP CONTENT
      │
      ▼
📁 Google Drive
  └─ Init Posts/
        │
        ▼  [n8n scans at 8 AM]
   ┌────────────┐
   │ File Found │
   └────┬───────┘
        │
        ▼
   ┌──────────────────────┐
   │ AI Vision Analysis   │ ← GPT-4o Vision
   │ · Content theme      │
   │ · Category: Career   │
   │   Social or All      │
   │ · Mood & elements    │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ AI Caption Generator │ ← GPT-4o
   │ · 3 variations       │
   │ · Hashtags & emojis  │
   │ · Platform-optimized │
   └──────────┬───────────┘
              │
              ├──────────────────────────────────────┐
              ▼                                      ▼
📁 Move to In Progress               📊 Google Sheets Row Created
                                        Status = ⏳ Waiting
                                              │
                                              ▼
                                    📲 You get notified
                                    (Telegram/Email)
                                              │
                                    YOU CHANGE TO ✅ Approved
                                              │
                                              ▼
                                    [n8n checks every 2 hours]
                                              │
              ┌───────────────────────────────┤
              │                               │                    │
              ▼                               ▼                    ▼
      🏢 CAREER                        🎉 SOCIAL              🌐 ALL
   · LinkedIn                       · Instagram           · All platforms
   · Twitter/X                      · Facebook
   · Pinterest Career               · Threads
                                    · TikTok
                                    · Snapchat
                                    · Pinterest Social
                                    · YouTube Shorts
              │                               │                    │
              └───────────────────────────────┘
                                    │
                                    ▼
                          ✅ All platforms posted
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
          📊 Sheet Updated                📁 Moved to Done Posts
          Status = Posted
          URLs logged
          Time stamped
```

---

## 2. Google Drive Folder Structure

### Create These 4 Folders

```
📁 My Social Media Agent/          ← Root organizing folder
├── 📥 Init Posts/                 ← YOUR INBOX (drop content here)
│   ├── 📁 Career/                 ← Optional: auto-tags as Career
│   └── 📁 Social/                 ← Optional: auto-tags as Social
├── ⚙️ In Progress Posts/          ← Staging (agent manages this)
├── ✅ Done Posts/                  ← Archive (posted content)
└── ❌ Failed Posts/               ← Error quarantine (review these)
```

### Folder Rules

| Folder | Who Manages | What Happens |
|---|---|---|
| **📥 Init Posts** | YOU | Drop raw content (images/videos). No captions needed. Agent scans daily. |
| **⚙️ In Progress** | AGENT ONLY | Files move here automatically during processing. Never add manually. |
| **✅ Done Posts** | AGENT ONLY | Files auto-archived here after confirmed posting. |
| **❌ Failed Posts** | AGENT | Files moved here after 3 failed posting attempts. You review & re-upload to Init. |

### Getting Folder IDs

After creating folders in Google Drive, get each Folder ID from the URL:
```
https://drive.google.com/drive/folders/[THIS_IS_THE_FOLDER_ID]
```
Save all 4 IDs — you'll need them in n8n.

### File Naming Convention (Optional but Recommended)

```
[CATEGORY]_[DESCRIPTION]_[DATE].[ext]
Examples:
  career_teammeeting_20240315.jpg
  social_beachday_20240316.mp4
  product_launch_20240317.png
```
If the filename starts with `career_` or `social_`, the agent auto-assigns the category without AI analysis.

---

## 3. Google Sheets — Master Tracker Schema

### Sheet Name: `Social Media Agent — Content Log`

Create one Google Sheet with this exact structure:

### All Columns

| # | Column Name | Data Type | Possible Values | Who Sets It |
|---|---|---|---|---|
| A | Content ID | Text | Auto: `YYYYMMDD-001` | ✅ Agent |
| B | File Name | Text | Original filename | ✅ Agent |
| C | Drive URL | Hyperlink | Link to file in Drive | ✅ Agent |
| D | File Type | Dropdown | `Image` / `Video` / `Carousel` | ✅ Agent |
| E | AI Caption | Long Text | Full caption with hashtags | ✅ Agent |
| F | Caption V2 | Long Text | Alternate variation | ✅ Agent |
| G | Caption V3 | Long Text | Alternate variation | ✅ Agent |
| H | Platform Category | Dropdown | `All` / `Career` / `Social` | ✅ Agent (AI picks) |
| I | Target Platforms | Text | `Instagram, LinkedIn, Twitter...` | ✅ Agent |
| J | **Post Status** | **Dropdown** | `Waiting` / `Approved` / `Posted` / `Failed` | **🔄 YOU → Approved** |
| K | Scheduled Time | DateTime | Optimal posting time suggested by AI | ✅ Agent |
| L | Actual Post Time | DateTime | Timestamp when posted | ✅ Agent |
| M | Posted URLs | Text | Live post links per platform | ✅ Agent |
| N | Drive Status | Dropdown | `Init` / `In Progress` / `Done` / `Failed` | ✅ Agent |
| O | Error Log | Text | Failure reasons if any | ✅ Agent |
| P | AI Analysis Notes | Text | Content theme, mood, elements detected | ✅ Agent |
| Q | Approval By | Text | Your initials/name | ✋ You |
| R | Notes | Long Text | Your personal notes | ✋ You |
| S | Attempt Count | Number | How many times posting was tried | ✅ Agent |
| T | Week Number | Number | For calendar grouping | ✅ Agent |

### Status Transition Rules

```
WAITING ──────────────► APPROVED    (Only YOU can do this — change the dropdown)
                              │
                              ▼
APPROVED ─────────────► POSTED      (Agent does this automatically after posting)

ANY STATUS ───────────► FAILED      (Agent sets this after 3 failed attempts)

FAILED ───────────────► WAITING     (Agent resets this for retry in nightly cleanup)
```

### Data Validation Setup in Google Sheets

Set these dropdown validations:
- **Column D (File Type):** `Image, Video, Carousel`
- **Column H (Platform Category):** `All, Career, Social`
- **Column J (Post Status):** `Waiting, Approved, Posted, Failed`
- **Column N (Drive Status):** `Init, In Progress, Done, Failed`

### Sheet Rules the Agent Follows

- Rows are **NEVER deleted** — only statuses change (complete audit trail)
- Agent **only reads** the `Post Status` column to decide actions
- Agent **never changes** `Waiting → Approved` — that's exclusively your action
- Agent **always changes** `Approved → Posted` after successful posting
- Duplicate check: before creating a row, agent verifies the File ID doesn't already exist

---

## 4. n8n Flow A — Daily Content Discovery

**Trigger:** Every day at `8:00 AM`
**Purpose:** Find new content in Init Posts, generate AI captions, create Sheet entries

### All Nodes

| # | Node Type | Node Name | What It Does | Key Configuration |
|---|---|---|---|---|
| 1 | Schedule Trigger | `Daily 8AM Trigger` | Fires every morning at 8:00 AM | Cron: `0 8 * * *` |
| 2 | Manual Trigger | `Manual Test Trigger` | For testing without waiting for schedule | Connect in parallel to node 3 |
| 3 | Google Sheets | `Get All Processed IDs` | Fetches all File IDs already in Sheet | Sheet: Content Log, Column: File ID |
| 4 | Google Drive | `List Init Posts Files` | Lists all files in Init Posts folder | Folder ID: `[INIT_FOLDER_ID]` |
| 5 | Code | `Filter New Files Only` | Removes files already in Sheet | Compare Drive IDs vs Sheet IDs |
| 6 | IF | `Any New Files?` | Branch: Yes → process, No → notify & stop | `items.length > 0` |
| 7 | Set | `No New Content Notify` | Prepare "nothing new today" message | Static value node |
| 8 | Telegram | `Send No New Content Msg` | Notifies you if nothing new | Chat ID: `[YOUR_CHAT_ID]` |
| 9 | Split In Batches | `Loop Over New Files` | Processes one file at a time | Batch size: 1 |
| 10 | Google Drive | `Get File Metadata` | Gets name, type, size, parent folder | Resource: File, Operation: Get |
| 11 | Google Drive | `Download File` | Downloads binary for AI analysis | File ID from step 10 |
| 12 | Code | `Detect Category from Name` | If filename starts with career_/social_ → skip AI | Check filename prefix |
| 13 | OpenAI | `AI Vision Analysis` | Analyzes image/thumbnail content | Model: `gpt-4o`, Prompt: See Section 8 |
| 14 | OpenAI | `AI Caption Generator` | Generates 3 caption variations | Model: `gpt-4o`, Prompt: See Section 8 |
| 15 | Code | `Parse AI Response` | Extracts JSON from AI responses cleanly | JSON.parse with error handling |
| 16 | Code | `Generate Content ID` | Creates unique ID: `YYYYMMDD-001` | Date + increment from Sheet count |
| 17 | Code | `Calculate Optimal Time` | Picks best posting time based on platform | See Section 11 for time table |
| 18 | Google Drive | `Move to In Progress` | Moves file: Init Posts → In Progress | Destination: `[IN_PROGRESS_FOLDER_ID]` |
| 19 | Google Sheets | `Create Sheet Row` | Appends new row with all data | Status = `Waiting`, all columns populated |
| 20 | Telegram | `Notify: Approval Needed` | Sends caption preview + approval instruction | Includes thumbnail URL + caption |
| 21 | Merge | `Collect All Results` | Gathers results from all iterations | Merge mode: All |
| 22 | Telegram | `Send Discovery Summary` | Final summary: "X new posts added today" | After loop completes |

### Flow A Logic Diagram

```
[8AM Trigger] ──┐
                ├──► [Get Sheet IDs] ──► [List Drive Files] ──► [Filter New Only]
[Manual Trigger]┘                                                        │
                                                                         ▼
                                                              ┌── [Any New Files?] ──┐
                                                              │         YES           NO
                                                              │                       ▼
                                                              │              [Notify: Nothing New]
                                                              ▼
                                                    [Loop: Process Each File]
                                                              │
                                          ┌───────────────────┤
                                          ▼                   ▼
                                 [Detect from name?]    [AI Vision Analysis]
                                   Career/Social?              │
                                          │                    ▼
                                          └──────► [AI Caption Generation]
                                                         │
                                                         ▼
                                               [Generate Content ID]
                                               [Calculate Post Time]
                                                         │
                                          ┌──────────────┤
                                          ▼              ▼
                                [Move to In Progress] [Create Sheet Row]
                                                         │
                                                         ▼
                                               [Notify: Approval Needed]
```

---

## 5. n8n Flow B — Approval Checker & Posting

**Trigger:** Every 2 hours between `8:00 AM – 10:00 PM`
**Purpose:** Find approved posts, post to all platforms, update records

### All Nodes

| # | Node Type | Node Name | What It Does | Key Configuration |
|---|---|---|---|---|
| 1 | Schedule Trigger | `Every 2hrs Trigger` | Polls for approved content | Cron: `0 8-22/2 * * *` |
| 2 | Google Sheets | `Get Approved Rows` | Fetches all rows where Status = Approved | Filter: Post Status = `Approved` |
| 3 | IF | `Any Approved Posts?` | Branch: Yes → post, No → stop | `items.length === 0 → stop` |
| 4 | Split In Batches | `Loop Approved Posts` | Process one approved post at a time | Batch size: 1 |
| 5 | Google Drive | `Download Content File` | Gets binary file from In Progress folder | File ID from Sheet row |
| 6 | Code | `Prepare Platform Captions` | Truncates captions per platform limits | Twitter ≤ 270 chars, etc. |
| 7 | Switch | `Route by Category` | Career → path 1, Social → path 2, All → both | Switch on: Platform Category |
| — | — | **── CAREER PLATFORMS ──** | — | — |
| 8 | LinkedIn | `POST: LinkedIn` | Posts image/video with caption | Company or Personal page |
| 9 | Twitter | `POST: Twitter/X` | Posts tweet with media | API v2, truncated caption |
| 10 | Pinterest | `POST: Pinterest Career` | Creates pin on Career board | Board ID: `[CAREER_BOARD_ID]` |
| — | — | **── SOCIAL PLATFORMS ──** | — | — |
| 11 | IF | `Is Video?` | Routes video to Reels/TikTok/Shorts | Check MIME type |
| 12 | Instagram | `POST: Instagram Feed` | Posts image to feed | Instagram Graph API |
| 13 | Instagram | `POST: Instagram Reels` | Posts video as Reel | Video files only |
| 14 | Facebook | `POST: Facebook Page` | Posts to your Facebook Page | Page token: `[PAGE_TOKEN]` |
| 15 | HTTP Request | `POST: Threads` | Posts to Threads (text + media) | POST `graph.threads.net/v1.0/` |
| 16 | HTTP Request | `POST: TikTok` | Uploads video to TikTok | Video only; skip if image |
| 17 | Pinterest | `POST: Pinterest Social` | Pins to Social board | Board ID: `[SOCIAL_BOARD_ID]` |
| 18 | HTTP Request | `POST: Snapchat Story` | Posts to Snapchat Story | Snapchat Marketing API |
| 19 | YouTube | `POST: YouTube Shorts` | Uploads as Short | Video only, category: 22 |
| — | — | **── MERGE & UPDATE ──** | — | — |
| 20 | Merge | `Collect All Post Results` | Gathers success/fail from all platforms | Merge All mode |
| 21 | Code | `Analyze Post Results` | Checks which platforms succeeded/failed | Build results summary |
| 22 | IF | `All Platforms Succeeded?` | Full success vs partial failure | Check error count = 0 |
| 23 | Google Drive | `Move to Done Posts` | Moves file: In Progress → Done | Destination: `[DONE_FOLDER_ID]` |
| 24 | Google Sheets | `Update Row: Posted` | Status=Posted, URLs, timestamp, Drive=Done | Update row by Content ID |
| 25 | Telegram | `Notify: Posted Successfully` | Sends all live post URLs to you | Parse URLs from results |
| 26 | Google Sheets | `Update Row: Failed` | Status=Failed, error log, increment attempt | Update row by Content ID |
| 27 | Telegram | `Notify: Partial Failure` | Alerts you which platforms failed + why | Include error details |

### Flow B Logic Diagram

```
[Every 2hrs Trigger]
         │
         ▼
[Get Approved Rows from Sheet]
         │
    ┌────┴────┐
   NONE    FOUND
    │         │
    ▼         ▼
  [Stop]  [Loop Each Post]
               │
               ▼
    [Download from In Progress]
    [Prepare Platform Captions]
               │
               ▼
      [Switch: Category]
       │         │        │
    CAREER    SOCIAL     ALL
       │         │        │
       ▼         ▼        ▼
  LinkedIn   Instagram  BOTH
  Twitter    Facebook   PATHS
  Pinterest  Threads    ABOVE
  Career     TikTok
             Snapchat
             Pinterest Social
             YouTube Shorts
               │
               ▼
    [Merge All Post Results]
               │
         ┌─────┴─────┐
       ALL OK     SOME FAILED
         │              │
         ▼              ▼
  [Move to Done]  [Log Errors]
  [Update Sheet]  [Update Sheet]
  Status=Posted   Status=Failed
         │              │
         ▼              ▼
   [Notify URLs]  [Notify Failure]
```

### Platform Caption Length Rules (Code Node)

```javascript
// Paste this in the "Prepare Platform Captions" Code node
const caption = $input.item.json.ai_caption;
const baseCaption = caption;

return [{
  json: {
    ...($input.item.json),
    captions: {
      twitter: caption.length > 270 ? caption.substring(0, 267) + '...' : caption,
      linkedin: caption.length > 3000 ? caption.substring(0, 2997) + '...' : caption,
      instagram: caption.length > 2200 ? caption.substring(0, 2197) + '...' : caption,
      facebook: caption.length > 63000 ? caption.substring(0, 62997) + '...' : caption,
      threads: caption.length > 500 ? caption.substring(0, 497) + '...' : caption,
      tiktok: caption.length > 2200 ? caption.substring(0, 2197) + '...' : caption,
      pinterest: caption.length > 500 ? caption.substring(0, 497) + '...' : caption,
      youtube: caption.length > 5000 ? caption.substring(0, 4997) + '...' : caption,
    }
  }
}];
```

---

## 6. n8n Flow C — Nightly Cleanup & Reports

**Trigger:** Every night at `11:30 PM`
**Purpose:** Retry failures, catch orphans, generate reports

### All Nodes

| # | Node Type | Node Name | What It Does | Key Configuration |
|---|---|---|---|---|
| 1 | Schedule Trigger | `Nightly 11:30PM` | Runs cleanup every night | Cron: `30 23 * * *` |
| 2 | Google Sheets | `Get Failed Rows` | Finds all rows with Status = Failed | Filter: Post Status = `Failed` |
| 3 | Code | `Filter Retryable` | Only retry rows where Attempt Count < 3 | `attempt_count < 3` |
| 4 | IF | `Any Retryable?` | Branch: retry or mark as permanent fail | Check filtered count |
| 5 | Google Sheets | `Reset to Approved` | Changes status back to Approved for retry | Update Status = `Approved` |
| 6 | Google Drive | `List In Progress Files` | Scans all files in In Progress folder | Folder ID: `[IN_PROGRESS_FOLDER_ID]` |
| 7 | Google Sheets | `Get All Content IDs` | Gets all Drive URLs from Sheet | Column: Drive URL |
| 8 | Code | `Find Orphan Files` | Files in In Progress with no Sheet entry | Compare Drive vs Sheet |
| 9 | Google Sheets | `Create Orphan Rows` | Creates Waiting rows for orphaned files | Safety net |
| 10 | IF | `Is Sunday?` | Weekly report on Sundays only | `new Date().getDay() === 0` |
| 11 | Google Sheets | `Get This Weeks Posts` | Gets all rows from past 7 days | Filter by date range |
| 12 | Code | `Calculate Weekly Stats` | Counts by platform, category, success rate | Aggregate data |
| 13 | Gmail | `Send Weekly Report` | Emails you formatted weekly summary | HTML table with stats |
| 14 | Google Drive | `Move Permanent Fails` | Files with 3+ attempts → Failed folder | Move to `[FAILED_FOLDER_ID]` |
| 15 | Google Sheets | `Mark Permanent Failed` | Status = Failed (Permanent), log reason | Update with note |

---

## 7. Platform Routing Logic

### Category → Platform Mapping

| Category | AI Detection Keywords | Platforms | Caption Tone |
|---|---|---|---|
| 🏢 **Career** | work, office, achievement, professional, business, meeting, milestone, desk, team, conference, client, project | LinkedIn, Twitter/X, Pinterest (Career Board) | Professional, achievement-focused, industry hashtags, no slang, CTA = "Connect with me" |
| 🎉 **Social** | personal, fun, lifestyle, food, travel, friends, family, fashion, fitness, entertainment, creative, beach, party, casual | Instagram, Facebook, Threads, TikTok, Snapchat, Pinterest (Social Board), YouTube Shorts | Casual, engaging, trending hashtags, 3-5 emojis, relatable, CTA = "Double tap / Follow" |
| 🌐 **All** | brand, announcement, launch, milestone (followers), general, awareness, both audiences | ALL platforms above | Professional headline + casual body. Hook works for both feeds. |

### Platform-Specific Rules

```
LinkedIn
├── Max caption: 3,000 chars
├── Best content: Professional images, infographics, video
├── Hashtag limit: 3-5 industry hashtags
└── Special: Tag people/companies if relevant

Twitter/X
├── Max caption: 270 chars (leave room for link)
├── Best content: Punchy text + image
├── Hashtag limit: 1-2 maximum (more hurts reach)
└── Special: Thread if content needs more text

Instagram
├── Max caption: 2,200 chars
├── Best content: High-quality images, Reels (video)
├── Hashtag limit: 5-15 (mix popular + niche)
└── Special: First comment = additional hashtags

Facebook
├── Max caption: Effectively unlimited
├── Best content: Videos get most reach
├── Hashtag limit: 2-3 only
└── Special: Post to Page, not personal profile

Threads
├── Max caption: 500 chars
├── Best content: Conversational, opinions
├── Hashtag limit: 0-3
└── Special: Good for text-first content

TikTok
├── Max caption: 2,200 chars
├── Best content: VIDEO ONLY (skip images)
├── Hashtag limit: 5-10 trending
└── Special: Use trending sounds if possible

Pinterest Career Board
├── Max description: 500 chars
├── Best content: Infographics, carousels
├── Hashtag limit: 5-10
└── Special: Link to your portfolio/LinkedIn

Pinterest Social Board
├── Max description: 500 chars
├── Best content: Lifestyle, aesthetic images
├── Hashtag limit: 5-10
└── Special: Link to relevant content

YouTube Shorts
├── Max title: 100 chars
├── Best content: VIDEO ONLY, 15-60 seconds ideal
├── Tags: 10-15 relevant tags
└── Special: Vertical video (9:16) gets boosted

Snapchat Story
├── Duration: Images 1-10s, Video up to 60s
├── Best content: Casual, raw, behind-the-scenes
├── Caption: On-screen text only
└── Special: Disappears after 24 hours
```

---

## 8. AI Prompt Templates

### Prompt 1: Content Vision Analysis

Use this in the **OpenAI node (Vision)** in Flow A, Step 13:

```
SYSTEM:
You are a professional social media content analyst with expertise in personal branding 
and platform strategy. Analyze the provided image or video thumbnail carefully.

Return ONLY a valid JSON object with exactly these fields — no other text:

{
  "content_theme": "brief 1-sentence description of what is shown",
  "mood": "one of: professional | casual | inspirational | humorous | educational | lifestyle",
  "suggested_category": "one of: Career | Social | All",
  "category_reason": "one sentence explaining why you chose this category",
  "detected_elements": ["list", "of", "key", "visual", "elements"],
  "content_type": "one of: achievement | workspace | event | travel | food | fashion | fitness | personal | product | other",
  "quality_score": "one of: high | medium | low",
  "best_platforms": ["ranked", "list", "of", "best", "platforms"],
  "posting_urgency": "one of: timely (post ASAP) | evergreen (any time)",
  "estimated_engagement": "one of: low | medium | high | viral-potential"
}
```

### Prompt 2: Caption Generator

Use this in the **OpenAI node** in Flow A, Step 14:

```
SYSTEM:
You are an elite social media copywriter managing a successful personal brand account.
You specialize in writing captions that drive real engagement, not vanity metrics.

CONTENT ANALYSIS:
{{ai_vision_result}}

CAPTION RULES:
- Career captions: Professional tone, 150-300 chars ideal, max 5 hashtags, include achievement/value angle
- Social captions: Conversational, 80-200 chars ideal, 10-15 hashtags (mix popular + niche), 3-5 emojis
- All captions: Start with strong hook, professional headline + casual body, works on both feed types

For EVERY caption include:
- An attention-grabbing first line (hook)
- The main message (body)  
- A clear call-to-action (CTA)
- Relevant hashtags at the end
- Emojis used tastefully (Career: 0-2, Social: 3-5)

Generate 3 caption variations. Return ONLY this JSON — no other text:

[
  {
    "variation": 1,
    "caption": "full caption with hashtags and emojis",
    "hook": "just the first line",
    "cta": "the call to action",
    "char_count": 0,
    "optimized_for": "LinkedIn | Instagram | Universal",
    "tone": "professional | casual | inspirational"
  },
  {
    "variation": 2,
    ...
  },
  {
    "variation": 3,
    ...
  }
]

USER:
Content theme: {{content_theme}}
Category: {{suggested_category}}
Mood: {{mood}}
Content type: {{content_type}}
Generate 3 caption variations now.
```

### Prompt 3: Category Override Check

Use this in a **Code node** if AI category seems wrong:

```javascript
// Category verification logic — paste in Code node
const filename = $input.item.json.name.toLowerCase();
const aiCategory = $input.item.json.ai_suggested_category;
const parentFolder = $input.item.json.parent_folder_name?.toLowerCase();

let finalCategory = aiCategory;
let categorySource = 'ai_analysis';

// Folder-based override (highest priority)
if (parentFolder === 'career') {
  finalCategory = 'Career';
  categorySource = 'folder_name';
} else if (parentFolder === 'social') {
  finalCategory = 'Social';
  categorySource = 'folder_name';
}

// Filename-based override (second priority)
else if (filename.startsWith('career_')) {
  finalCategory = 'Career';
  categorySource = 'filename_prefix';
} else if (filename.startsWith('social_')) {
  finalCategory = 'Social';
  categorySource = 'filename_prefix';
}

return [{ json: { ...$input.item.json, category: finalCategory, category_source: categorySource }}];
```

---

## 9. n8n JSON Generation Prompt (for AI)

**Copy this entire prompt → paste into Claude or ChatGPT → get importable n8n workflow JSON:**

---

```
Build a complete, importable n8n workflow JSON for a Personal Social Media AI Agent.
The workflow must be production-ready with proper error handling and all node connections.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WORKFLOW STRUCTURE — 3 SEPARATE WORKFLOWS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

WORKFLOW 1: "Content Discovery" — runs daily 8:00 AM
WORKFLOW 2: "Approval Poster" — runs every 2 hours 8AM-10PM  
WORKFLOW 3: "Nightly Cleanup" — runs at 11:30 PM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WORKFLOW 1: CONTENT DISCOVERY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Nodes (in order):

1. SCHEDULE TRIGGER
   - Name: "Daily 8AM"
   - Cron: 0 8 * * *

2. MANUAL TRIGGER (parallel entry for testing)
   - Name: "Manual Test"

3. GOOGLE SHEETS node
   - Name: "Get Processed File IDs"
   - Operation: Get Many Rows
   - Sheet: "Social Media Agent — Content Log"
   - Return column: "Drive URL" (to check for duplicates)

4. GOOGLE DRIVE node
   - Name: "List Init Posts"
   - Operation: List Files in Folder
   - Folder ID: {{INIT_FOLDER_ID}}
   - Return fields: id, name, mimeType, parents, createdTime

5. CODE node
   - Name: "Filter New Files Only"
   - Logic: Compare Drive file IDs against Sheet URLs
   - Return only files NOT already in Sheet
   - Code:
     const sheetUrls = $('Get Processed File IDs').all().map(i => i.json['Drive URL']);
     const driveFiles = $('List Init Posts').all();
     return driveFiles.filter(file => 
       !sheetUrls.some(url => url && url.includes(file.json.id))
     );

6. IF node
   - Name: "Any New Files?"
   - Condition: items.length > 0
   - True → continue to step 7
   - False → go to "Send No New Content" node then stop

7. TELEGRAM node
   - Name: "Send No New Content"
   - Chat ID: {{TELEGRAM_CHAT_ID}}
   - Message: "📭 Social Media Agent: No new content in Init Posts today."

8. SPLIT IN BATCHES node
   - Name: "Loop Files"
   - Batch Size: 1

9. GOOGLE DRIVE node
   - Name: "Get File Metadata"
   - Operation: Get File
   - File ID: {{ $json.id }}

10. GOOGLE DRIVE node
    - Name: "Download File Binary"
    - Operation: Download File
    - File ID: {{ $json.id }}

11. CODE node
    - Name: "Detect Category from Filename"
    - Logic: check if filename starts with career_ or social_
    - If yes, set category and skip AI vision

12. OPENAI node (only runs if category not detected from filename)
    - Name: "AI Vision Analysis"
    - Model: gpt-4o
    - Input: base64 encoded image/thumbnail
    - System prompt: [use the vision prompt from Section 8 Prompt 1]
    - Parse JSON response

13. OPENAI node
    - Name: "AI Caption Generator"
    - Model: gpt-4o
    - System prompt: [use caption prompt from Section 8 Prompt 2]
    - Include vision analysis result as context
    - Parse JSON array response, use variation 1 as primary

14. CODE node
    - Name: "Generate Content ID"
    - Logic: YYYYMMDD + sequential number (get count from Sheet + 1)
    - Format: 20240315-001

15. CODE node
    - Name: "Calculate Optimal Post Time"
    - Logic: Based on category and current time, return next optimal window
    - Career: next weekday 9AM or 12PM
    - Social: next day at 7AM, 12PM, or 6PM (whichever is next)

16. GOOGLE DRIVE node
    - Name: "Move to In Progress"
    - Operation: Move File
    - File ID: {{ $json.id }}
    - Destination Folder ID: {{IN_PROGRESS_FOLDER_ID}}

17. GOOGLE SHEETS node
    - Name: "Create Sheet Row"
    - Operation: Append Row
    - Sheet: "Social Media Agent — Content Log"
    - Values mapping:
      - Content ID: {{ generated_content_id }}
      - File Name: {{ $json.name }}
      - Drive URL: https://drive.google.com/file/d/{{ $json.id }}/view
      - File Type: {{ detected from mimeType }}
      - AI Caption: {{ primary caption from AI }}
      - Caption V2: {{ variation 2 }}
      - Caption V3: {{ variation 3 }}
      - Platform Category: {{ category from AI or filename }}
      - Target Platforms: {{ comma-separated platform list }}
      - Post Status: Waiting
      - Scheduled Time: {{ optimal_post_time }}
      - Drive Status: In Progress
      - AI Analysis Notes: {{ content_theme + mood + detected_elements }}
      - Attempt Count: 0
      - Week Number: {{ ISO week number }}

18. TELEGRAM node
    - Name: "Notify: Approval Needed"
    - Chat ID: {{TELEGRAM_CHAT_ID}}
    - Message template:
      "🆕 New Post Ready for Approval!
      
      📁 File: {{ file_name }}
      🎯 Category: {{ category }}
      📱 Platforms: {{ platforms }}
      ⏰ Optimal Time: {{ scheduled_time }}
      
      📝 Caption Preview:
      {{ primary_caption }}
      
      ✅ To approve: Open Google Sheet → find row {{ content_id }} → change status to Approved"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WORKFLOW 2: APPROVAL POSTER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. SCHEDULE TRIGGER
   - Name: "Every 2 Hours"
   - Cron: 0 8-22/2 * * *

2. GOOGLE SHEETS node
   - Name: "Get Approved Rows"
   - Operation: Get Many Rows
   - Filter: column "Post Status" = "Approved"

3. IF node
   - Name: "Any Approved?"
   - Condition: items.length > 0
   - False → stop

4. SPLIT IN BATCHES node
   - Name: "Loop Approved Posts"
   - Batch Size: 1

5. GOOGLE DRIVE node
   - Name: "Download Content"
   - Operation: Download
   - File ID: extract from Drive URL in Sheet row

6. CODE node
   - Name: "Prepare Captions"
   - Truncate captions for each platform:
     twitter: 270 chars, instagram: 2200, linkedin: 3000,
     threads: 500, facebook: unlimited, tiktok: 2200,
     pinterest: 500, youtube_title: 100

7. SWITCH node
   - Name: "Route by Category"
   - Cases: Career | Social | All
   - All routes to both Career and Social paths

--- CAREER POSTING NODES ---

8. LINKEDIN node
   - Name: "POST: LinkedIn"
   - Operation: Create Post
   - Media: binary from step 5
   - Caption: {{ captions.linkedin }}

9. TWITTER node
   - Name: "POST: Twitter/X"
   - Operation: Create Tweet with Media
   - Text: {{ captions.twitter }}
   - Media: binary from step 5

10. PINTEREST node
    - Name: "POST: Pinterest Career"
    - Operation: Create Pin
    - Board ID: {{CAREER_BOARD_ID}}
    - Note: {{ captions.pinterest }}
    - Media: binary

--- SOCIAL POSTING NODES ---

11. IF node
    - Name: "Is Video?"
    - Condition: mimeType starts with "video/"

12. HTTP REQUEST node (image path)
    - Name: "POST: Instagram Image"
    - Method: POST
    - URL: https://graph.instagram.com/v17.0/{{IG_USER_ID}}/media
    - Body: image_url, caption, access_token

13. HTTP REQUEST node (video path)
    - Name: "POST: Instagram Reel"
    - Method: POST
    - URL: https://graph.instagram.com/v17.0/{{IG_USER_ID}}/media
    - Body: video_url, media_type: REELS, caption, access_token

14. FACEBOOK node
    - Name: "POST: Facebook Page"
    - Operation: Post to Page
    - Page ID: {{FB_PAGE_ID}}
    - Message: {{ captions.facebook }}
    - Attach media

15. HTTP REQUEST node
    - Name: "POST: Threads"
    - Method: POST
    - URL: https://graph.threads.net/v1.0/{{THREADS_USER_ID}}/threads
    - Body: media_type, image_url or video_url, text: {{ captions.threads }}, access_token

16. HTTP REQUEST node (video only)
    - Name: "POST: TikTok"
    - Condition: run only if video
    - Method: POST
    - URL: https://open.tiktokapis.com/v2/post/publish/video/init/
    - Headers: Authorization: Bearer {{TIKTOK_TOKEN}}
    - Body: post_info with title: {{ captions.tiktok }}

17. PINTEREST node
    - Name: "POST: Pinterest Social"
    - Board ID: {{SOCIAL_BOARD_ID}}
    - Note: {{ captions.pinterest }}

18. HTTP REQUEST node
    - Name: "POST: Snapchat"
    - Snapchat Marketing API endpoint
    - Authorization: Bearer {{SNAPCHAT_TOKEN}}

19. YOUTUBE node (video only)
    - Name: "POST: YouTube Shorts"
    - Condition: run only if video
    - Operation: Upload Video
    - Title: {{ captions.youtube_title }}
    - Description: {{ captions.linkedin }}
    - Category: 22 (People & Blogs)

--- MERGE AND FINALIZE ---

20. MERGE node
    - Name: "Collect All Results"
    - Mode: Merge All (wait for all branches)

21. CODE node
    - Name: "Analyze Results"
    - Check each platform response for errors
    - Build success URL list
    - Build error list
    - Determine overall success/partial/fail

22. IF node
    - Name: "All Succeeded?"
    - Condition: error_count === 0

[SUCCESS PATH]

23. GOOGLE DRIVE node
    - Name: "Move to Done Posts"
    - Move File: {{ file_id }} → {{DONE_FOLDER_ID}}

24. GOOGLE SHEETS node
    - Name: "Update: Mark Posted"
    - Operation: Update Row
    - Match on: Content ID
    - Update: Post Status = Posted, Actual Post Time = now,
               Posted URLs = all platform URLs, Drive Status = Done

25. TELEGRAM node
    - Name: "Notify: Posted!"
    - Message: 
      "✅ Successfully Posted!
      📁 {{ file_name }} | 🎯 {{ category }}
      
      Live on:
      🔗 LinkedIn: {{ linkedin_url }}
      🐦 Twitter: {{ twitter_url }}
      📸 Instagram: {{ instagram_url }}
      [etc for all platforms]"

[FAILURE PATH]

26. GOOGLE SHEETS node
    - Name: "Update: Mark Failed"
    - Update: Post Status = Failed, Error Log = {{ error_details }},
               Attempt Count = {{ attempt_count + 1 }}

27. TELEGRAM node
    - Name: "Notify: Failed"
    - Message:
      "⚠️ Posting Failed for {{ file_name }}
      Failed platforms: {{ failed_platforms }}
      Error: {{ error_message }}
      Attempt: {{ attempt_count }}/3
      Will retry tonight."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WORKFLOW 3: NIGHTLY CLEANUP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. SCHEDULE TRIGGER: Cron 30 23 * * *
2. GOOGLE SHEETS: Get rows where Status = Failed
3. CODE: Filter where attempt_count < 3
4. GOOGLE SHEETS: Reset filtered rows to Status = Approved (triggers retry)
5. GOOGLE DRIVE: List all files in In Progress folder
6. CODE: Find files with no matching Sheet entry (orphans)
7. GOOGLE SHEETS: Create Waiting rows for orphan files
8. IF: Is today Sunday?
9. GOOGLE SHEETS: Get all rows from past 7 days
10. CODE: Calculate weekly stats (posts by platform, success rate, category breakdown)
11. GMAIL: Send HTML weekly summary report
12. GOOGLE DRIVE: Move files with attempt_count >= 3 to Failed Posts folder

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CREDENTIALS PLACEHOLDERS (replace before using)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{{INIT_FOLDER_ID}}           - Google Drive Init Posts folder ID
{{IN_PROGRESS_FOLDER_ID}}    - In Progress folder ID  
{{DONE_FOLDER_ID}}           - Done Posts folder ID
{{FAILED_FOLDER_ID}}         - Failed Posts folder ID
{{CAREER_BOARD_ID}}          - Pinterest career board ID
{{SOCIAL_BOARD_ID}}          - Pinterest social board ID
{{FB_PAGE_ID}}               - Facebook Page ID
{{FB_PAGE_TOKEN}}            - Facebook Page access token
{{IG_USER_ID}}               - Instagram user ID
{{IG_ACCESS_TOKEN}}          - Instagram access token
{{THREADS_USER_ID}}          - Threads user ID
{{TIKTOK_TOKEN}}             - TikTok API token
{{SNAPCHAT_TOKEN}}           - Snapchat Marketing API token
{{TELEGRAM_CHAT_ID}}         - Your Telegram chat ID
{{TELEGRAM_BOT_TOKEN}}       - Telegram bot token
{{OPENAI_API_KEY}}           - OpenAI API key
{{GOOGLE_SHEET_ID}}          - Google Sheet ID

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Output all 3 workflows as separate valid n8n JSON objects in a JSON array.
Include all node connections, credential names, and parameter configurations.
Nodes should have proper x/y positions for a clean visual layout.
```

---

## 10. Setup Checklist

### Step 1 — Google Drive (15 mins)

- [ ] Create folder: `📥 Init Posts`
- [ ] Create subfolder inside Init: `/Career`
- [ ] Create subfolder inside Init: `/Social`
- [ ] Create folder: `⚙️ In Progress Posts`
- [ ] Create folder: `✅ Done Posts`
- [ ] Create folder: `❌ Failed Posts`
- [ ] Copy all 4 Folder IDs from Drive URLs

### Step 2 — Google Sheets (20 mins)

- [ ] Create new Google Sheet named: `Social Media Agent — Content Log`
- [ ] Add 20 column headers (A through T) from Section 3
- [ ] Set dropdown validation on Column D: `Image, Video, Carousel`
- [ ] Set dropdown validation on Column H: `All, Career, Social`
- [ ] Set dropdown validation on Column J: `Waiting, Approved, Posted, Failed`
- [ ] Set dropdown validation on Column N: `Init, In Progress, Done, Failed`
- [ ] Copy the Sheet ID from the URL
- [ ] Freeze Row 1 (header row)
- [ ] Color code Column J: Waiting=yellow, Approved=blue, Posted=green, Failed=red

### Step 3 — API Credentials (1-2 hours)

#### OpenAI
- [ ] Go to platform.openai.com → API Keys
- [ ] Create new key → save as `OPENAI_API_KEY`
- [ ] Ensure GPT-4o access is enabled

#### Telegram Bot (for notifications)
- [ ] Message @BotFather on Telegram → `/newbot`
- [ ] Save the bot token as `TELEGRAM_BOT_TOKEN`
- [ ] Start a chat with your bot → message @userinfobot → save chat ID as `TELEGRAM_CHAT_ID`

#### LinkedIn
- [ ] Go to linkedin.com/developers → Create App
- [ ] Enable: `w_member_social`, `r_liteprofile`
- [ ] Complete verification → get Client ID + Secret

#### Twitter/X
- [ ] developer.twitter.com → Projects & Apps → New App
- [ ] Enable: Read & Write + Media upload permissions
- [ ] Generate: API Key, API Secret, Access Token, Access Token Secret

#### Meta (Instagram + Facebook + Threads)
- [ ] developers.facebook.com → Create App → Business type
- [ ] Add products: Instagram Graph API + Facebook Pages API
- [ ] Connect your Facebook Page
- [ ] Get Page Access Token (long-lived, 60-day expiry — set calendar reminder!)
- [ ] Get Instagram User ID and Page-linked access token
- [ ] Test with Graph API Explorer first

#### Pinterest
- [ ] developers.pinterest.com → Create App
- [ ] Scopes: `boards:read`, `boards:write`, `pins:read`, `pins:write`
- [ ] Complete OAuth flow → get access token
- [ ] Get Board IDs for Career and Social boards

#### TikTok
- [ ] developers.tiktok.com → Create App
- [ ] Request: Content Posting API access (may require review)
- [ ] Scopes: `video.publish`, `video.upload`
- [ ] Complete OAuth flow

#### YouTube
- [ ] console.cloud.google.com → Create Project
- [ ] Enable YouTube Data API v3
- [ ] Create OAuth 2.0 credentials
- [ ] Authorize your YouTube account

#### Snapchat
- [ ] businesshelp.snapchat.com → Marketing API access
- [ ] Requires Snapchat Business account
- [ ] Get API access token from Snap Marketing API

#### Gmail (for weekly reports)
- [ ] In n8n, use Google OAuth credential
- [ ] Scope: `https://www.googleapis.com/auth/gmail.send`

### Step 4 — n8n Setup (30 mins)

- [ ] Install n8n: `npm install -g n8n` OR sign up at n8n.cloud
- [ ] Open n8n dashboard
- [ ] Settings → Credentials → Add all credentials from Step 3
- [ ] Copy the AI generation prompt from Section 9
- [ ] Paste into Claude/ChatGPT → export the n8n JSON
- [ ] n8n → Import Workflow → paste JSON
- [ ] Replace ALL `{{PLACEHOLDER}}` values with real IDs
- [ ] Test Workflow 1 manually (drop a test image into Init Posts first)
- [ ] Verify Sheet row appears with status `Waiting`
- [ ] Change status to `Approved` manually
- [ ] Test Workflow 2 manually
- [ ] Verify posting to all platforms works
- [ ] Activate all 3 workflow schedules

---

## 11. Optimal Posting Times

### Best Times by Platform

| Platform | Best Days | Best Times (Local) | Why |
|---|---|---|---|
| **LinkedIn** | Tue, Wed, Thu | 8-10 AM, 12 PM | Professional browsing before/during lunch |
| **Twitter/X** | Weekdays | 9 AM, 12-1 PM, 5-6 PM | Conversation peak windows |
| **Instagram** | Mon-Fri | 7-9 AM, 11AM-1PM, 5-7PM | Morning commute, lunch, evening browse |
| **Facebook** | Tue-Thu | 9 AM-3 PM | Broad demographic browse time |
| **TikTok** | Tue, Thu, Fri | 9 AM, 12 PM, 5 PM | Algorithm hot windows |
| **Pinterest** | Sat, Sun | 8-11 PM | Weekend browsing and planning |
| **YouTube Shorts** | Mon, Wed, Fri | 12 PM, 3-4 PM | Lunch scroll + after school |
| **Threads** | Weekdays | 8-10 AM, 6-8 PM | Morning coffee + evening |
| **Snapchat** | Any | 10 PM-1 AM | Evening/late night engagement |

### Code for Optimal Time Calculation (Flow A, Step 15)

```javascript
// Paste this in the "Calculate Optimal Post Time" Code node
const category = $input.item.json.category;
const now = new Date();
const day = now.getDay(); // 0=Sun, 1=Mon... 6=Sat
const hour = now.getHours();

function nextWindow(targetHour, targetDays = [1,2,3,4,5]) {
  const date = new Date(now);
  // If today is a target day and we haven't passed target hour yet
  if (targetDays.includes(day) && hour < targetHour) {
    date.setHours(targetHour, 0, 0, 0);
    return date;
  }
  // Find next target day
  let daysAhead = 1;
  while (daysAhead <= 7) {
    const nextDay = (day + daysAhead) % 7;
    if (targetDays.includes(nextDay)) {
      date.setDate(date.getDate() + daysAhead);
      date.setHours(targetHour, 0, 0, 0);
      return date;
    }
    daysAhead++;
  }
  return date;
}

let optimalTime;
if (category === 'Career') {
  // LinkedIn best: weekdays 9AM or 12PM
  optimalTime = hour < 9 ? nextWindow(9) : nextWindow(12);
} else if (category === 'Social') {
  // Instagram/Social best: any day 7AM, 12PM, 6PM
  if (hour < 7) optimalTime = nextWindow(7, [0,1,2,3,4,5,6]);
  else if (hour < 12) optimalTime = nextWindow(12, [0,1,2,3,4,5,6]);
  else if (hour < 18) optimalTime = nextWindow(18, [0,1,2,3,4,5,6]);
  else optimalTime = nextWindow(7, [0,1,2,3,4,5,6]); // next day 7AM
} else {
  // All: next weekday 9AM
  optimalTime = nextWindow(9);
}

return [{ json: { ...$input.item.json, scheduled_time: optimalTime.toISOString() }}];
```

---

## 12. Advanced Features

### Telegram Bot Commands (Optional Enhancement)

Add a Telegram Trigger node to accept commands from you:

| Command | Action | n8n Logic |
|---|---|---|
| `/status` | Shows today's stats | Count Waiting/Approved/Posted in Sheet |
| `/approve ID` | Approves specific post | Update Sheet row by Content ID |
| `/skip ID` | Skips a post (Waiting → Skipped) | Update status, won't be picked up |
| `/summary` | This week's performance | Aggregate Sheet data |
| `/pause` | Pauses all posting | Deactivate Workflow 2 via n8n API |
| `/resume` | Resumes posting | Reactivate Workflow 2 |
| `/preview ID` | Shows caption for a post | Fetch row and format as message |

### Content Calendar View (Second Sheet Tab)

Create a second tab in Google Sheets: `📅 Calendar View`

```
Week | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday
W01  | Post A | Post B  | -         | Post C   | Post D | Post E   | -
     | Career | Social  |           | All      | Social | Social   |
```

n8n writes to this tab automatically using the Week Number column.

### A/B Caption Testing

Store all 3 AI caption variations in the Sheet (Columns E, F, G). When posting:
- **LinkedIn:** Use Caption V1 (most formal)
- **Instagram:** Use Caption V2 (most casual)
- **Twitter:** Use Caption V3 (most punchy)

Track which variation gets more engagement over time.

### Smart Batch Scheduling

Instead of posting everything approved at once, spread them out:

```javascript
// In Workflow 2 — add delay between posts
// Only post 1 item per platform per 2-hour window
// This prevents platform spam detection
const postedToday = await getPostedCountToday(); // query Sheet
if (postedToday >= 3) {
  // Schedule for next available slot, don't post now
  return 'postpone';
}
```

### Content Performance Tracking (Future)

Add a follow-up workflow (runs 48 hours after posting):
- Calls each platform's API to get likes, comments, shares, saves
- Updates Sheet with engagement data
- AI analyzes what content performed best → suggests content strategy

---

## 13. Troubleshooting Guide

| Issue | Likely Cause | Fix |
|---|---|---|
| File in Init but no Sheet row | Flow A missed it (timing/error) | Nightly cleanup catches orphans. Check execution log. |
| Status stuck on `Approved` | API call failed silently | Check Error Log column. Re-run Flow B manually. |
| Duplicate Sheet rows | File processed twice | Ensure dedup Code node (Step 5) checks File ID properly. |
| Instagram post failed | Meta token expired (60-day limit) | Refresh token in Meta Developer Console. Set monthly reminder. |
| Twitter media upload failed | File too large (>5MB for images, >512MB video) | Compress file before uploading. Add resize step. |
| TikTok rejected | Wrong codec/format | Only upload H.264 MP4. Add FFmpeg pre-processing node. |
| LinkedIn post rejected | Text too long or company page permissions | Check character limit and page admin permissions. |
| Sheets API quota exceeded | Too many reads/writes | Batch Sheet operations. Add delays between iterations. |
| n8n execution timeout | Flow takes too long | Split long loops into sub-workflows with wait nodes. |
| Pinterest pin not showing | Board is secret | Make board public or use the correct board ID. |
| Telegram notifications not arriving | Bot not started | Message your bot first. Confirm Chat ID is correct. |
| YouTube upload stuck | OAuth token expired | Re-authenticate Google credential in n8n Settings. |
| AI caption in wrong language | System prompt not specifying language | Add "Always respond in English" to both AI prompts. |

### Error Handling Best Practices in n8n

```
For EVERY platform posting node:
1. Wrap in a try/catch using "Error Trigger" node (Settings → On Error)
2. On error: log to Error Log column in Sheet
3. Don't let one platform failure break all others (use Continue on Fail)
4. Set node setting: "Continue on Fail" = true for posting nodes
5. After Merge node, check which platform responses have errors
```

---

## 14. Node Count Summary

| Workflow | Nodes | Trigger |
|---|---|---|
| Flow A: Content Discovery | 22 nodes | Daily 8:00 AM |
| Flow B: Approval & Posting | 27 nodes | Every 2 hours |
| Flow C: Nightly Cleanup | 15 nodes | 11:30 PM daily |
| **Total** | **64 nodes** | **3 schedules** |

| Category | Count |
|---|---|
| Social Media Platforms Supported | 10 |
| Google Drive Operation Types | 5 (List, Get, Download, Move, Check) |
| Google Sheets Operation Types | 4 (Read, Append, Update, Filter) |
| AI API Calls Per New Content | 2 (Vision + Caption) |
| Platform Caption Character Limits Handled | 10 |
| **Your Manual Inputs Required** | **1 (Waiting → Approved)** |

---

## Quick Start Summary

```
1. Create Google Drive folders (4 folders) → note IDs
2. Create Google Sheet with 20 columns → note Sheet ID
3. Collect API credentials for all 10 platforms + Telegram + OpenAI
4. Copy the AI prompt from Section 9 → paste into Claude/ChatGPT
5. Import generated JSON into n8n
6. Replace all {{PLACEHOLDERS}} with real IDs
7. Run Flow A manually with a test image
8. Verify Sheet row appears (Status = Waiting)
9. Change status to Approved
10. Run Flow B manually
11. Verify all platforms posted
12. Activate all 3 scheduled workflows
13. Drop your first real content into Init Posts and enjoy 🎉
```

---

*Your one job: Change a dropdown from `Waiting` to `Approved`. Everything else is automated.*

---

> Built as a complete replacement for a social media management team.
> Runs 24/7, posts to 10+ platforms, never misses a beat.
