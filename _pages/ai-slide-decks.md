---
layout: single
permalink: /ai-slide-decks/
title: "AI Slide Decks"
author_profile: true
redirect_from:
  - /ai-slide-decks
  - /ai-slide-decks.html
slide_decks:
  - file: /slides/Two_Frontiers_of_Intelligence.pdf
    title: "The Two Frontiers of Intelligence"
    date: "Dec 12, 2026"
  - file: /slides/LLM10_Improper_Output_Handling.pdf
    title: "LLM10: Improper Output Handling"
    date: "Oct 4, 2026"
  - file: /slides/LLM06_Unbounded_Consumption.pdf
    title: "LLM06: Unbounded Consumption"
    date: "Oct 3, 2026"
  - file: /slides/LLM08_Hidden_Context_Exposure.pdf
    title: "LLM08: Hidden Context Exposure"
    date: "Sep 27, 2026"
  - file: /slides/LLM03_Excessive_Agency.pdf
    title: "LLM03: Excessive Agency"
    date: "Sep 20, 2026"
  - file: /slides/LLM04_Supply_Chain.pdf
    title: "LLM04: Supply Chain"
    date: "Sep 20, 2026"
  - file: /slides/LLM02_Sensitive_Info_Disclosure.pdf
    title: "LLM02: Sensitive Info Disclosure"
    date: "Sep 7, 2026"
  - file: /slides/agent_runtime_infra.pdf
    title: "Agent Runtime Infrastructure"
    date: "Sep 3, 2026"
  - file: /slides/MCP_Basics.pdf
    title: "MCP Basics"
    date: "Aug 16, 2026"
  - file: /slides/LLM01_Prompt_Injection.pdf
    title: "LLM01: Prompt Injection"
    date: "Aug 14, 2026"
  - file: /slides/Agent_Frameworks.pdf
    title: "Agent Frameworks"
    date: "Aug 14, 2026"
---

<!--
  HOW TO ADD A DECK
  ------------------
  1. Drop the PDF into the /slides/ folder in this repo.
  2. Add one entry to the `slide_decks` list in this page's front matter:

     slide_decks:
       - file: /slides/My_New_Deck.pdf
         title: "My New Deck"
         date: "Jan 1, 2027"

     file is the FULL site-relative path (starting with /slides/...).
     Order in the list = order shown on the page. Newest deck first.
-->

<style>
.mpk-decks {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin: 1.5em 0 2.5em;
  padding: 0;
  list-style: none;
}

.mpk-decks__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 14px 18px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  text-decoration: none;
  transition: box-shadow 0.25s ease, transform 0.25s ease;
}

.mpk-decks__item:hover,
.mpk-decks__item:focus {
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.12);
  transform: translateY(-1px);
}

.mpk-decks__title {
  font-weight: 600;
  color: #3f4147;
}

.mpk-decks__date {
  color: #8a8f98;
  font-size: 0.85em;
  white-space: nowrap;
}

.mpk-decks__arrow {
  color: #52adc8;
  font-size: 1.1em;
}
</style>

These are decks I've put together (with Claude doing the heavy lifting) on some AI topics.

<div class="mpk-decks">
  {% for deck in page.slide_decks %}
  <a class="mpk-decks__item" href="{{ deck.file | relative_url }}" target="_blank" rel="noopener">
    <span class="mpk-decks__title">{{ deck.title }}</span>
    <span class="mpk-decks__date">{{ deck.date }}</span>
    <span class="mpk-decks__arrow">&rarr;</span>
  </a>
  {% endfor %}
</div>
