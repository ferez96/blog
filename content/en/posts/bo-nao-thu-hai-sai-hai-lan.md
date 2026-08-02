---
title: "I Built My Second Brain Wrong Twice"
date: 2026-08-01
draft: false
series: "Relearning the trade"
description: "The first time I turned it into a database. The second time I switched tools and made the exact same mistake. The third time it finally started giving something back."
---

Back when I was between jobs with far too much time on my hands, I was flirting with every company in sight. Not much filtering involved. Anyone posting a decent-looking salary got a message from me within the hour.

Which meant that before long I couldn't remember which companies I'd even applied to. A recruiter would reach out and I'd go completely blank, then tear through my laptop hunting for the job description, just to work out what we were about to talk about. Job hunting turned into a tangled mess. Not quite a nightmare. But I was officially lost in it with no way out.

Underneath that sat a different question, one that had been around a lot longer. AI is moving too fast for me to slow it down, so my question was never how to avoid being replaced. It was how to adapt, [which is exactly where I left off last time](/posts/21st-centurys-steam-turbine/).

So I did what engineers do when their life gets messy. I went off to reinvent the wheel.

***

In April I opened a repo called [career-path-2026](https://github.com/ferez96/career-path-2026). The first commit ran to 18 files and 567 lines, tidily labeled "chore: initial project structure & main flows." Markdown as code, no vault yet, none of that. It came with a `CURSOR.md` operating guide running 208 lines.

Two hundred and eight lines of operating instructions, to manage the job search of exactly one person. Me.

It did work. Every application had its own stage, a count of days gone quiet, and it surfaced the overdue ones I'd completely forgotten. From blanking every time a recruiter called, I became someone who knew exactly which application was stuck where, and for how long. As a tracker it did its job, and I still use it.

Then the wheel started growing. By version 0.2.0 I had stuffed a web server into it, a layer for calling an LLM, and a whole system for tracking token spend. Somewhere in there I'd started thinking this could be a SaaS for job seekers. Put plainly: I started out unable to remember where I'd sent my CV, and ended up writing a token cost monitor. On the twelfth of May I deleted it. The pipeline model had taken rough shape by then, so that stayed. The startup idea turned to dust.

But the weeks poured into that stillborn SaaS were not the expensive part. The expensive part was somewhere else, and I couldn't see it at the time. To write anything down, I had to remember which schema it belonged to, which file, which column. And the loose half-thoughts, the "this company asked a really strange interview question" kind, had nowhere to go, because I'd never designed a place for them. So I didn't write them down. And whatever doesn't get written down is gone.

That was mistake number one. I built a database and called it a note-taking system.

***

I started Obsidian more or less the same week as that repo, so three and a half months ago now. It also began as a copied-over PARA structure, nothing more.

It got more valuable by the day, not because I optimized it, but because I moved my actual daily work inside it. A forecast section for what's coming. A review section for looking back at what mattered. And a daily note, where I really work, linking out to everything I need. When I need something I click the link, drop into that space, and read. If I stumble onto something good, I go back to the home page and leave myself one line so I can find my way back later.

It runs the way my head already runs, which means it inherited the broken parts too. Ideas I wrote down rotted because I forgot to review them, not out of laziness, but because reviewing simply isn't fun. And if I dump everything into one focused space, I drown in things that have nothing to do with where I'm actually going.

Then I made the same mistake all over again, just with a different tool. I started optimizing the index, optimizing the query, tightening structure down to every fragment of information, exactly like I had with that CSV. But Obsidian isn't a database, and forcing it to behave like one costs you time and motivation, the exact two things every dead vault died of. That was mistake number two, and it's funnier than the first. I changed tools to fix a habit, then carried the habit straight over to the new tool.

This time I caught it sooner. The rule I settled on: keep stable structure only at the top three levels, only for what genuinely matters, and let everything below that drift.

***

Starting the new job changed the problem entirely. I needed to understand the business processes and onboard as fast as possible, [I wrote about those first three days already](/posts/nguoi-moi-nhat-phong/). There's no shortage of open-source knowledge explorers out there, plug them in and go. I didn't use any of them, and five days into the job I committed to building my own.

Not because they're slow. Even if I onboarded quickly with an open-source solution, I'd still be learning two things at once: the tool, and the company's actual body of knowledge. And the moment an answer came back wrong, and one always does eventually, I'd have no basis for telling whether the fault was in the tool or in the documents. The scariest thing to me isn't AI answering wrong. It's AI answering wrong with total confidence while I have no way to catch it.

Here's what that looks like in practice. I once needed the salary calculation formula for employees. Traditional route: ask a colleague. He did know it, but nobody holds all of that in their head, so he kept talking while jumping from one document to the next, looking for something solid to cite. Thirty minutes of two people's time, still not done.

I went back to my machine and asked the agent wired into the knowledge base. Five, maybe ten minutes later I had what I needed, and more than I'd asked for. Not just the formula, but where it stood in development, what had shipped, what was still only planned, with links to each one. The links were the most valuable part. They gave me a path to check it myself, the exact thing I'd walked away from open-source to keep.

***

Don't read that as a happy ending, though, and especially don't read it as a system that's settled. The knowledge base half is four weeks old. It's only as good as the documents you feed it, and stale documents mean the agent repeats stale answers in the same confident voice it uses when it's right. Obsidian doesn't stay alive on its own either. Three and a half months in, I still skip reviews, and hastily written lines still rot.

That hand-cranked part is what I'm working on now. For the last few weeks I've been moving my configuration and my working habits into a dotfiles repo, so that anything repeatable gets repeated by the machine instead of remembered by me. It isn't finished, and I don't know yet where it stops.

Which makes three wheels: the job pipeline, the vault, the knowledge base. Bolt them together and you get a cyclo, the three-wheeled pedicab you still see all over Saigon. Not the vehicle anyone sketches when they talk about AI, but it runs, and it carries me.

What I kept after three rounds of carving isn't a system. It's a rule: **I don't trust anything I can't open up and look inside.**
