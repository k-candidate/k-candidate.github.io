---
layout: post
title: "Exploring Gemini Enterprise, Building a Custom Sales Assistant Agent Using Agent Designer (Workflow Builder), And Creating a Reusable Skill"
date: 2026-12-19 00:00:00-0000
categories: 
---

How does Gemini Enterprise work? How to build a custom sales assistant agent using Agent Designer (Workflow Builder)? How to create a reusable skill? That's what I do in this video recording.

Whenever the cursor is not moving, I am reading documentation or searching in another window. Feel free to speed up the playback or skip ahead.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <iframe 
    src="https://www.youtube.com/embed/N1Y48VoWWIE" 
    title="Gemini Enterprise"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>

## What's in the recording:

- Inspecting sample enterprise files in Cloud Storage and Drive, plus adding a calendar event
- Connecting Drive and Calendar data stores to Gemini Enterprise and querying across them
- Building and publishing a custom Sales Assistant using the no-code workflow builder
- Creating a reusable `SKILL.md` package for brand tone and formatting
- Running deep research reports and generating multimodal overviews in Notebook

## Key Takeaways

- **Custom agents** act as specialized personas tied to specific data connectors.
- **Skills** are lightweight Markdown packages (`SKILL.md` with YAML frontmatter) triggered via `/` or `@` commands to enforce consistent formatting or rules across any chat.
- **No-Code Workflow Builder:** Unlike code-first frameworks like Google ADK, the Agent Designer lets you wire up single-step or multi-step workflows visually, test runs in a live preview pane, and configure scheduled triggers without writing boilerplate code.
- **Data Grounding and Permissions:** Linking external repositories like Drive lets the assistant search across enterprise knowledge while preserving original source access controls.
