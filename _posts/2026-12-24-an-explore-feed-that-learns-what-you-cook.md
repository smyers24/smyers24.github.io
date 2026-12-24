---
title: "An Explore feed that learns what you cook, without any AI"
categories: projects
permalink: /blog/fooderal-reserve-explore/
tags: [FastAPI, PostgreSQL, React, Recommendations, AI-assisted development]
summary: Fooderal Reserve now has a feed of shared recipes that suggests what to cook next from your habits and your pantry. The recommendation engine is one file of arithmetic.
image: /assets/projects/fooderal-reserve/og.jpg
---

Since [Fooderal Reserve went live]({{ '/blog/fooderal-reserve-goes-live/' | relative_url }}), it's ready for friends and family to join by invitation. But sharing was the weak spot: you could mark a recipe as shared, and then it was up to other people to find it.

So the app now has an **Explore** page: a social-style feed of the recipes people have chosen to share, with suggestions based on what you usually cook and what's already in your pantry. The live site is invite-only and just getting started, so the best place to try it is the **[demo](https://fooderalreserve.com/demo/)**, which has sample recipes and needs no account.

<figure>
  <img src="{{ '/assets/projects/fooderal-reserve/explore.webp' | relative_url }}" width="1280" height="687" decoding="async" alt="The Explore page on its For you tab. A Spanish Tortilla shared by another cook is suggested 'because you like vegetarian recipes and recipes with potatoes', with a full bar reading 'You have everything for this'. A side panel explains how suggestions are picked.">
  <figcaption>The For you tab, shown here with sample data.</figcaption>
</figure>

## What it does

- **For you** suggests shared recipes you haven't cooked yet. Each one says why it was picked and how much of it you already have, down to which ingredients are missing.
- **Newest** shows everything as it's shared. Click a cook's name to see only their recipes.
- **Liked** keeps the ones you want to come back to.
- **Not interested** hides a recipe and counts against similar ones. You can undo it.

## How it learns

"An algorithm that learns what you like" sounds like it needs a machine learning model. For a few households, it doesn't. There isn't enough data to train anything useful, and an AI service would add a running cost to an app that lives on about $11 a month. What it does have is good signals, because planning, cooking and rating all happen in the app.

### Step 1: turn habits into a taste profile

Every recipe you've interacted with gets a weight:

- **Cooking it** counts most when it's recent and repeated. The effect halves every 90 days, but never drops below a quarter, so an old favorite still counts for something.
- **Rating it** pushes the weight up or down. A recipe you cooked and then rated below three stars counts against similar ones, because cooking something once isn't a vote for it.
- **Liking, planning or adding it** all count in its favor.
- **"Not interested"** is a negative weight.

Those weights add up across each recipe's cuisine, ingredients and tags. The result is a picture like "Italian and Indian, often chickpeas, usually vegetarian".

### Step 2: compare it with every shared recipe

Each shared recipe is compared with that profile using cosine similarity, which measures how closely two lists of weights point the same way. Two details matter here:

- **Rare ingredients say more than common ones.** Two recipes sharing miso tells you something. Two recipes sharing garlic doesn't. Ingredients are weighted by how unusual they are across recipes, the same idea search engines use for words.
- **Staples are ignored.** Everyone has salt and oil.

### Step 3: blend in the pantry

Taste is only part of the answer to "what should I cook?", so the final score is a mix:

| Part | Weight |
| --- | --- |
| How well it matches your taste | 50% |
| How much of it is in your pantry | 30% |
| How recently it was shared | 10% |
| How many likes it has | 10% |

If there's no cooking history yet, or the pantry is empty, that part drops out and the others share its weight. A new user still gets a sensible feed on day one.

Last, a small penalty for repeating the same cuisine or cook helps keep the feed from being five curries in a row.

## Why I like the simple version

**It can explain itself.** "Because you like vegetarian recipes and recipes with potatoes" isn't a caption written afterwards. It names the parts of the score that contributed most.

**It's never out of date.** Nothing is trained or stored. The profile is worked out from your current data on each request, so the meal you logged tonight affects the next page you load.

**It's easy to test.** The ranking is a set of pure functions with no database, so a test can say "this person cooks Thai food and has coconut milk" and check what comes first.

**It costs nothing to run,** and nobody's cooking habits leave the server.

## Sharing without oversharing

A social feature in an app that's private by default needs clear lines:

- Only recipes explicitly marked as shared can appear.
- Like counts are public, but who liked what isn't.
- Ratings and notes stay private, even on a shared recipe.
- Unsharing a recipe takes it out of the feed. It also stops counting toward other people's taste profiles, because its details are private again.

There are no comments or followers, at least for now. This is for a small group of people swapping dinner ideas, and it doesn't need them yet.

## Keeping the demo honest

The [demo](https://fooderalreserve.com/demo/) runs entirely in the browser, with a TypeScript copy of the server's logic. That means the ranking exists twice, once in Python and once in TypeScript, and two copies of anything drift apart. To check them, both versions ranked the same 300 randomly generated cases, and the order and the reasons matched every time.

## What I learned

- **Start with the signals, not the model.** Cooking history, ratings, meal plans and the pantry were already in the database for other reasons. Most of the work was deciding what each one should mean.
- **Negative signals need care.** Counting every cooked recipe as a like would have been simpler, and would have recommended more of the meals people regretted.
- **Explanations are a feature.** Showing the reason makes a good suggestion more convincing, and a bad one easier to correct with "Not interested".

## What's next

The weights are starting guesses. The next step is to see whether they hold up once friends and family are sharing and cooking, and adjust from there.
