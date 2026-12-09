---
title: "Building Fooderal Reserve: a recipe manager for my household"
categories: projects
permalink: /blog/building-fooderal-reserve/
tags: [React, TypeScript, FastAPI, PostgreSQL, AI-assisted development]
summary: How I built a self-hosted recipe manager in under a week by running an AI coding assistant like a small team, and the problems that turned out to be interesting.
image: /assets/projects/fooderal-reserve/og.jpg
---

<!--
  DRAFT for Scott to review. Things to check before publishing:
  - Every sentence is written in your voice; change anything that isn't how you'd say it.
  - The numbers in "By the numbers" were counted from the repo on 2026-12-09. Re-count if you add more.
-->

Every week in our house starts with the same question: what's for dinner? We had recipes saved in browser bookmarks, screenshots, a notes app and a couple of cookbooks, and nobody could ever remember what was already in the pantry. So I built **[Fooderal Reserve]({{ '/projects/fooderal-reserve/' | relative_url }})**, a self-hosted recipe manager that answers that question and then writes the shopping list.

<figure>
  <img src="{{ '/assets/projects/fooderal-reserve/recipes.webp' | relative_url }}" width="1280" height="800" alt="Fooderal Reserve's recipe list with photos, search and tag filters.">
  <figcaption>The recipe list, with search, a cuisine filter and tags.</figcaption>
</figure>

## What it does

- **Spin for dinner.** A wheel picks a random recipe, optionally limited to a cuisine, a maximum difficulty or some tags.
- **Cook from the pantry.** Tell it what you have and it ranks recipes by how few ingredients you're missing. Salt, pepper, oil and water can be assumed.
- **Import from a link.** Paste a URL and it reads the recipe data most sites publish, shows what the site wrote next to each parsed ingredient, and flags anything it had to guess. The source link stays on the recipe.
- **Save from paid sites** like NYT Cooking with a bookmark, without the app ever knowing my password for them.
- **Plan the week.** One lunch for the whole week and a dinner for each night, picked by hand or filled at random.
- **One shopping list.** Amounts from every recipe are combined and converted, grouped by store area (produce, meat, dairy and so on), and whatever is already in the pantry is subtracted.
- **Scale servings.** Every amount changes with the servings and is rounded to something you can measure: 4 tablespoons becomes ¼ cup, not 0.25 cups.
- **Nutrition** per serving, from USDA FoodData Central data.
- **Cook mode** with big text, an ingredient checklist and timers you start by tapping the time in a step.
- **"I made this"** logs a cook and takes what it used out of the pantry.
- **Ratings, notes, search, tags and photos.**
- **Accounts.** Everyone signs in; recipes are private unless you mark them shareable, and an admin panel manages users.

## The stack

- **Front end:** React 19 and TypeScript on Vite, with React Router and plain CSS design tokens for light and dark themes. Tests in Vitest.
- **API:** Python and FastAPI, SQLAlchemy 2 and Alembic migrations. Tests in pytest, against a real PostgreSQL database rather than mocks.
- **Database:** PostgreSQL 16.
- **Running it:** Docker Compose with three containers (database, API, and nginx serving the built front end), so it runs the same on my PC or on an AWS EC2 instance.
- **License:** MIT, written from day one as if it were public: no secrets in the code, an `.env.example`, and no default passwords.

## How I built it: running an AI assistant like a small team

I built Fooderal Reserve with Claude, Anthropic's AI assistant, but not as a single long chat. I treated it like a small team. One "coordinator" conversation held the overall plan and talked to me; each feature (the spin wheel, the pantry, URL import, shopping lists, the meal plan and so on) got its own thread that worked in parallel on its own branch, and a core thread owned the main codebase and merged features in.

My job was the one a tech lead or product owner has:

- **Writing the requirements.** For example: ingredient rows are *quantity, measurement, name*; lunches can repeat all week but dinners can't; users see only their own recipes unless one is shared.
- **Making the calls** the work couldn't make on its own. I picked USDA FoodData Central as the ingredient and nutrition source, chose the MIT license, decided that servings belong on the shopping trip rather than the meal plan, and decided we would never store passwords for paid recipe sites.
- **Reviewing and merging.** Every feature after the first build landed as a pull request I reviewed.
- **Testing it with my own recipes,** which found problems the tests didn't.

A few things made this work better than I expected:

