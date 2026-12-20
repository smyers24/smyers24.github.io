---
title: "Fooderal Reserve goes live: from my PC to the public internet"
categories: projects
permalink: /blog/fooderal-reserve-goes-live/
tags: [AWS, Security, PostgreSQL, Docker, AI-assisted development]
summary: What it took to move a household recipe app off my PC and onto AWS for about $11 a month, and the security work that came first.
image: /assets/projects/fooderal-reserve/og.jpg
---

When I [wrote about building Fooderal Reserve]({{ '/blog/building-fooderal-reserve/' | relative_url }}) eleven days ago, it ran on my PC, and I ended with a list of things I'd deliberately put off: deployment to AWS, backups and CI. Then I wanted family and friends to be able to use it too, so most of that list got done. Fooderal Reserve is now live at **[fooderalreserve.com](https://fooderalreserve.com)**, with a **[demo you can try](https://fooderalreserve.com/demo/)** without an account.

This post covers what changed between "works on my machine" and "safe to put on the internet", and why I did the security work before the server existed rather than after.

## Security first, then the server

The first version assumed a trusted home network. The moment it has a public address, every sign-in form gets guessed at and every URL gets probed by bots within hours. So before launching anything I asked for the app to be hardened, and then for a separate review of that work.

### Hardening

- **Lockout.** Three wrong passwords in a row lock that account for 24 hours, but only *from that address*. A stranger guessing at my username locks themselves out, not me. Unknown usernames lock the same way, so sign-in doesn't reveal which accounts exist.
- **Invite-only sign-up.** Self sign-up is off by default. When it's on, it needs an invite code, and wrong codes lock out the same way wrong passwords do.
- **Rate limits** in nginx on sign-in, imports, uploads and the rest of the API, plus request size caps.
- **HTTPS everywhere** through Caddy, which gets and renews the certificate on its own.
- **Signing out everywhere** when a password changes, and longer minimum passwords.
- **No default passwords.** The first admin gets a password from the environment or a random one printed once.

### The review

Then a fresh pass read the hardened code the way an attacker would. It found no way to read another user's recipes, which was the thing I worried about most, but it did find real problems:

- **Resource exhaustion.** Recipe import fetches and parses outside web pages, and photo upload decodes images. A handful of large or slow requests could tie up the whole server. Both now have a fixed number of slots, a hard time limit and a size cap, and extra requests get a polite "try again" instead of piling up.
- **Lockout keyed too narrowly.** The first lockout was per account, which let anyone lock *me* out by typing my username. It became per account *and* address.
- **Outdated dependencies** with published vulnerabilities, upgraded.

A second review right before launch looked at the whole thing as a service other people would rely on. It added per-account storage limits, a disk-space floor for photo uploads, crash and not-found pages, a `noindex` so search engines stay out, and alert emails. It also listed what's still missing (a privacy page, account export and delete, CI), which I'm treating as the honest to-do list rather than pretending it's done.

## Running it on AWS for about $11 a month

This is a small app for a few households, so the goal was **as cheap as possible without losing data**.

- **One EC2 `t4g.micro`** (ARM) running the same Docker Compose setup I use locally: Caddy in front, nginx serving the React build, the FastAPI app and PostgreSQL. Running the same containers in both places means what I test at home is what runs in production.
- **PostgreSQL on the instance, not RDS.** RDS would roughly double the bill. Instead the database lives on an encrypted EBS volume that survives the instance being replaced, with daily snapshots.
- **Nightly backups to S3.** A backup container dumps the database and photos each night, and a timer on the host copies them to S3 using the instance's IAM role, so there are no AWS keys on the server. The role can only upload, not read or delete, so a compromised server can't wipe its own backups. I've restored from one on the server to make sure they actually work.
- **Secrets in Systems Manager Parameter Store,** pulled when the server boots, instead of in a file I'd have to copy around.
- **No SSH.** Port 22 isn't open at all. I reach the server through AWS Systems Manager Session Manager, so the only open ports are 80 and 443.
- **A launch template** describes the whole server, so replacing it is a single command rather than an afternoon of setup.

