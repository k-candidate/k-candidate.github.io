---
layout: post
title: "Going Multimodal: Building a Streamlit App with the Gemini API in Gemini Enterprise Agent Platform"
date: 2026-12-21 00:00:00-0000
categories: 
---

Text-only LLMs are feeling kinda passé at this point. Multimodal models are here, and honestly they've been here for a while. In this post I'm playing around with the Gemini API in Gemini Enterprise Agent Platform. All the code is in [https://github.com/k-candidate/gemini-api-agent-platform](https://github.com/k-candidate/gemini-api-agent-platform).

If you haven't used it yet, Gemini is Google's family of natively multimodal AI models. Depending on what you're building, the API gives you three main tiers:
- Gemini Pro: Built for maximum accuracy and heavy-duty reasoning.
- Gemini Flash: Designed for low latency and fast multimodal performance.
- Gemini Flash-Lite: Optimized for speed and cost efficiency.

On Google Cloud, the Agent Platform gives you a unified interface to work with these models. It lets you feed in audio, images, video, or text, and generate text, images, and audio back. Under the hood, it's a full ML platform where you can train, deploy, and customize models with built-in enterprise security, privacy, and compliance.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <iframe 
    src="https://www.youtube.com/embed/-4AGD-dwK2Y" 
    title="Making an App with the Gemini API in Gemini Enterprise Agent Platform"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen>
  </iframe>
</div>
