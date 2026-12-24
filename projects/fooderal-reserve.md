---
title: Fooderal Reserve
permalink: /projects/fooderal-reserve/
lede: A self-hosted recipe manager for my household. Spin a wheel when nobody can decide what's for dinner, see what you can cook with what's in the pantry, plan the week, and walk into the store with one tidy list.
description: A self-hosted recipe manager built with React, TypeScript, FastAPI and PostgreSQL.
image: /assets/projects/fooderal-reserve/og.jpg
---
<ul class="chips" aria-label="Built with">
  <li>React 19</li><li>TypeScript</li><li>Vite</li><li>Python</li><li>FastAPI</li><li>SQLAlchemy</li><li>PostgreSQL 16</li><li>Docker Compose</li><li>MIT license</li>
</ul>

<p class="button-row"><a class="button" href="https://fooderalreserve.com/demo/">Try the live demo</a> <a class="button secondary" href="{{ '/blog/building-fooderal-reserve/' | relative_url }}">Read how I built it</a></p>

<p class="muted">The demo runs entirely in your browser with sample data: try anything, and nothing you change leaves your browser.</p>

<figure class="shot-wide">
  <img src="{{ '/assets/projects/fooderal-reserve/recipes.webp' | relative_url }}" width="1280" height="800" alt="The recipe list: recipe cards with photos, a search box, a cuisine filter and tag chips.">
</figure>

## What it does

<ul class="feature-list">
  <li><strong>Spin for dinner:</strong> a wheel picks a random recipe, optionally limited by cuisine, difficulty or tags.</li>
  <li><strong>Cook from the pantry:</strong> recipes ranked by how few ingredients you're missing.</li>
  <li><strong>Explore:</strong> a feed of recipes other people have shared, with suggestions based on what you cook and what's in your pantry. <a href="{{ '/blog/fooderal-reserve-explore/' | relative_url }}">How it works</a>.</li>
  <li><strong>Import from a link:</strong> reads the recipe data most sites publish, flags anything it had to guess, and keeps the source link.</li>
  <li><strong>Save from paid sites:</strong> a bookmark sends a recipe from sites like NYT Cooking without Fooderal ever holding your password.</li>
  <li><strong>Weekly meal plan:</strong> one lunch for the week and a dinner each night, picked or filled at random.</li>
  <li><strong>One shopping list:</strong> combined amounts, grouped by store area, minus what's already in the pantry.</li>
  <li><strong>Serving scaler:</strong> every amount changes with the servings, rounded to sensible kitchen fractions.</li>
  <li><strong>Nutrition:</strong> calories and macros per serving from USDA FoodData Central.</li>
  <li><strong>Cook mode:</strong> big text, an ingredient checklist and tap-to-start timers.</li>
  <li><strong>"I made this":</strong> logs a cook and takes what it used out of the pantry.</li>
  <li><strong>Ratings, notes, search and tags,</strong> plus recipe photos.</li>
  <li><strong>Accounts:</strong> private recipes by default, shareable on request, and an admin panel for users.</li>
</ul>

## Screenshots

<div class="gallery">
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/spin-wheel.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="The spin wheel with cuisine, difficulty and tag filters.">
    <figcaption>Spin the wheel, with optional cuisine, difficulty and tag filters.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/pantry.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="Pantry items on the left and recipe suggestions ranked by missing ingredients on the right.">
    <figcaption>Pantry, with recipes ranked by how few ingredients you're missing.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/explore.webp' | relative_url }}" width="1280" height="687" loading="lazy" decoding="async" alt="The Explore feed suggesting a shared recipe, with why it was picked and how much of it is in the pantry.">
    <figcaption>Explore shared recipes, with suggestions that say why they were picked.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/import.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="Reviewing an imported recipe, with guessed fields marked.">
    <figcaption>Import from a link, then review what was parsed before saving.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/meal-plan.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="A weekly meal plan with one lunch and a dinner for each night.">
    <figcaption>A week of meals: one lunch, a dinner each night.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/shopping-list.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="A shopping list grouped into produce, meat, dairy and grocery sections.">
    <figcaption>One shopping list, grouped by store area.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/recipe-detail.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="A recipe page with the serving scaler and nutrition panel.">
    <figcaption>Recipe page with the serving scaler and USDA-based nutrition.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/cook-mode.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="Cook mode showing one step in large text, an ingredient checklist and a running timer.">
    <figcaption>Cook mode, with timers that start from the step text.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/pantry-deduction.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="Reviewing the pantry changes after marking a recipe as made.">
    <figcaption>"I made this" takes the ingredients out of the pantry.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/admin.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="The admin panel listing users with options to reset passwords and grant admin.">
    <figcaption>Admin panel for creating and managing users.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/projects/fooderal-reserve/mobile-dark.webp' | relative_url }}" width="390" height="844" loading="lazy" decoding="async" alt="A recipe page on a phone in dark mode." class="shot-phone">
    <figcaption>Works on a phone, in light or dark mode.</figcaption>
  </figure>
</div>

## How it's built

- **Front end:** React 19 and TypeScript on Vite, with React Router and hand-written CSS design tokens for light and dark themes. Tested with Vitest.
- **API:** Python with FastAPI, SQLAlchemy 2 and Alembic migrations, tested with pytest against a real PostgreSQL database.
- **Data:** PostgreSQL 16. Nutrition comes from the USDA FoodData Central SR Legacy dataset, mapped to about 235 seeded ingredients.
- **Running it:** Docker Compose with three services (database, API, and nginx serving the web app), so it runs the same on a laptop or an AWS EC2 instance.
- **Security:** no default passwords in code, bcrypt-hashed passwords with JWT sessions, an SSRF guard on recipe import, and photos stripped of location data and served through signed links.

<p class="callout">The source is private for now. I'm happy to walk through it; <a href="mailto:{{ site.author.email }}">get in touch</a>.</p>