1. **A written contract between threads.** The core thread published a short `CONTRACT.md` describing the models, the API conventions and how migrations chain. Feature threads built against it, so they could work at the same time without stepping on each other.
2. **Small, reviewable pull requests.** Each one did one thing and came with tests, which kept review fast.
3. **Shared project memory.** Decisions I made were written down once (for example, "servings are set on the shopping list, not the plan"), so a new thread didn't ask me the same question twice.

The result was a working app with more than a dozen features in about six days of part-time work.

## The interesting problems

### Importing from sites that don't want to be scraped

Most recipe sites publish their recipe as schema.org JSON-LD for search engines, so parsing is the easy part. Fetching was harder: Allrecipes, Simply Recipes, Food Network and Budget Bytes all answered a normal Python HTTP client with **403 Forbidden**. Adding browser headers or HTTP/2 helped only sometimes, because these sites also look at how the TLS connection itself is made.

The fix was to fetch pages with `curl_cffi`, which connects the way Chrome does. Every one of those sites then returned the page and its recipe data. Because a site can always change its mind, there's also a fallback: paste the page source or just the recipe text, and a plain-text parser does its best.

Fetching arbitrary URLs from a server is also a security risk, so the importer has an **SSRF guard**: it only connects to public IP addresses and re-checks every redirect. That matters on AWS, where a request to the instance metadata address could leak credentials.

### Paid sites, without storing anyone's password

I subscribe to NYT Cooking, which has no API. The obvious approach, storing my login and having the server sign in as me, is against their terms and a bad idea anyway. Instead there's a **"Send to Fooderal" bookmark**. When I'm on a recipe page, already signed in, I click it. It copies only the recipe data from the page (the JSON-LD, the title and the preview image) and hands it to a Fooderal tab with `postMessage`, addressed only to my Fooderal site. The import page accepts it only from the tab that opened it, and the server only from an https page on a site I've linked and turned on. Fooderal never sees a password or cookie and never visits the site as me.

### A shopping list that adds up

Combining "2 tbsp butter" and "¼ cup butter" into one line means knowing units. Amounts are stored as unit codes, volumes and weights convert within their own kind, and the total is formatted back into kitchen-friendly fractions. Each ingredient has a store category, seeded from USDA food groups, so the list comes out in the order you walk the store. When a week's plan becomes a list, pantry amounts are subtracted so you only buy the difference, and each item shows how much the pantry covered.

### Rounding like a cook

Scaling a recipe by 1.5 turns ⅓ cup into 0.5 cups, which is easy, but it also produces things like 0.375 teaspoons. Amounts in US units snap to the nearest fraction a measuring set actually has, never round down to zero, and move to a tidier unit when there is one. Metric amounts stay decimal. Amounts the parser couldn't read are left alone and marked "(not scaled)" instead of guessed.

### Privacy in one place

"You see your own recipes plus shared ones, and only the owner can edit" is easy to get wrong in one endpoint out of twenty. That rule lives in one function that every query goes through, with tests for each case.

## By the numbers

- About **5,000 lines of Python** and **8,200 lines of TypeScript**.
- About **260 automated tests** (175 in pytest, 89 in Vitest).
- **10 database migrations**, **7 pull requests** after the initial build.
- Built from **December 4 to December 9, 2026**.

## What I learned

- **Spec quality is the bottleneck.** The features I described precisely came out right the first time. The ones I described loosely came back with reasonable guesses that weren't what I wanted. Writing "lunches repeat, dinners don't" up front saved more time than any amount of review afterwards.
- **Parallel work needs contracts.** The written contract and the migration chain did for the AI threads exactly what API agreements do for human teams.
- **Real data finds real bugs.** Tests passed on synthetic recipes; my own recipes found the Allrecipes block, odd units and ingredient lines no parser expected.
- **Decide the security posture early.** "No secrets in the repo, no default passwords, never store third-party credentials" shaped several designs for the better.

## What's next

I deliberately put off CI, deployment to AWS and automated database backups. It's a small app for one household, and they'll come when it moves off my PC. <!-- Scott: add what you actually plan next, or delete this line. -->

The code is open source under the MIT license: **[smyers24/fooderal-reserve on GitHub](https://github.com/smyers24/fooderal-reserve)**. The README has screenshots of every feature and the steps to run your own copy.
