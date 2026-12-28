---
layout: post
title: "Sanitizing Prompts and Responses with GCP Model Armor"
date: 2026-12-24 00:00:00-0000
categories: 
---

In LLMs, how to deal with PII or actionable content or legally risky content? That's what I have been looking into via [this Jupyter Notebook](https://github.com/k-candidate/gcp-modelarmor/blob/main/model-armor.ipynb) in Gemini Platform Workbench.

Model Armor screens both user prompts and LLM responses for risks such as harmful content, prompt injection, and sensitive data leaks. It is a central place to enforce security policies for AI applications, acting as a filter to ensure interactions are safe and compliant.

<iframe
  src="https://k-candidate.github.io/nbviewer.js/viewer.html#aHR0cHM6Ly9naXRodWIuY29tL2stY2FuZGlkYXRlL2djcC1tb2RlbGFybW9yL2Jsb2IvbWFpbi9tb2RlbC1hcm1vci5pcHluYgo="
  width="100%"
  height="1000"
  style="border:1px solid #ddd; border-radius:6px;"
  loading="lazy"
  title="GCP Model Armor">
</iframe>
