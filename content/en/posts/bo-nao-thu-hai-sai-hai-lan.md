---
title: "I Built My Second Brain Wrong Twice"
date: 2026-08-01
draft: false
description: "The first time I turned it into a database. The second time I switched tools and made the exact same mistake. The third time it finally started giving something back."
---

Back when I was unemployed and had time to burn, I was shooting my shot at a lot of companies. Not much filtering involved. If someone posted a decent-looking salary, I'd slide into their inbox and start chatting. Which meant that pretty soon I couldn't remember which companies I'd even applied to. When an HR or TA person reached out, I'd draw a complete blank and have to tear through my machine looking for the JD, just to figure out what job we were about to discuss. Job hunting turned into a tangled mess. Not quite a nightmare, but I was officially lost in it with no way out.

Running underneath that was a different question, one that had been around a lot longer. AI is moving too fast for me to slow it down, so my question was never how to avoid being replaced, it was how to adapt, [which is exactly where I left off last time](/posts/21st-centurys-steam-turbine/). And adapting, for me, points somewhere specific: I want to work remote, for markets outside Vietnam. Nobody out there is paying me to type fast. So learning to use AI properly isn't a hobby, it's a prerequisite.

So I did what engineers do when their life gets messy: I went off to reinvent the wheel.

***

In April I opened a repo called [career-path-2026](https://github.com/ferez96/career-path-2026). The [first commit](https://github.com/ferez96/career-path-2026/commit/2ca4284e60fd6dc7e04718d9d50302ce493980c1) was 18 files and 567 lines, tidily labeled "chore: initial project structure & main flows." Markdown-as-code, no vault yet, none of that. The pipeline lived in a CSV file as the single source of truth, one markdown file per ISO week, YAML templates for profiles and reports, plus a `CURSOR.md` operating guide running 208 lines. Two hundred and eight lines of operating instructions, to manage the job search of exactly one person, me.

It did work. Every application had its own stage, a count of days gone quiet, and it surfaced the overdue ones I'd completely forgotten. From blanking every time HR called, I became someone who knew exactly which one was stuck where, and for how long. That part had real value, I won't deny it.

Then the wheel started growing. In version 0.2.0 I stuffed in a Flask server with an internal UI, a `POST /api/llm/chat` endpoint, an OpenAI adapter, telemetry backed by SQLite, plus two config files for token pricing and token budgets. Somewhere in there I'd started thinking this could be a SaaS for job seekers. Put plainly: I started out unable to remember where I'd sent my CV, and ended up writing a token cost monitoring system.

Commit 0.2.0 is dated April 28. That's the same day I [published the steam engine post](/posts/21st-centurys-steam-turbine/), the one about AI decoupling production capacity from human labor hours. Wrote up the big picture, then turned around and wired an OpenAI adapter into a repo that managed the job search of exactly one person.

On June 9, version 1.0.0, I deleted all of it. `apps/`, `adapters/`, both of those config files. The pipeline model had more or less taken shape, so that stayed. The startup idea evolved into dust.

But the weeks poured into that stillborn SaaS weren't the expensive part. The expensive part was somewhere else, and I couldn't see it at the time. To write anything down, I had to remember which schema it belonged to, which file, which column. And the loose half-thoughts, the "this company asked a really strange interview question" kind, had nowhere to go, because I'd never designed a place for them. So I didn't write them down. And whatever doesn't get written down is gone.

That was mistake number one: I built a database and called it a note-taking system.

***

I started Obsidian more or less the same week as that repo, so three and a half months ago now. It also began as a copied-over PARA structure, nothing more. It got more valuable by the day, not because I optimized it, but because I moved my actual daily work inside it: a forecast section for what's coming, a review section for looking back at what mattered, and a daily note, where I really work, linking out to everything I need. When I need something, I click the link, drop into that space, read. If I stumble onto something good, I go back to the home page and leave myself one line so I can find my way back later.

That's more or less how a brain runs day to day: forecast, review, focus, wander, remember. And because it mirrors a brain, it inherited the broken parts too. Ideas I wrote down rotted because I forgot to review them, not out of laziness, but because reviewing simply isn't fun. And if I dump everything into one focused space, I drown in things that have nothing to do with the direction I'm actually heading.

Then I made the same mistake all over again, just with a different tool. I started optimizing the index, optimizing the query, tightening structure down to every fragment of information, exactly like I had with that CSV. But Obsidian isn't a database, and forcing it to behave like one costs you time and motivation, the exact two things every dead vault died of.

This time I caught it sooner. The rule I settled on: keep stable structure only at the top three levels, only for what genuinely matters, and let everything below that drift. And the drifting part, it turns out, AI manages better than I do.

***

Starting the new job changed the problem entirely. I needed to understand the business processes and onboard as fast as possible, [I wrote about those first three days already](/posts/nguoi-moi-nhat-phong/). There's no shortage of open-source knowledge explorers out there, plug them in and go. I didn't use any of them, and five days into the job I committed to building my own.

The first reason isn't that they're slow. Even if I onboarded quickly with an open-source solution, I'd still be learning two things at once: the tool, and the company's actual body of knowledge. And the moment an answer came back wrong, and one always does eventually, I'd have no basis for telling whether the fault was in the tool or in the documents. The scariest thing to me isn't AI answering wrong. It's AI answering wrong with total confidence while I have no way to catch it.

The second reason is harder-edged: internal company documents don't leave my machine for some third party's service. That one isn't new either. Back in April, the README of `career-path-2026` already said career data stays local, no cloud sync. All that changed is what the data is. Nobody has handed me that rule, it's one I set for myself, and setting it before someone asks is a lot cheaper than explaining it afterward.

So the way it runs is fairly crude. Documents get snapshotted one-way into the vault, mirror-style. Not symlinked, because OneDrive on macOS refuses to sync symlinks, I tried. The vault side only reads, it doesn't go investigating on its own. If I want something to flow back the other way, I drop it in the Inbox by hand. Sounds manual, and it is manual. But every joint in it is a joint I can see, so when something comes back wrong I know which one to open first.

At some point I realized these two things don't do the same job, and that's precisely why they fit together. Obsidian holds the memory, the stories, everything I know across my life, work and not-work alike. The knowledge base is narrow: it only knows this company and this job, but it knows them deeply. Neither one outranks the other. Obsidian is the main brain, the knowledge base is a tool bolted on for exactly one area.

Concretely. I once needed the salary calculation formula for employees. Traditional route: ask a colleague. He did know it, but people can't hold all of it in their head, so he kept talking while jumping from one document to the next to find something solid to cite. Thirty minutes of two people's time, still not done.

I went back to my machine and asked the agent wired into the knowledge base. Five, maybe ten minutes later I had what I needed, and more than I'd asked for: not just the formula, but the state of its development, what had shipped, what was still only planned, with links to each one. The links were the most valuable part. They gave me a path to verify it myself, the exact thing I'd walked away from open-source to keep.

***

But don't read that as a happy ending, and especially don't read it as a system that's settled. The knowledge base half is four weeks old. It's only as good as the documents you feed it: stale docs mean the agent repeats stale answers, in the same confident voice it uses when it's right. Obsidian doesn't stay alive on its own either. Three and a half months in, I still skip reviews, and hastily written lines still rot. What I changed isn't that nothing rots. It's that rot now happens inside a rhythm I can force myself back into. This system doesn't run in my place. It just costs less upkeep than not having it cost me.

That 208-line `CURSOR.md` is still in the repo, long after I dropped Cursor. It took me two months with it to work out that it leans toward coding, and what I needed wasn't code. Then I moved to Claude Code. I left the file where it was, as a reminder.

I wrote this for both camps. If you're still skeptical: AI does create real value, but that value comes from the system you build around it, not from the tool itself. If you're deep in the hype: that value doesn't arrive fast, and it took me two wrong turns to find it at all.

By my count I've now made three wheels: the job pipeline, the vault, the knowledge base. Bolt them together and you get a xích lô, a cyclo. Not the vehicle people sketch whenever they talk about AI, but it runs, and it carries me. What doesn't change is this: **understand your own problem first, then go find the tool.** Do it the other way around and no amount of tooling fixes anything, you just end up with the same tangled mess, more expensively.
