---
title: "How Is the Software Industry Adopting AI?"
date: 2026-12-14T14:51:42+07:00
draft: false
---
Last weekend I got a few friends from the industry on Zoom for a casual chat about AI. Everyone works somewhere different, so I asked just one question, where AI sits in each person's work right now, and let the conversation run. I was surprised by how engaging it turned out to be, and I got to hear a lot of different views from people standing in very different spots in the industry. This is my summary of what I still remember from that evening.

## AI has become more trustworthy, and keeps getting there

Back when tab-completion tools first showed up, plenty of strong coders looked at them and smirked. Coding agents have been around since 2025, but it wasn't until around late December 2025 that the models started doing what you actually meant. Before that they left so many bugs behind that anyone who took their work seriously got annoyed.

A younger friend at a Vietnamese corporation, a former competitive programmer who never trusted AI much, said tab completion made him maybe 10-20% faster. Since he switched to letting an agent do the work, features that used to be planned for three months get done in one or two sprints. He said it plainly: when it comes to writing code, he doesn't stand a chance against the models anymore.

There is research on how fast AI is maturing too, in [METR's November 2026 report](https://metr.org/blog/2026-11-20-q4-2026-capability-update). They measure the length of tasks a model can finish on its own and find it doubling roughly every 3.6 months. On their task suite, the strongest models now complete tasks up to 27 hours long, though METR itself admits this is getting harder and harder to measure.

Still, not everyone in the room saw that much help from AI. A friend who works on anti-fraud at an e-commerce platform said that on systems processing extremely large data, AI still gets too much wrong, and the team doesn't dare hand everything over to it.

## Adoption is uneven

According to the same friend, the hard part at a big company is that AI isn't allowed to read the code. Their system calls about twenty other systems, many of those calls exist for reasons that go back five or ten years, and each team keeps its code to itself. Every team has its own AI and it can't see into another team's, so someone still has to go ask around and connect the pieces.

At first the company wanted AI to handle operations cases directly. After a while they found it expensive and not very effective. Now they have turned to using AI to write rules, about a thousand of them, because anyone can read a rule, and when a new problem shows up you just add one more.

Small teams have it much easier. An older friend who leads a gamification team said that in the last two months the team has produced a pile of small tools, from ordering lunch to booking meeting rooms, all of which used to live in Google Sheets. Data questions from clients used to need a backend developer to write SQL. Now he has built an MCP server with a dictionary explaining each data table, and people with no technical background can chat their way to a dashboard.

My previous company went even further: people in operations and back office were given tools to build things themselves. Someone in HR took the toolset I built and got an actual product into production. I don't know how good it is. What I do know is that the tech side no longer knows what the other side is building or what data they need.

## Code review

A university lecturer in the group asked everyone: pushing ten thousand lines of code a day isn't hard anymore, so who can possibly review all of it?

I had also read a [study from a Carnegie Mellon and Stanford team](https://arxiv.org/abs/2607.01904) that followed a company with a goal of doubling the number of PRs per engineer. After almost a year, the share of PRs with a human review fell from 89% to 68%, the share that got a substantive comment fell from 39% to 21%, and each reviewer was carrying twice as many PRs as before. The authors are clear that this company was an unusually favorable setting for AI, so it can't be taken as the industry average. But the trend of reviewers being overloaded is plain to see.

Each person in the room is tackling this differently. The team of my friend in AI/data tried having Copilot do the review, but it wasn't reliable enough and they still needed people. So now they review the thing that produces the code, meaning the skills, agents and workflows, and only after checking those carefully do they trust the code that comes out. The e-commerce platform has almost stopped reviewing code and puts its effort into end-to-end tests that replay real user behavior, on the order of a million test cases, and my friend said building that test system is now harder than building features. My friend in infra said their company is building a system where a ticket goes in and a pull request comes out, and the engineers have moved to writing code for that system itself.

At this point my friend who works in incident management gave an important reminder: tests passing, or a demo that works when you click through it, doesn't mean the software is correct. Some input can still bring it down. Some systems matter so much that one small bug can have large consequences, not only in money but in human lives. In public safety services, for example, a mistake in the response system can lead to outcomes nobody anticipated.

## Estimates and responsibility

The lecturer also told us about a long-established company that comes to his university to teach Scrum and has now dropped the estimation step altogether. He compared it to an ACM contest: get 99% right and fail one test, and it is still a fail, and nobody knows when it will be fixed. I have lived this myself. At ten at night I would set an agent running so there would be something to read in the morning, sure that we could release the next day. In the morning I would open it and find the quality wasn't there, and the whole day went to redoing it.

My friend in AI/data still thinks estimates are necessary, because without a number you have nothing to tell the customer. What gets estimated now, though, is testing, documentation and review, and the coding part only adds a little on top. My friend in incident management sees it differently: to them, an estimate is also the time an engineer needs to understand the product deeply enough. AI can't take responsibility for anyone, so in their view a valuable engineer is one who can handle a production incident alone when no AI is around. You can't always SSH into a server, fire up Claude Code and let it rip.

Near the end, an interesting concept came up, "cognitive debt": an engineer ships something they don't fully understand. Earlier, my friend in AI/data had made a similar point about technical debt. AI creates debt, and people who have never heard of the concept don't know what they owe, and left long enough it becomes a time bomb. Personally I think this is an important point, one that engineers need to take seriously in how they work and in how professionally they treat that work.

## What should we teach students?

This part was the lecturer asking himself, and he said it hurts a bit to ask. Do we still need to teach programming techniques, data structures and computer networks? He brought up a popular line of argument: our predecessors coded on punch cards, then assembly, then high-level languages, and now that we are at natural language, nobody needs to learn the layers below. He doesn't entirely agree with that comparison. From C down to machine code, the compiler guarantees a correct translation. From natural language to code, nobody dares say for sure that it is correct. But he also admitted that some things really are no longer needed, and he doesn't yet know what to keep.

My friend in AI/data thinks the better question is how far to teach, and leans toward keeping the principles courses and cutting back on things like mobile or web programming. My friend in incident management added that talking with people who lack a foundation in programming language principles and in data structures and algorithms has been difficult, both in communicating and in explaining terminology.

How companies hire has changed somewhat too. My friend at the e-commerce platform interviewed about a hundred candidates last year and said they no longer grade whether the code is pretty or ugly. They give a system design problem. Anyone who just pastes the problem into AI and reads back the result fails, and if the AI says to use MySQL, they ask why MySQL here and not MongoDB. My friend in AI/data gives candidates five minutes to use AI to look into a hard question, then asks them to explain it back. Overall, using AI in interviews is no longer forbidden, but how well you use it is exactly what gets evaluated, more carefully and more seriously than before.

As for me, I can't yet see what standard an engineer will need to meet a few years from now. For now I only see that many things you used to have to know before you could do the work, you can now let AI research and read up on afterward, as long as you understand what you read and can argue back.
