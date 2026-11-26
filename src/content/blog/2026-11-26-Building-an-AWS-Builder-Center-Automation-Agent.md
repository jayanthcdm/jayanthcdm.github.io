---
title: "Building an AWS Builder Center Automation Agent"
description: "A practical investigation into browser automation, Firefox, Selenium, Playwright, and AWS Builder Center."
pubDate: 2026-11-26T00:00:00.000Z
tags:
  - AWS
  - Automation
  - Python
  - Playwright
  - Selenium
  - Firefox	
---

# Building an AWS Builder Center Automation Agent

## Introduction

The objective of this project is to build a personal automation agent for [AWS Builder Center](https://builder.aws.com/).

The primary goal is simple: discover the first available blog article and like it automatically, subject to AWS-supported methods and usage policies.

Reading and analysing articles using a local AI model are secondary capabilities.

This project uses Python, browser automation, and Ollama to explore how much of this workflow can be automated.

## Project Objectives

The intended workflow is:

1. Open AWS Builder Center.
2. Discover published blog articles.
3. Select the first discovered article.
4. Check whether the article has already been liked.
5. Like the article if the operation is supported and permitted.
6. Record the result to avoid duplicate actions.
7. Execute the workflow daily at 12 PM.

Additional functionality includes reading the first three articles and analysing their contents using a locally hosted language model.

## Technology Stack

|Component             |    Technology                 |
| -------------------- |    -------------------------- |
| Programming language |    Python                     |
| Browser automation   |    Playwright / Selenium      |
| Browser              |    Mozilla Firefox / Chromium |
| Local AI             |    Ollama                     |
| Language model       |    Qwen 2.5 3B                |
| Scheduling           |    systemd timer (planned)    |
| Data storage         |    JSON                       |
| Operating system     |    Fedora Linux               |

## Development Progress

### 1. Article Discovery

The article discovery component was implemented using Playwright.

It visits AWS Builder Center, identifies article links, removes duplicates, and saves discovered articles to:

`data/discovered_articles.json`

**Result:** 17 articles were successfully discovered during testing.

### 2. Article Reading

The article reader extracts:

- Article title
- Author
- Publication date
- Headings
- Main article content
- Code blocks

The reader was tested against three articles.

All three were successfully read and saved to:

`data/articles_read.json`

### 3. Local AI Analysis

Ollama was used to analyse the extracted article content.

The selected model was:

`qwen2.5:3b`

The analysis results were saved to:

`data/analyzed_articles.json`

The initial analysis completed successfully for all three articles.

### 4. Like Button Inspection

The Playwright inspector identified the article-level Like control.

The first discovered article was:

**Level Up With /builder/quest at AWS re\:Invent 2026**

The inspected button exposed:

- `aria-label="Like this article 37"`
- `aria-pressed="false"`
- Visible and enabled state

This confirms that the Like control could be identified in the inspected page.

It does not establish that an automated Like submission is supported or permitted.

## Browser Authentication Investigation

Authentication became the primary technical obstacle.

Three browser automation approaches were investigated.

### Playwright Chromium

Google and Amazon social sign-in attempts displayed browser security errors.

Google displayed:

> This browser or app may not be secure.

### Playwright Firefox

Firefox was installed through Playwright and successfully launched.

However, successful authentication through this automated browser was not established.

### Selenium + GeckoDriver

Selenium was installed in the existing Python virtual environment.

GeckoDriver successfully launched the installed Mozilla Firefox browser and navigated to AWS Builder Center.

However, Google social authentication again displayed:

> This browser or app may not be secure.

### Normal Mozilla Firefox

Normal Firefox, launched independently from Fedora, successfully accessed AWS Builder Center and supported the user's normal sign-in process.

This establishes an important distinction: the account works in normal Firefox, while the tested automated browser sessions encounter authentication restrictions.

## Verified Results

| Capability                         | Status          |
| ---------------------------------- | --------------- |
| Normal Firefox access              | Successful      |
| Normal Firefox authentication      | Successful      |
| Playwright Chromium launch         | Successful      |
| Playwright social authentication   | Blocked         |
| Playwright Firefox launch          | Successful      |
| Selenium Firefox launch            | Successful      |
| Selenium social authentication     | Blocked         |
| Article discovery                  | Successful      |
| Article reading                    | Successful      |
| Qwen analysis                      | Successful      |
| Like button inspection             | Successful      |
| Automated Like submission          | Not verified    |
| Official Like API                  | Not established |
| AWS permission for automated Likes | Not established |

## Current Technical Limitation

The main limitation is not article discovery, reading, or AI analysis.

It is authenticated interaction with AWS Builder Center through an automated browser session.

Changing browser automation frameworks does not guarantee that the identity provider will accept automated sign-in.

An element being visible and clickable in a browser does not prove that submitting the interaction through automation is an officially supported method.

## Next Investigation

Before implementing automated engagement, the following questions need to be resolved:

1. Does AWS Builder Center permit personal Selenium/WebDriver automation?
2. Does AWS provide an officially documented API for article interactions?
3. Is there a supported method to inspect and submit article Likes?
4. Are there alternative approved authentication and integration methods?

These questions remain unresolved.

The next development phase should investigate documented AWS interfaces and permitted integration methods rather than repeatedly switching browser automation frameworks.

## Conclusion

The initial development has successfully demonstrated article discovery, article extraction, and local AI analysis.

The primary Like functionality remains incomplete because authenticated browser automation has not been established.

The project will continue incrementally, with each development phase validated independently.

The objective is not simply to make a browser click a button. It is to build a reliable automation agent using supported and permitted interfaces.

---

**Project status:** Article discovery, reading, and AI analysis are working. Authenticated Like automation remains under investigation.
