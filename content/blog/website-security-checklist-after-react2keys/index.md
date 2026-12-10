---
title: "Is Your Website Maintained? The Security Checklist Every Business Owner Needs After React2Keys"
date: 2026-12-10
description: "Hackers stole 50,000+ passwords and keys from websites that skipped one update. Here are the 3 questions to ask your developer, a full maintenance checklist, and what to do if you think you were hit."
thumbnail: ./thumbnail.jpg
tags: [security, websites, business, maintenance]
draft: false
---

In November 2026, attackers stole **more than 50,000 passwords and keys** from websites that had skipped one security update. The fix had been out for almost a year. The sites that got hit simply never installed it.

If you own a business website, you probably can't tell if yours is one of them. This guide gives you the 3 questions from my reel, a full checklist to go through with your developer, and the steps to take if you think your site was affected.

## What happened, in plain words

- **The flaw.** In December 2025, a critical bug called **React2Shell** (CVE-2025-55182) was found in React Server Components, which powers many websites built with **Next.js**. It was rated 10 out of 10 for severity. React and Vercel released the fix on **3 December 2025**.
- **The attack.** Between **9 and 19 November 2026**, an automated campaign that researchers named **React2Keys** went looking for sites that still hadn't installed that fix. It watched public certificate logs every few minutes, so even a website launched that morning could be found the same day.
- **How it got in.** One web request. No password. That was enough to run code on the server.
- **What it took.** The keys stored on those servers: cloud accounts (AWS, Azure, Google Cloud), databases, payment platforms, AI services, domain registrars and crypto wallets.
- **The scale.** More than **50,000 credentials** from over **19,000 servers** linked to more than **400 organizations**, according to the security firm CloudSEK, which reported it on 30 November 2026.

### The part most people miss

**Installing the update now does not undo the damage.** The update closes the door. It doesn't cancel the keys that were already taken. A stolen database password or payment key keeps working until someone replaces it.

## The 3 questions to ask your developer

You don't need to understand the code. You need to know that someone is looking after it. Ask these three and listen to the answers.

### 1. When did our site last get a security update?

**A good answer:** an actual date, plus how they track updates. For example: "Last Tuesday. We check for security updates every week and install critical ones within 48 hours."

**Red flags:**

- "It was updated when we built it."
- "If it isn't broken, we don't touch it."
- Nobody knows, or the answer is a guess.

### 2. If a key leaked, could we replace every one of them today?

A "key" is any password or code your website uses to talk to another service: your database, payment provider, email sender, cloud hosting, AI tools.

**A good answer:** "Yes. We have a list of every key, where it's used, and how to replace it. We could rotate them all in an afternoon."

**Red flags:**

- Nobody has a list of which keys exist.
- Keys are written directly in the code, or shared in chats and emails.
- "We'd have to look into it."

### 3. Who is watching for security alerts like this one?

**A good answer:** a named person or service that gets security alerts for the tools your site is built with, and decides what to do within a set time.

**Red flags:**

- "We'd hear about it in the news."
- The developer who built the site has moved on and no one replaced them.

**If nobody can answer these, your website isn't maintained. It's just online.**

## The full website maintenance checklist

Use this as a working list with your developer or agency. Tick what's already true, and agree a plan for anything that isn't.

### Updates

- [ ] We know exactly what our site is built with (for example Next.js, WordPress, Shopify) and which version.
- [ ] Someone checks for security updates at least once a week.
- [ ] Critical security fixes are installed within 48 hours of release.
- [ ] Plugins, themes and packages we no longer use have been removed.
- [ ] We have a record of when each update was installed.

### Keys and passwords

- [ ] There's a written list of every key the site uses and what each one can access.
- [ ] Keys are stored in a secure place (environment settings or a secrets manager), never in the code itself.
- [ ] Each key only has the access it needs. A key that only reads data can't delete it.
- [ ] Spending limits or usage alerts are switched on for paid services (AI, cloud, SMS, email).
- [ ] Keys are replaced on a schedule, and immediately after any security incident or staff change.

### Watching

- [ ] Someone is subscribed to security alerts for our framework and hosting.
- [ ] We get notified if the site goes down or starts behaving strangely.
- [ ] Unusual logins, new admin users or new server access keys trigger an alert.
- [ ] Our cloud and AI bills are checked monthly for charges we don't recognise.

### Access

- [ ] We know who has admin access to the website, hosting, domain and code.
- [ ] Former staff and old freelancers have had their access removed.
- [ ] Two-factor authentication is on for hosting, domain registrar, code repository and email.
- [ ] The domain and hosting accounts are in the business's name, not a former developer's.

### Backups and recovery

- [ ] The site and database are backed up automatically.
- [ ] At least one backup is stored somewhere separate from the website server.
- [ ] We've tested restoring from a backup in the last 6 months.
- [ ] There's a short written plan for what to do if the site is hacked: who to call, and in what order.

## If you think your site was hit

If your website runs on Next.js or uses React Server Components and it wasn't updated before mid-November 2026, treat it as exposed until your developer confirms otherwise.

1. **Install the fix.** Update React and Next.js to a patched version. Your developer should follow the official Next.js and React security advisories.
2. **Replace every key the server could read.** That means cloud keys, database passwords, payment keys, AI keys, email service keys and GitHub tokens. Updating the code alone isn't enough.
3. **Check for unknown server access.** Look for SSH keys, admin users or scheduled tasks that nobody on your team added, and remove them.
4. **Check your bills and accounts.** Look for unexpected usage on cloud and AI accounts, new payment payouts, or domain settings you didn't change.
5. **Check your exposure.** CloudSEK has a free tool where you can check your domain or work email: [exposure.cloudsek.com/react2keys](https://exposure.cloudsek.com/react2keys).
6. **Write down what you found and what you changed,** with dates. It helps if you need to inform customers, your bank or a regulator.

## The rule to remember

A website isn't finished when it launches. It needs someone to keep it updated, keep its keys safe and keep watching. Updated, watched, keys replaced. That's what "maintained" means.

## Sources

- CloudSEK: [React2Keys: AI-powered React2Shell campaign steals 50,000+ credentials](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)
- BleepingComputer: [AI-powered React2Keys campaign steals secrets from 400 organizations](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)
- CSO Online: [React2Keys makes forgotten React2Shell exposure an expensive mistake](https://www.csoonline.com/article/4255116/react2keys-makes-forgotten-react2shell-exposure-an-expensive-mistake.html)
- Vercel: [Summary of CVE-2025-55182](https://vercel.com/changelog/summary-of-CVE-2025-55182)
- [react2shell.com](https://react2shell.com/), the original disclosure

*Not sure if your website is maintained? We can check it, update it and look after it for you. [Email us at hello@animux.dev](mailto:hello@animux.dev).*
