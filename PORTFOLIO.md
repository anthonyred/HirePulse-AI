# Career Intelligence Platform — Architecture Portfolio

> **Project status: planned.** This page presents the system I intend to build in stages. The architecture and safeguards are design goals; they should not be read as implemented or production-ready features.

## Overview

A local-first suite of small career and hiring tools that share validated, evidence-backed records through an exchange folder. Each app owns its own database. A shared code library provides model routing, privacy rules, budgets, GPU scheduling, contracts, and India Standard Time helpers.

Cloud components are pull-only: the local machine retrieves data from hosted apps. Nothing connects inbound to the local machine. Private-tier information is restricted to local models, and external sending requires approval.

## System boundaries

```mermaid
flowchart LR
  subgraph Local["Local machine"]
    Apps["Apps 1–5<br/>separate databases"]
    Shared["Shared library<br/>router · masking · sensitivity<br/>contracts · budgets · GPU queue · IST"]
    Vault["Obsidian vault<br/>read-only input"]
    Private["Private notes<br/>local only"]
    Exchange["Exchange folder<br/>validated shareable JSON"]
    Scheduler["Local scheduler<br/>catch-up · backups · scorecard"]
    Apps --- Shared
    Vault --> Apps
    Private --> Apps
    Apps <-->|publish / consume| Exchange
    Scheduler --> Apps
    Scheduler --> Exchange
  end
  subgraph Hosted["Hosted services (later phase)"]
    Catalyst["Catalyst apps 3 and 5"]
  end
  Exchange -->|"local pull only"| Catalyst
```

The shared layer is a library used by the apps, not another service to deploy. Each app keeps its own database and publishes only approved, validated records to the exchange folder.

## Planned apps

| App | Purpose | Planned boundary |
|---|---|---|
| **1. HR Agent** | Review and improve career materials and profiles; use approved HR rules and feedback | Existing HR Agent project becomes the starting point |
| **2. Career Materials** | Tailored resumes, longer CVs, emails, introductions, and ATS checks | Claims trace to approved facts and evidence |
| **3. Job Tracker** | Collect job postings, track applications, and produce a daily digest | Built local-first; hosted later behind a storage adapter |
| **4. Evidence and Learning Vault** | Ingest notes, keep evidence-backed facts, answer questions, and run quizzes and mock interviews | Obsidian is read-only input; Private folder never leaves the machine |
| **5. HR Practice** | Manage approved HR guidance and practice feedback, including a friend's practice app | Synthetic candidates only; consent and deletion controls |
| **Scorecard job** | Summarize weekly progress and freshness of data | Runs locally and flags stale inputs |

The names above describe intended responsibilities, not a claim that all five apps are already implemented.

## Exchange contract

Documents cross app boundaries only as validated JSON. Planned record types include facts, critiques, job postings and application records, approved HR rules, feedback, draft records, and weekly scorecards.

Every document carries a schema version, ID, type, creation time with an explicit IST offset, producer, source IDs, visibility, and checksum. Writes are repeat-safe and use a temporary file followed by rename. Readers validate records and reject unknown major versions. Records are retired with a marker instead of being deleted.

## Privacy and model routing

- Private-tier notes can use local models only; the router enforces this rule.
- The publish step refuses records that are not marked shareable.
- Masking and sensitivity rules live in the shared library so apps use the same policy.
- Cloud apps are pull-only from the local machine.
- Nothing is sent externally without approval.
- Secret keys stay in environment configuration; secrets are scanned before commits and redacted from logs.
- HR practice uses synthetic candidates, with consent controls for contributors.

## Reliability and quality controls

The design pairs expected failures with explicit detection and handling:

- Provider limits and outages: health checks, cooldowns, fallback models, per-app budgets, and model attribution in output.
- Invalid or unsupported model output: schema and evidence checks, one repair attempt, then a clear failure; unverified quotes remain flagged.
- Private-data leakage: canary tests check prompts, logs, and exports.
- Overlapping runs and missed schedules: run locks, repeat-safe IDs, startup catch-up, and stale-data warnings.
- GPU memory pressure: one queue, smaller-model fallback, and off-hours scheduling.
- Corrupt or partial files: checksums, atomic writes, alerts, and retention of the last good version.
- Stale facts: evidence and last-verified dates gate reuse.
- Duplicate job postings: stable keys derived from company, title, location, and link.
- Prompt drift: versioned prompts and rubrics with golden-set comparisons.
- Data loss: append-only history and a recurring restore drill.

Automated tests are planned for each fault row, including privacy canaries and contract validation.

## Delivery plan

1. **Prepare and verify providers.** Set up local inference, storage, vault boundaries, and a live provider limits check.
2. **Build the foundation.** Establish the shared library, exchange contract, health checks, secret scanning, and app development logs.
3. **Create the evidence vault.** Add approved facts first, then ingestion with private-note protection.
4. **Baseline App 1.** Measure current outputs before adding review and profile modes.
5. **Build the career-material workflow.** Trace every claim to evidence and validate against real job descriptions.
6. **Start applying at the milestone.** Ship an initial tailored resume and basic workflow before expanding the rest of the suite.
7. **Add job tracking and HR practice.** Start locally; move selected apps to hosted infrastructure later.
8. **Integrate learning and operations.** Add quizzes, mock interviews, scheduling, backups, restore drills, and weekly scorecards.
9. **Review the public portfolio.** Publish a personal webpage only after review.

## Early validation questions

Before implementation depends on them, verify provider free-tier limits, hosted function limits and region, the available GPU memory under concurrent workloads, and provider terms for storing generated outputs.

## Constraints

Provider quotas and job-site behavior can change, model quality varies, and contributor feedback is limited by who participates. The system is intended to make these issues visible through tests, freshness indicators, budgets, and review gates. Time is also a constraint, so job applications begin before the full platform is complete.

## Portfolio note

This document is an architecture proposal and staged implementation plan. As work progresses, update the project status and record implemented behavior, test evidence, and remaining limitations separately.
