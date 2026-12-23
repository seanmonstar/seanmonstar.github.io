---
layout: post
title: "The Rising Cost of Securing hyper"
date: '2026-12-22T11:39:00'
tags:
- hyper
- rust
- security
- open-source
- llms
- bestof
---
Security reports are up, up, up. I've been watching it happen to the world. This past quarter, I got to feel it with [hyper][]. I'm no longer missing out.

## Who said you could take a vacation?

In October, I took a serious vacation. First time visiting Asia. Amaze amaze amaze! I think it was the first break since before the pandemic?

Definitely the first time I chose not to bring my laptop. I didn't want to work, there was too much to see and do. And just decompress.

But, just a little nervous, I decided to go ahead and buy a cheap bluetooth keyboard. I figured, if I really, super duper needed to, I could SSH from my phone and ship emergency patches.

Anyways.

I got 8 security reports during that time. In my inbox, they get big red scary labels. Exactly not the interrupts I was looking for with each hop onto the Yamanote line.

The rate has only gone up from there.

## Reports go brrt

Even just throughout 2026, there was an increased regular flow of security reports to hyper. Historically, we received under 10 spread throughout a year. By March, we had already received more reports than any other year. A noticeable change, but still on the lower side compared to some other projects.

Something seemed to happen in October. The number picked up suddenly. It tried to ruin my vacation. And kept right on.

