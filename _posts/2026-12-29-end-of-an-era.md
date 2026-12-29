---
layout: post
title: "End of an era, how coding went away"
image: /assets/img/end-of-an-era.png
tags: opinion ai programming agents work future 2026
---

*I've been trying to write this post for a while now, but I never quite seem to find the correct words. Or when I do get them, I seem to always go into a kind of pessimistic mode, and that's not the intent of what I'm trying to say. But there you go.*

We're living in, as they say, _"interesting times"_. So many things happened these last few years that it's hard to keep track of them, so I'll only stop at the memorable ones. What I want to say is already in the title though:

> **I believe we are witnessing the end of software coding as a profession.**

I think by now the vast majority of developers have made the switch to fully agentic coding. Whoever didn't, either did not get the chance (regulatory issues, things in the company) or still simply refuses to.

# In January 2025 I was still writing code

By hand, I mean. I already had Cursor back then, but it was mostly there for the boilerplate and the _"tab tab tab"_. When I [wrote about it](/2025-05-29-hey-dot-net-where-you-at) that May, I even had to point out in bold that **no, it's not writing all my code for me**. What I was asking from it was to _"just write those damn tests for me and let me enjoy the coding!"_

I entered 2026 still writing code, and January was the last month when I did that. On the 31st I created the repository for [Nostalgia](https://github.com/pavkam/nostalgia-es-1841-emulator), an emulator for the computer I had as a kid, and that one was mostly written by agents - with a ton of hand-holding and checking the hardware specs by me, and figuring out signals and why things broke, and then telling the agents to fix those.

# By February 2026 I wasn't writing any

From that point on, I don't think I touched even one line of code. I still did a lot of reviews, I still paid attention to the quality of the code, and I would still make sure that the architecture is correct.

The stock market also noticed what the agents can do. Anthropic released [eleven plugins for Claude](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound), and four days later [`$285 billion`](https://news.bloomberglaw.com/ip-law/anthropics-move-into-legal-is-sinking-data-services-stocks-3) got wiped off the software and financial stocks in a single day. Somebody called it the _"SaaSpocalypse"_.

And it's not only the coding, I think that software as a category of business is dead as well. In the past you would have an office suite as the main product, and other companies would create plugins for it. A plugin in itself is not a product, it's just a plugin, and that's pretty much how I see all software now. **Software in itself has no more value, the value comes from the service.** This is not a new thing of course, just think about Uber, Adobe or even Microsoft 365. But AI-driven development makes this the de facto rule.

At the end of February [Block cut 40% of its people](https://www.forbes.com/sites/boazsobrado/2026/02/26/jack-dorsey-just-fired-the-starting-gun-on-ai-layoffs/), citing AI, while profits were rising, and the stock jumped over 20% on the announcement. In a [post from February 2023](/2023-02-03-ai-and-future-rant), in a section called _"On a Positive Note"_, I argued that it makes no economic sense to replace all the workers, since those workers are your potential customers. Well, so much for that argument. Hey, I can't get them all right, can I?

# By the summer I was barely reviewing it

All that reviewing lasted, I guess, until the middle of the year. At that stage more and more of my work was delegated to agents. At my job we automated a lot of things, including the trivial pull request reviews. These days I only review the big changes, and even for those there are a lot of automated checks standing in front of me that catch the stupid things before I get to see them. My personal projects are only used by me, so I don't really care much about the specifics. The security guarantees are still a thing that I enforce and pay attention to, but generally speaking I don't get in the way of the agents anymore.

In that same 2023 post I wrote that there are no safe jobs in the _"white-collar"_ world, and that one aged fine. Where I was off is the pace. I expected the number of jobs to go down slowly (10 journalists, then 8 in three years, then 5) and wrote that _"these changes will take time"_. For me it took six months, from my last hand-written line to mostly not reviewing the code.

And all this time it was model after model, [Opus 4.7, Opus 4.8, Fable 5](https://platform.claude.com/docs/en/release-notes/overview), and that's only Claude. In 2023 I also [made a bet](/2023-04-19-work-with-ai-nonsense) that the next ChatGPT is going to be **much better**, not just a **bit better**. I'll take that one.

Humans take a very long time to re-orient. Productivity is now stuck within the structure of most organizations, the ones that have humans in them, so the winners will be the orgs that can move quickly and drop the ceremonies, the useless meetings and the processes that only exist because the bottleneck used to be writing software. It is not the bottleneck anymore.

> **I can whip up a solution quickly now, we can talk about it, iterate on it and move.**

As I am writing this article, I have in front of me 20+ agents working on 4 different projects that span across 4 machines, all communicating through a custom tool I call _"mesh"_ that builds on top of [Rex](https://www.superlogical.com/rex) (the terminal/multiplexer from Superlogical). **Things are just moving so quickly.**

Ironically, the amount of active work that I do increased by a lot. I tried all kinds of methods to optimize my attention, but there is still more stuff that needs it than I have to give. A lot of the devs I talked to are not enjoying the work any longer. The state of flow is gone, and driving many agents, reading text all day and making decisions is draining. In September I even had to ask myself [if I really built any of this](/2026-09-04-did-i-really-build-any-of-this), and my answer was that, at most, I feel like a glorified manager who spent several months telling agents what to build.

# By October I was burning tokens for fun

I was in the middle of rebuilding an old DOS beat-’em-up that I liked when I was a kid, and I ended up calling the post about it [Wasting time](/2026-12-23-wasting-time-bad-street-brawler-remade). Tokens are cheap for individuals, not for companies. On one `$200` subscription you can build a lot of stuff, and I have a Claude Ultra and an OpenAI one that I routinely combine. These things run day and night.

Now, you ask me, what the hell am I building with all these machines and all these agents? Well, not products for anybody else. Stuff for myself, all kinds of things: that game, [the emulator](/2026-08-11-agents-rebuilt-my-childhood-computer), a mobile app and a desktop one to talk to my own agents, because I was tired of using Discord for that. It's fun, and it does its job.

I don't make any illusions about building a business though. The value of software before AI came from its **scarcity**, and somehow this eludes a lot of developers. Only a few studios could make a nice beat-’em-up like that one, and it took them six months. These days every Joe Schmo can vibe one in two weeks, which basically means that all of these tokens are wasted. It makes for fun projects, but not much more than that.

I built tons of personal projects this year, and almost as easily I deleted most of them. I can't imagine [the load on GitHub](https://blog.github.com/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/) from all this code being pushed this year...

> **Software is not scarce any longer. Using agents to create the project you always wanted to have, but nobody else will ever use, is a waste of time.**

Surprisingly, while most devs made the switch to agents, they are still locked in the pre-AI era. Just look at the forest of harnesses out there, the terminal apps and all kinds of useless frameworks. People are creating 3D games nobody will play, programming languages nobody will use, and spending tokens on stuff that will go nowhere. I'd say 99% of everything that is being built right now is not going to be used by anybody. I wrote about [where all of this is going](/2026-12-28-the-cambrian-explosion) separately.

The companies sitting downstream from the token producers, the ones building on top of these models, are not doing great either. Claude started eating this secondary token market - they keep adding features directly into Claude, lately spreadsheets, whiteboards and meetings, and each one they add kills tens or hundreds of apps. I wrote about [the startup side of this](/2026-11-12-i-think-the-era-of-startups-is-over) as well, so I won't repeat myself.

# In December we're all pretending everything's okay

So here we are, end of 2026. In March I [called it the YOLO year](/2026-03-03-they-cant-wait-to-fire-you) - enjoy things as they are, because even if the models stop getting better, the agents are already enough for a massive disruption. I was telling people that this is going to be the year when most of them wake up, stop seeing AI as just a ChatGPT, some kind of search engine, and understand that there is something out there that can do work autonomously. To be honest, I expected things to be further along by now. I guess most people still have not gotten to that point, so we are a little bit late.

AI did finally start penetrating people's minds though. And not the _"it will kill us all"_ kind, but rather _"it will take my job"_, which is admittedly much better. [71% of Americans](https://www.pewresearch.org/short-reads/2026/08/18/young-adults-in-the-us-are-increasingly-wary-of-ai-concerned-it-will-take-jobs/) now expect fewer jobs because of it. (In March I also wrote that most people haven't even started using a chatbot. That one was not quite right, [about half of the adults in the US](https://www.pewresearch.org/short-reads/2026/12/18/what-we-learned-about-ai-in-2026/) were already using one.)

And then there's the IT world, where in the last months I have noticed a strange **cognitive dissonance**. It's borderline pathological if you ask me, and it's just so hard to ignore. A lot of people are building the next thing, whatever that thing is, and yet they are fully aware that what they are building is not worth building. If you follow the models and see the difference every three months, you know that by the time you're done, probably nobody will need it.

Take [Rex](https://www.superlogical.com/rex), for example. As I mentioned, I'm personally using it, and it's a product for people like me, who have inertia with the skills from the past. If it didn't exist, I would use a terminal with `tmux` and `ssh`, and that would have been that. But in order to set up a team and build something like this, you have to believe in it. And how do you do that when you see the push to move all the agents into the cloud, where you don't really need a terminal?

Or take [Omarchy](https://omarchy.org/), the Linux distribution (if I can call it that) from DHH, the creator of Ruby on Rails. You can see him [boasting](https://lexfridman.com/dhh-2-transcript/) how easy it is to make and that _"you should be able to vibe code your operating system"_, and I have the same question: is it worth doing? If I need one, I install any Linux distribution, I tell my agent what changes I need done, and that's it. And this is the same person that went on stage at Rails World in September and [told everybody](https://blog.pragmaticengineer.com/the-pulse-ror-creator-sparks-new-death-of-coding-by-hand-debate/) that _"writing code by hand is no longer an economically productive enterprise"_ for the vast majority of programmers. He even has agents moving his backend to Rust, so he is fully aware that all of this stuff is temporary. And yet he persists.

For a lot of the software companies it is kind of obvious that the nail in the coffin is here. I love JetBrains' IDEs and I had the subscription for many years, and then, a few months ago, the time came and I just did not renew. When was the last time I looked at the code? It's been a while, and whenever I need to, a free VS Code is fine. In October they were explaining [why we still need an IDE](https://blog.jetbrains.com/blog/2026/10/20/why-we-still-need-an-ide/), then they announced [a smaller team](https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/), and two weeks later [they wrote](https://blog.jetbrains.com/blog/2026/12/15/redefining-the-ide-intelligence-delivered-everywhere/) that _"the IDE, as most people think of it, is going away"_ and that they're working on an agentic one. Honestly, I think they should just take the money and close down. Maybe it's me being pessimistic, but it doesn't feel like there is too much space left in this field. The code is becoming something that is managed by AI, and even the programming languages don't matter anymore.

The investors are not any different. Anthropic just had [the largest IPO in history](https://www.aljazeera.com/economy/2026/11/19/anthropic-starts-trading-in-the-us-after-blockbuster-ipo), and all these people are pouring billions, trillions I guess by now, into a technology that is promising to remove jobs, destabilize the financial systems and basically destroy its own user base. So what are they investing in exactly? It makes little sense. I get it that they are investing in a humanless world, but did they really calculate the outcomes?

The leaders of these AI companies are always on podcasts and on TV, saying how AI is going to bring abundance, but they're all billionaires and some of them are reportedly [building bunkers](https://futurism.com/future-society/sam-altman-doomsday-compound-billionaire). So it's either they're lying or ... I don't know.

The governments are not better. I don't know what is being discussed behind closed doors, but it looks like they embrace AI and just brush off the part where it destabilizes their workforce and introduces a lot of societal problems.

Don't get me wrong, I understand that there are a lot of unknowns and people are hedging their bets on different outcomes. That's what I do as well. But it's still very curious to me that we are behaving like nothing is happening while we know that things are changing drastically. I can only assume that our brains have a low tolerance for a change this quick, and it takes a while to rearrange one's neurons.

# Coping mechanisms

There's always some new kind of _"engineering"_ that we have to learn. In 2023 it was prompt engineering, and I was [already saying](/2023-04-19-work-with-ai-nonsense) that there is no engineering involved. Then it was context engineering, then harness engineering, and since June we also have [loop engineering](https://arxiv.org/abs/2608.21884). Coding went away, but people are still clinging to these, and if you ask me, they're all **coping mechanisms**.

Anecdotally, I have been trimming my own agent setup in the last few months. I had custom handling of a lot of scenarios to deal with a variety of model-related issues, tools to make the agents behave the way that I needed, and instructions - so many instructions. I started culling all that down to bare essentials, leaving the skills and instructions as general as possible, and that improved the quality of my setup a great deal. And it's not something you do only once. Every three months we go into our skill files and our instruction files and we remove `30%` of them, `50%`, or even everything.

Microsoft recently did [an experiment](https://microsoft.github.io/FreeHand/) with a minimal harness that only had one single tool, `bash`, and a minimal amount of instructions. With the top models it did better than Claude Code, Codex and Gemini CLI in all 11 setups they tried, and it was `45%` cheaper on average. All those harnesses, with their complicated structures, were built for a world where the LLMs were not as good, so they needed to compensate. Guess what? The LLMs are better, we don't need to compensate anymore. It's one of the reasons I keep repeating the same message:

> **Harness engineering and context engineering are not real.**

As the models improve, all these hacks that we do will become more and more irrelevant. So cut down the hand-holding, the newer models are much better at handling CLIs and context. Check whether you really need all those skills, the post-training already includes a lot of those instructions. And **stop wasting time** trying to build intricate systems - the more you stuff in, the less capable the models get. Your skills and configuration are not special, there's no skill in that and it won't matter.

At some point you just have to stop coping and reach acceptance.

# Acceptance

If I can give one piece of advice to everybody, it's to go through the [stages of grief](https://en.wikipedia.org/wiki/Five_stages_of_grief).

> **It is time to proclaim the death of "Software Coding".**

Whatever we have now is not that. It's another job, similar in what the expected outcomes are, but certainly not coding any longer. I don't know if we have a good name for it. I jokingly refer to it as _"software director"_ (as in movies). Or you can just go with the _"meat proxy"_ - all of them work.

The skills you have built for so many years, all the time spent in endless meetings about what kind of unit tests one has to write, all those product conversations about buttons - all of that is becoming less relevant. What remains is your ability to understand complex systems, to make decisions and guide things along. **But you have to let go of the previous career.**

My own identity was tied to coding, I've been doing this as a hobby since I was 7 or 8 years old, long before it became my job.

A lot of the people I see are stuck in either denial or bargaining. The first ones say _"no, this is all AI slop, it's all bullshit, none of this really works"_. The other ones are negotiating with the universe: _"but I will still be useful because AI can't do this"_ or _"companies will still need people that have taste"_. They are still trying to carve a small pocket for themselves. I've also heard _"I don't have any debts and I have money saved, so I don't care, I can take a break"_. It's all reactions to the same underlying anxiety of what's to come. And I think everybody should sit down, reflect on this and suffer through it, because it's not worth carrying it around for another year.

# Honest conversations

Them times are changing and people should start having honest conversations. Staying on LinkedIn pretending that nothing's changed, or hand-waving the concerns of your employees from a senior position, is not doing any favor to anybody. If somebody senior to me would just hand-wave this, I would only have reason to doubt them. Either they are completely out of the loop, which is bad, or they're lying, which is also bad. So if you are one of these people, gather your inner strength, talk to your employees properly and address the reality of this industry.

And everybody should have that conversation at the beginning of next year: what condition is the company in, and what can we all do together to keep it viable? People always bring the same point to me, that there's a lot of processes in their company and it takes a long time to steer the ship. I'm not saying this is not true. But the whole company might be in trouble if it's not able to move quicker, unless it has some sort of regulatory moat or it's deep into enterprise contracts. So try to look up from your own work, and if the entire company is not reorienting itself quick enough, try to help.

> **You cannot sit on the chair until five and then simply check out anymore. Those were the good times.**

# The doom industry

While what I say sounds pretty gloomy and doomy, I believe that's pretty much how things are at the moment. I'm not going to go into the classical [P(doom)](https://en.wikipedia.org/wiki/P(doom)) scenario though, where AI kills everybody and we get terminators and so on. I don't really subscribe to this nonsense. Big changes are coming without needing the doom scenario.

> **_"Hope for the best, prepare for the worst"_, that's my motto right now.**

But doom sells, so there's a whole cottage industry of people trying to scare everybody, and it's everywhere you look. _"Oh, you're cooked. You're doomed. Oh my God, you're not going to have a job next year."_ It can be overwhelming. What I recommend is to just turn it off. Get off Twitter. **Seriously, do not go to Twitter.**

And don't buy anything from these people either:

> **Anybody trying to sell you a solution to your possible unemployment next year is full of shit.**

They don't offer any real solutions, they're just trying to capitalize on people's fears. _"You're not using twenty agents to do your work, you're gonna be left behind. You don't know how to prompt, you're gonna be left behind. You don't know how to use Claude Code, you're gonna be left behind."_ Yeah, yeah, yeah. I've heard this a million times already. And then a better model comes out that understands even more, so who cares about the skills we accumulated last year in talking to these AIs? None of that stuff is valuable. In [April 2023](/2023-04-19-work-with-ai-nonsense) I wrote that _"people using AI will replace people not using AI"_ is just forced optimism, and that these _"new skills"_ that are being sold to you are just **red herrings**. I'll take those as well.

And if we are going to be left behind, it's going to be a lot of people, all at once. As gloomy as it sounds, I think that's the more positive note. It's not going to be only you, or me, or your friend, so we're gonna have to deal with this in a different way.

# And then there's 2027

So what's next? **I don't know.**

I know one thing though: agents can automate a lot of this work, but they still need concrete product direction. Whatever you're building has to be worth building, and that's not something you can automate yet. They also still make a lot of mistakes, they still cut corners and you have to go and polish things. I assume that by the summer this will be pretty much a solved problem, but then again, I've been wrong before, so don't take my word for it.

As for the models, we're either going to see some hard advances or it's going to be a slow trickle. If it's a slow trickle, it means that we are approaching the end of the S-curve, and the current architecture is not the one that will drive things forward. If we see notable advances, then all bets are off.

It might be a tough year. The future seems even more uncertain for a big swathe of people and we should all be aware of this and be empathetic. Lately, I've seen people throw the [_"luddite"_](https://en.wikipedia.org/wiki/Luddite) term at anybody with valid concerns. My New Year's resolution is that they start earning some EQ points.

> **2027, it seems, will be another one of those _"interesting times"_ kind of year.**

Anyway, what do I know, I just keep rambling over here. See you in 2027!

**Cheerios!**
