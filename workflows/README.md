# Social Media AI Agent — n8n Workflows

This directory contains the 3 n8n workflow JSON files for the Personal Social Media AI Agent.

## Workflow Files

| File | Trigger | Purpose |
|---|---|---|
| `flow_a_content_discovery.json` | Daily 8:00 AM | Scans Google Drive, runs AI analysis, creates Sheet rows, sends approval notifications |
| `flow_b_approval_poster.json` | Every 2 hours (8AM–10PM) | Posts approved content to all platforms, updates records |
| `flow_c_nightly_cleanup.json` | 11:30 PM daily | Retries failures, recovers orphan files, sends weekly email report |

## How to Import

1. Open your **n8n dashboard**
2. Click **+** → **Import from File**
3. Import each `.json` file one by one
4. All 3 workflows should be tagged `social-media-agent`

## Required Credentials (set in n8n Settings → Credentials)

| Credential Name | Type | Used In |
|---|---|---|
| `Google Sheets account` | Google Sheets OAuth2 | All flows |
| `Google Drive account` | Google Drive OAuth2 | All flows |
| `OpenAI account` | OpenAI API | Flow A |
| `Telegram account` | Telegram API | Flow A, B |
| `LinkedIn account` | LinkedIn OAuth2 | Flow B |
| `Twitter account` | Twitter OAuth2 | Flow B |
| `Pinterest account` | Pinterest OAuth2 | Flow B |
| `Facebook account` | Facebook Graph API | Flow B |
| `YouTube account` | YouTube OAuth2 | Flow B |
| `Gmail account` | Gmail OAuth2 | Flow C |

## Required Environment Variables

Set these in **n8n Settings → Variables** (or as system env vars):

```
GOOGLE_SHEET_ID          = [Your Google Sheet ID from URL]
INIT_FOLDER_ID           = [Init Posts Google Drive folder ID]
IN_PROGRESS_FOLDER_ID    = [In Progress folder ID]
DONE_FOLDER_ID           = [Done Posts folder ID]
FAILED_FOLDER_ID         = [Failed Posts folder ID]
TELEGRAM_CHAT_ID         = [Your Telegram chat ID]
IG_USER_ID               = [Instagram User ID]
IG_ACCESS_TOKEN          = [Instagram/Threads access token]
FB_PAGE_ID               = [Facebook Page ID]
CAREER_BOARD_ID          = [Pinterest Career board ID]
SOCIAL_BOARD_ID          = [Pinterest Social board ID]
TIKTOK_TOKEN             = [TikTok API token]
SNAPCHAT_TOKEN           = [Snapchat Marketing API token]
SNAPCHAT_AD_ACCOUNT_ID   = [Snapchat Ad Account ID]
REPORT_EMAIL             = [Email address for weekly reports]
```

## Google Sheets Setup

Create a Sheet named **`Social Media Agent — Content Log`** with these columns (A–T):

| Col | Name | Notes |
|---|---|---|
| A | Content ID | Auto: `YYYYMMDD-001` |
| B | File Name | |
| C | Drive URL | |
| D | File Type | Dropdown: `Image, Video, Carousel` |
| E | AI Caption | |
| F | Caption V2 | |
| G | Caption V3 | |
| H | Platform Category | Dropdown: `All, Career, Social` |
| I | Target Platforms | |
| J | **Post Status** | Dropdown: `Waiting, Approved, Posted, Failed` **← Your only manual action** |
| K | Scheduled Time | |
| L | Actual Post Time | |
| M | Posted URLs | |
| N | Drive Status | Dropdown: `Init, In Progress, Done, Failed` |
| O | Error Log | |
| P | AI Analysis Notes | |
| Q | Approval By | |
| R | Notes | |
| S | Attempt Count | |
| T | Week Number | |

## Your Only Job

> Drop content in the **Init Posts** Google Drive folder, then open the Google Sheet and change **`Waiting → Approved`** on the rows you want posted.

Everything else is automated.

## Flow Diagram

```
Drop content in Google Drive (Init Posts)
        ↓
Flow A [8 AM] → AI analyzes + creates Sheet rows → Telegram: "Approve me"
        ↓
You change status: Waiting → Approved
        ↓
Flow B [every 2h] → Posts to all platforms → Updates Sheet → Telegram confirms
        ↓
Flow C [11:30 PM] → Retries failures → Recovers orphans → Weekly email report
```