November had more than 1 report per day. 12 were reported in one single day. December is following the same trend. [No let up in sight](https://masto.ai/@seanmonstar/117786504416357562). This consumed my entire quarter.

 Of the 86 filed this year (so far, there's still two weeks to go), 1 became an advisory, 29 were bug fixes, and the rest were closed as incorrect.
 
Did it make things better? Maybe. How much did it cost? Yes.

The quality of any given report has gone down, so the cost of dealing with one as a maintainer has increased. Multiplied by more and more reports.

## The imposed work of receiving a report

What even happens when I receive a report?

For the longest time, I treated all security reports as super urgent. I needed to reply to the initial report as quickly as possible, ideally within an hour or two, so the reporter knew it was received.

It used to be from someone who had spent significant time and was relatively certain that their report was correct. And indeed, most reports turned into advisories back then, as few as there were.

But that urgency doesn't seem realistic anymore. Otherwise, LLMs have a way to interrupt whatever I'm doing, command my attention for a few hours. And of course they all initially report that they are high severity, the end of someone's world.

### I did want to read more, but

At this point, nearly every report is written by an LLM. They are long. Book level. Reporting something that easily could have been a paragraph or two. On the vast whole, reporters do not care about [LLM policies][ai-policy]. So I [have to read this unique book][reading-llms]. And try to understand what its rambling is saying. And maybe identify if something is actually wrong.

Before, reporters deeply understood the protocols and mechanisms, so the second "half" of a report was perhaps even more valuable: the back and forth conversation with the reporter. Now, the other side of any follow-up questions are usually the output of an LLM again. (:

### I guess I'm the researcher now

At least these LLM reports are rarely accurate.

So I get to engage urgent-research-mode.

I have to read through the supposedly affected code, and remember exactly what it is supposed to do. I read any relevant RFCs that might be cited. I check the commit history, to see if there's any context in the commits, PRs, or issues that explain why the code does what it does. Maybe what is reported is something we purposefully chose not to do. Perhaps the problem space is for a specific workload, not general purpose HTTP. Sometimes it's a misread of the specs.

So anyways, many are incorrect. I have to write up a good reason to explain to the reporter why it is incorrect. I don't use an LLM to do this. Sometimes they object, often times in more LLMese, and I have to explain further. Yet I find it odd how many don't bother to push back, or say anything else ever again after the initial report.

Even better, they are incorrect in duplicate, triplicate, and more. It seems like there's update-batches in the learning of LLMs, several people file similar reports around the same time. They also often make use of existing public issues to report a possible vulnerability. Some are active PRs, or issues where we have been discussing the very problem. Some are things that have already been publicly closed as wont-fix. That doesn't stop the LLM. 

I kind of am afraid to ever talk about reports that turn out not to be a bug, in case they push people to use their LLMs to file me a bunch more duplicates.[^public]

If it does notice something accurately, often times it's "just a bug". This is probably the most subjective part.[^severity] And writing up the subjective reasoning can be rather emotionally draining. Then I write up a bug fix. And out it goes in the next regular release.

Sometimes the LLM may include a recommended fix. We almost never can use it. The fix is often too superficial, and doesn't notice that it would introduce a different bug. Considering how easy it is to generate the report with an LLM, I continue to be surprised each time that just a smidgen of more effort wasn't used to get the LLM to provide a much better suggestion. I say continue to be surprised, even though I know exactly why that isn't the case. Oh well.

### If we advise

In the rare cases that it's been accurate, and a security vulnerability, well, then that takes even more work.

The giant book report is not something to publish publicly, it has way too many words to say what is actually happening. A public report should be concise, explaining briefly what is wrong, how to upgrade it, and mitigating factors that likely reduce the risk even if you didn't upgrade. An LLM does not write that way. So, off I go, spending the time to write a [shorter letter](https://www.goodreads.com/quotes/21224-i-have-only-made-this-letter-longer-because-i-have).

But also, I need to be sure to advise my [retainers][].

With that written and patch prepared, when the target date arrives, a quick dance happens as fast as possible. A pull request is made, and then merged the very second CI passes. The release is tagged with a changelog, and all is published. Then hope the fallout isn't too bad. And brace for follow-up reports that the LLMs will inevitably start telling me about.

Thankfully, this step is still rare.

### Offers to triage

I've had various people offer to help triage. Kindhearted strangers. I appreciate the sentiment. Really! But initially, it would just add to the load, like the mythical man month. Perhaps more importantly, handling sensitive reports requires trust. Trust is earned. The first step to contributing is not triaging security reports. Consider [helping with regular reviews][reviews] first.

## I've never seen these reporters before

I have never seen these reporters before. Not that I want to gatekeep, or would only want to accept legitimate reports from established players. New contributors bring fresh perspectives! This is more an observation, and wondering out loud.

Over the past ten years that I've maintained hyper, when I would get a security report, it was usually by a contributor who had been doing other things with hyper, and then found a big bug. The added benefit of that was that they usually understood how hyper worked, how HTTP clients and servers work, and how it should probably do things differently.

Profiles of many of these reporters show stats of reports as being important. "10 published CVEs", "13 accepted disclosures awaiting assignment", and so forth.

And no, I don't ever see them again, either. A large number don't even comment again. That makes it extremely hard to know if any can be mentored.

## Is hyper more secure now?

I don't know. I mean, I guess, yea, sure?

Bugs have definitely been fixed. We care about correctness, and it is _more_ correct now. To be fair, the reports did have about a 33% rate of finding actual bugs to fix.

But at the same time, not really, no.

None were catastrophic. If the bug affects you, then it's good it was fixed. Could it have caused damage? Almost any bug could. It's cheaper to just keep upgrading than to figure out.

If anything, this shows me that the internet that hyper powers was already really secure. That's pretty awesome.

Do I wish they had not filed the report? _Sigh_. No. I want the reports. I do! Right? Yes, right. I want them.

I mean, I never want anyone who _does_ think they found a big deal to be discouraged from reporting it. And even in the LLM-whatever, maybe there is a hint of something that is _wrong_. I want that to be fixed.

## What does the future look like?

I have no idea what the future of this looks like. It doesn't seem like things are slowing down.

Frankly, if you're not regularly upgrading at this point, you're in trouble. Many felt upgrading was a hassle and only bothered when a security scanner yelled loud enough. But so many bugs are being fixed, and upgrading with the help of an LLM is so cheap, I just don't see it. Always be upgrading.

I will continue to document [how to maintain hyper](https://hyper.rs/contrib/). One of the biggest things I believe I can do is empower more humans to do this.

I don't think I want to use LLMs to triage reports. Nor do I want to discourage people from reporting things. I want to fix things.

I do think the incentives across the security system seem out of balance. But it's hard to predict second order effects of changing one side.[^incentives]

[Sponsors][sponsors] and [retainers][] historically pay so this work happens. However, the amount of work is increasing substantially, but the sponsors and retainers are not.[^h3]

[^severity]: Severity is so subjective. Is it a vulnerability, or just a bug? Is it medium, high, critical? Reporters include number of advisories and severities as part of a resume, so they tend to lean towards everything is critical. I feel a strong impulse to protect against alert fatigue, so I lean towards just a bug. But really, any bug or change could have the worst case scenario. It could be a series of things lined up just so that it can result in loss of human life. Most things probably won't.

[^public]: I did see the reasoning for why the Linux kernel says any AI-found problem must be handled publicly. I find myself nodding. Maybe it would let others triage and fix faster? Though, I don't really want to argue with more LLM bots publicly about severity. I don't know, something to noodle.

[^incentives]: We definitely want secure software. We want to stop bad people from harming systems. So there is value in people searching for problems. But difficulty in searching has gone towards zero, so people swarm to report. Then the report and credit is almost more important than having secure software. I wonder, what if we removed any credit from the reporting? Probably harms more serious reporters too much?

[^h3]:  Perhaps not surprising, there's also been an increase of reports for `h3`. They definitely go out as 'just bug fixes' for now. (You do know it's marked experimental and use-at-your-risk, right?) But so far, I don't have sponsors or retainers that want me to focus on HTTP/3.

[hyper]: https://hyper.rs
[ai-policy]: https://hyper.rs/contrib/ai-policy/#text-meant-for-humans
[reading-llms]: https://seanmonstar.com/micro/20260917-reading-llms-worsens-writing/
[reviews]: https://seanmonstar.com/micro/20261215-contribute-human-reviews/
[sponsors]: https://seanmonstar.com/sponsor
[retainers]: https://seanmonstar.com/retainer
