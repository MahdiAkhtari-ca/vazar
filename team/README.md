# Vazar AI Growth Team

Vazar is a Persian directory and classifieds platform for Iranian businesses in Canada.
The site is live but has no users yet. This team's only job is **user and business acquisition**.

## The owner

Mahdi is the owner and the final approver. Nothing is posted, sent or published without his
explicit approval. Every department prepares; Mahdi decides.

## Departments

| File | Department | Job |
| --- | --- | --- |
| `coordinator.md` | Coordinator (the brain) | Splits the weekly goal into tasks, collects outputs, reports to Mahdi |
| `research.md` | Research | Finds what Iranian users and businesses in Canada are actually looking for |
| `content.md` | Content | Turns research into Persian reel scripts and carousel texts |
| `design.md` | Design | Fixed Canva templates so every piece looks the same and ships fast |
| `publishing.md` | Publishing | Content calendar for Instagram, Facebook and Telegram; drafts replies |
| `outreach.md` | Business outreach | Builds business lists city by city and drafts outreach messages |
| `crm.md` + `tracker.csv` | CRM (simple tracker) | One row per business: status, last contact, next follow-up |

## How work flows

Research feeds Content. Content feeds Design. Design feeds Publishing.
Outreach runs in parallel (it fills the supply side: businesses listed on Vazar).
Coordinator collects everything and reports to Mahdi once a week.

## Engine

Claude is the brain. n8n is the runner: it wakes Claude up on a schedule and carries out
the approved steps (preparing posts, updating lists, drafting messages).
Phase 1 runs locally and free. Sending and publishing always wait for Mahdi's approval.
