# Stuart Feilden

**Strategic Systems Builder**

I build software for problems I run into myself, from planning a family budget to reviewing changes an AI agent proposes overnight. I design the workflow, build it, and test what happens when it fails. Before I call it done, I verify that the result holds up in real use.

## How I Build

**Collapse the people, not the disciplines.** Product defines the problem and the outcome. Design makes the workflow usable, including when things go wrong. Engineering makes it correct, durable and maintainable. I keep all three perspectives in view when I build with AI.

**Design for Human Success, Not AI Output.** I build the smallest useful workflow and check whether someone can complete it. I move through four flexible phases and revisit earlier decisions when the evidence changes.

<img src="assets/sdlc.png" width="850" alt="Discover, Design, Build &amp; Verify, and Deliver &amp; Learn. Return to earlier phases as evidence changes.">

## Commercial Systems

<h3><img src="assets/promptivity-logo.png" width="34" height="34" align="absmiddle" alt=""> Promptivity | AI-Native Website Management</h3>

I manage Promptivity’s live commercial website, which connects visitors to practical AI guidance, the Shop, and editorial content. I coordinate AI agents across implementation and review, approve what goes live, and verify the visitor experience after release.

The Buildings expansion went through preview checks, release approval, deployment, and live verification. The checks covered mobile layouts, existing links and bookmarks, and reopening the site offline.

[Visit Promptivity](https://www.promptivity.ai/)

<p><a href="https://www.promptivity.ai/"><img src="assets/promptivity-live-homepage.jpg" width="760" alt="Live Promptivity homepage with links to AI Advisor, Shop, AI Essays, and Buildings"></a></p>
<p><img src="assets/promptivity-release-workflow.png" width="850" alt="Buildings expansion release workflow. Develop pages, validate in preview, obtain owner approval, confirm the deployed revision, and verify live routes and offline reopening."></p>

## Scientific Discovery

I’m investigating whether an individual equipped with AI agents, public scientific datasets and consumer computing equipment can make independently verifiable contributions to science.

My current interests include astronomy, observational data analysis, reproducibility and the limitations of AI-assisted research.

I approach these experiments much as I approach engineering. Define the question, establish acceptance criteria, test the method, investigate failures and preserve enough evidence for someone else to check the result.

[Explore the research at Promptivity Science](https://www.promptivity.ai/science/)

## Runnable demos

<table>
<tr>
<td colspan="2" valign="top">
<h3>AI Usage</h3>
<p>How much of this week’s AI allowance is left? See the answer in the Mac menu bar and desktop widgets. Track Codex, Gemini, Grok or Claude Code, or connect another weekly quota source.</p>
<p><a href="https://github.com/SFeilden/ai-usage">View repository</a> · <a href="https://github.com/SFeilden/ai-usage#install-with-an-ai-assistant">Install with an AI assistant</a> · Apple Silicon, macOS 26+ · MIT</p>
<a href="https://github.com/SFeilden/ai-usage"><img src="https://raw.githubusercontent.com/SFeilden/ai-usage/main/docs/preview.png" width="586" alt="AI Usage preview with fictional quotas and three usage paces"></a>
<p><em>SwiftUI preview with fictional data</em></p>
</td>
</tr>
<tr>
<td width="60%" valign="top">
<h3><img src="assets/odq-identifier.png" width="34" height="34" align="absmiddle" alt=""> Overnight Development Queue</h3>
<p>Let an AI agent propose an overnight improvement without letting it overwrite the last verified version. Only changes that pass a separate review and a reopen check are kept.</p>
<p><a href="https://github.com/SFeilden/overnight-development-queue-demo">View repository</a></p>
<p>All 14 tests passed with deterministic generator and reviewer fixtures. A separate scheduled pilot used a local model and independently reopened its retained edit.</p>
<p><em>Annotated fixture output</em></p>
<a href="assets/odq-fixture-trace.png"><img src="assets/odq-fixture-trace.png" width="408" alt="Annotated deterministic demo run showing two rejections, acceptance at simulated minute 46 and the three blocking checks"></a>
</td>
<td width="40%" valign="top">
<h3><img src="assets/btc-watch-icon.png" width="34" height="34" align="absmiddle" alt=""> BTC Watch Complication</h3>
<p>Glance at a fictional BTC price on an Apple Watch face and tap through for the full USD amount.</p>
<p><a href="https://github.com/SFeilden/btc-watch-complication">View repository</a></p>
<p>The Release build and all 10 simulator tests passed, including a check that the complication read the exact quote and timestamp saved by the app.</p>
<a href="assets/btc-watch.png"><img src="assets/btc-watch.png" width="175" alt="Apple Watch simulator showing BTC at 123.5 thousand fictional US dollars on Modular"></a>
</td>
</tr>
</table>

## Personal apps

These workflows use fictional data in iOS Simulator. The app source is private.

<table>
<tr>
<td width="50%" valign="top">
<h3><img src="assets/unholy-grind-icon.png" width="34" height="34" align="absmiddle" alt=""> The Unholy Grind</h3>
<p>Open Paper Quay Coffee from the shared queue, favorite it and mark it visited. The visit clears it from the queue.</p>
<a href="assets/grind-queue-to-visited.png"><img src="assets/grind-queue-to-visited.png" width="235" alt="The Unholy Grind simulator showing the fictional café marked as visited and favorited"></a>
</td>
<td width="50%" valign="top">
<h3><img src="assets/iron-forge-icon.png" width="34" height="34" align="absmiddle" alt=""> Iron Forge Workout</h3>
<p>Choose a scheduled strength workout from the Beast Iron Forge plan and see its working-set count before opening it.</p>
<a href="assets/iron-forge-workout.png"><img src="assets/iron-forge-workout.png" width="235" alt="Iron Forge Workout tab showing the Beast Iron Forge plan and the first week’s three strength workouts"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><img src="assets/feilden-budget-icon.png" width="34" height="34" align="absmiddle" alt=""> Feilden Family Budget</h3>
<p>Plan household income and expenses, track spending against the budget, and see whether the month is heading toward a surplus or shortfall.</p>
<a href="assets/budget-planned-cash-flow.png"><img src="assets/budget-planned-cash-flow.png" width="235" alt="Feilden Family Budget simulator showing fictional planned income, planned budget and negative cash flow"></a>
</td>
<td width="50%" valign="top">
<h3><img src="assets/cadence-icon.png" width="34" height="34" align="absmiddle" alt=""> Cadence Personal Tracker</h3>
<p>Log “Read a chapter” for today and review the completed day alongside the rest of the week.</p>
<a href="assets/cadence-week.png"><img src="assets/cadence-week.png" width="235" alt="Cadence simulator showing the seven-day report for the fictional Read a chapter habit"></a>
</td>
</tr>
</table>
