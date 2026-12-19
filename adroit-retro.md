# Four tasks, 270 conferences and the trouble with a 94% score

*Adroit Group · Marketing Operations Manager application · December 2026 · [See the work sample](https://kitti.borissza.com/adroit/)*

The brief had four parts. Write two LinkedIn posts, plan a webinar, come up with a use case for Jev and make a PR and events recommendation.

At some point I was comparing how AI models classified multilingual IT tickets and checking which conferences accepted speaker proposals. Both seemed perfectly reasonable uses of my time. I’d have struggled to explain why they belonged in the same job application.

## How I got there

I started with Adroit’s own material. One observation from an AI rollout stuck with me. Commits went up 3.2×. Resolved Jira issues went up 1.1×. Neither figure tells me what customers got out of it. If I were the CTO paying for the rollout, I’d want to know where all that extra code went.

That gave me a [webinar topic](https://kitti.borissza.com/adroit/workshop-plan.html) pretty quickly. Then I started pulling on every thread.

- What happens to a software agency when its clients can build their own prototypes? I went through surveys on build versus buy and legacy modernisation.
- Where could Adroit meet the people making those decisions? I looked at conference programmes, speaking opportunities, partners, ticket prices and sponsorship options.
- Could I try Jev on a decision I understood well enough to spot a bad answer? I’ve organised tech events. Sorting talks into conference tracks seemed like a decent place to start.

That last question ate a fair chunk of the project.

## The result I nearly stopped at

On 117 held-out FOSDEM talks, Jev and Claude both got the track right **94%** of the time. Lovely number. I could already see the slide.

There was a fairly fundamental problem with the story I wanted to tell. Every talk in the dataset had already made it onto the programme. I could tell you how well the models sorted accepted talks. I had no idea whether they could help a programme committee choose good ones.

The speaker side of that problem eventually became [Stagefit](https://github.com/KittiBorissza/Stagefit). For Adroit, I went looking for a decision with a clearer cost when you get it wrong. Send an IT ticket to the wrong team and somebody has to pick it up again.

On [520 held-out tickets](https://github.com/KittiBorissza/adroit-final-submission/blob/main/03-Decision-Desk-Case-Study.md), a simple classifier trained on labelled examples got 77.9% right. Jev got 66.4% and Claude 65% without task-specific training. Jev’s median response was 15.9× faster than Claude’s. Neither met the routing risk limit I’d set before the test.

So I changed the pitch. Let the model suggest a queue, let a person check it, then measure whether the team actually saves time once corrections are included. That’s the pilot I’d run next.

## What finally tied it together

I’d been asking what else I could find out. A better editing question turned out to be **“What would someone do differently after seeing this?”**

That changed all four pieces.

| Piece | What made the cut |
| --- | --- |
| [LinkedIn](https://kitti.borissza.com/adroit/linkedin-posts.html) | The company post asks which business rules must survive a rewrite. The executive post asks who owns the weekend prototype on Monday morning. |
| [Webinar](https://kitti.borissza.com/adroit/workshop-plan.html) | A working session for 20 people. Bring one workflow, find the bottleneck and decide what to measure before spending more. |
| [Prototype](https://kitti.borissza.com/adroit/case-study.html) | An interactive replay where you can inspect the mistakes behind the averages. The proposed fintech pilot stays clearly separate from the two completed tests. |
| [Events](https://kitti.borissza.com/adroit/pr-research.html) | I rescored all 270 events for Adroit. Access to buyers got the most weight. A conference I’d happily speak at could still be a poor use of Adroit’s budget. |

I moved the calculators, scoring notes and benchmark files out of the main reading path. The [repository](https://github.com/KittiBorissza/adroit-final-submission) is there for anyone who wants to check my maths.

## What I’d do differently

I used AI for research, code and drafts. It made following a tangent incredibly cheap. Reading everything back and deciding what deserved to stay was still very much my problem.

Next time I’d write down the decision each piece needs to support before opening another tab. I’d also sketch the two-minute version on day one.

I’d keep the second experiment, though. It changed my recommendation. I’m less convinced I needed the ticket price for conference number 270.