Most of the cost is the instance and its disk. A surprising share, about a third, is AWS's charge for a public IPv4 address.

## Knowing what's happening

Once other people have accounts, I want to know who signed up and whether anyone is trying to get in.

<figure>
  <img src="{{ '/assets/projects/fooderal-reserve/activity.webp' | relative_url }}" width="1280" height="800" loading="lazy" decoding="async" alt="The admin Activity page: counts of sign-ups, sign-ins, wrong passwords and lockouts, a 'Worth a look' list of suspicious addresses, new accounts, and a filterable table of events.">
  <figcaption>The Activity page, shown here with sample data.</figcaption>
</figure>

- **An activity log** records sign-ups, sign-ins, wrong passwords, lockouts, shares and admin actions, with the address and browser each came from. The admin page summarizes it and calls out addresses worth a look, such as one trying several usernames. It never stores passwords, tokens or invite codes, and entries age out after six months.
- **A daily security check** on the server reads that log and the web server's request log and emails me when something stands out: password guessing, lockouts, a new account, an admin change, or a scanner working unusually hard. The constant background noise every public site gets, like bots asking for `/wp-login.php`, is counted but doesn't email me unless one of those requests gets something other than "not found" back. Once a week it sends a short "all quiet" note so I know it's still running.
- **A health check** every 15 minutes emails me if the disk is filling up, a container is down, the site stops answering over HTTPS, the certificate isn't renewing, or last night's backup didn't make it to S3.

## Forgot-password emails

With other people using it, "ask Scott to reset it" stops being a plan. Accounts can now have an optional email address, and the sign-in page has a forgot-password link. The details matter more than the feature:

- The answer is the same whether or not an account matched, so it can't be used to find accounts.
- The reset link is single-use, expires in an hour, and keeps its token after the `#` so it never lands in a server log. Only a hash of it is stored.
- Using it signs out every device and sends a "your password was changed" notice.
- Changing your email needs your current password, so someone with a stolen session can't redirect reset links.

Email goes out through **Amazon SES** over SMTP with a send-only user, and the domain is signed with DKIM. I used SMTP rather than the AWS SDK on purpose: the containers can't reach the instance's AWS role at all, which keeps a bug in the recipe importer from ever turning into stolen AWS credentials. New SES accounts start in a sandbox that can only send to verified addresses, and I'm still waiting on AWS to lift that.

## A demo anyone can try

The repository is private, so I wanted a way to show the app without handing out accounts. The demo is the real front end with a small in-browser version of the API, written in TypeScript, standing in for the server. It comes with sample recipes and users, saves changes only in your browser, and has a reset button. It's served at **[fooderalreserve.com/demo/](https://fooderalreserve.com/demo/)**, and the sign-in page has a "Try the demo" link.

The tricky part is keeping the two in step: every rule the Python backend applies (unit conversion, shopping-list totals, nutrition, pantry suggestions) has a TypeScript twin, and I checked they give the same answers on the same data.

## Other changes along the way

- **The meal plan grew up.** It now has breakfast, lunch and dinner for each day, leftovers and nights out, and a table view with drag and drop.
- **A README with screenshots** that are generated from sample data, so they can be retaken after any change.

## By the numbers

- **21 pull requests** to the app in total, 14 of them since the first post.
- Over **450 automated tests** across pytest and Vitest.
- **16 database migrations.**
- About **$11 a month** to run, every day of the month.

## What I learned

- **Do the security work before launch, then review it separately.** The hardening pass and the review found different things. The review's best catch, that my own lockout could be used against me, came from asking "how would someone abuse this?" instead of "does this work?"
- **Cheap and durable aren't opposites.** One small instance is fine when the data lives on its own volume, snapshots run daily and backups leave the machine every night. The part I nearly skipped, actually restoring one, is the part that makes the rest worth having.
- **Fewer ways in is the best security feature.** No SSH, no AWS keys on the server, and containers that can't reach the instance role removed whole categories of problems instead of defending against them.
- **Watching matters as much as locking.** The lockout stops guessing, but the daily email is what tells me it happened.

## What's next

CI is still on the list, along with a privacy page, account export and delete, and shorter sign-in sessions.
