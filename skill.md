---
title: blog-post-generation
author: Doug Lewis
email: dougalewis@gmail.com
date: 2026-02-17
copyright: © 2026 Doug Lewis
name: blog-post-generation
description: Write a blog based on a recent headline that is directly related to or relevant to [your audience]. Use when the user asks to "write a blog", "[your brand] blog", "blog post", "[your audience] blog", "[your audience] blog post", or wants to create content for the [your brand] blog.
version: 1.0.0
---

# Blog Post Skill

Write a blog based on a recent headline that is directly related to or relevant to [your audience]. The blog post should not exceed 700 words and should include at least one CTA or mention of [your brand].

## Guidelines

- The headline should be attention-grabbing, but not click-baity (never headlines that include "you'll never guess", "click to find out more", etc.)
- Recommend a hero image creative that would be relevant to the blog post for me to find on Unsplash or generate via an AI image generator.
- Do NOT use em dashes (—).
- Style and tone should be casual, like talking to a friend over coffee.
- After writing the blog post, automatically save it as BOTH a markdown file AND a styled HTML file in [your project folder] with the filename format `YYYY-MM-DD-short-title.md` and `YYYY-MM-DD-short-title.html` (e.g., `2026-02-17-joint-commission-nurse-staffing.md` and `.html`).

## HTML Template Requirements

The HTML file should be a styled, branded preview using these [your brand] brand standards:

- **Font:** [primary font] (from Google Fonts) for headings and body text
- **H1/H2 color:** [primary color] (#000000)
- **Body text:** [primary text color] (#000000), 17px, line-height 1.7
- **Links:** [secondary color] (#49E1BB), bold, no underline
- **Background:** [Snow Gray] (#F9F9F9) page, White (#FFFFFF) content card
- **Brand bar:** A 4px gradient bar ([primary color] to [secondary color]) at the top of the content card
- **Hero image note:** Displayed in a left-bordered callout box at the bottom (border color: [primary color])
- **Max width:** 680px centered container with 48px/40px padding
- **Include Google Fonts link** for [primary font] in the `<head>`
