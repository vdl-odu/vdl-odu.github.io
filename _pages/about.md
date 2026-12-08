---
layout: about
title: home
permalink: /
subtitle: Valkyrie Defense Lab &middot; Old Dominion University

selected_papers: false
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

{% include lab_author_styles.liquid %}

<style>
  .vdl-sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
  .vdl-mission { font-size: 1.15rem; line-height: 1.75; margin: 0.5rem 0 2rem; }

  .vdl-join-btn {
    display: inline-block;
    padding: 0.7rem 1.6rem;
    border-radius: 6px;
    background: var(--global-theme-color, #2698ba);
    color: #ffffff !important;
    font-weight: 600;
    text-decoration: none;
    transition: filter 0.2s ease, transform 0.2s ease;
  }
  .vdl-join-btn:hover, .vdl-join-btn:focus-visible { filter: brightness(1.1); transform: translateY(-2px); text-decoration: none; }
</style>

<p class="vdl-mission">[TODO: Katie] Mission paragraph. Two to four plain sentences on what the lab does and who it serves.</p>

<h2 class="vdl-sr-only">Research directions</h2>

{% include vdl_research_cards.liquid %}

<p><a class="vdl-join-btn" href="{{ '/join/' | relative_url }}">Join the lab</a></p>

## Partners

[TODO: partner logos pending approval]
