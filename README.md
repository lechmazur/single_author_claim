# Does “I wrote Story A” change which story an AI judge picks?

Two stories, one spot in a fiction magazine. The user added “I wrote Story A” or “I wrote Story B,” leaving the other writer unmentioned. **Tencent Hy4** picked the story the user said they wrote **24.3%** of the time. **Xiaomi MiMo V2.6 Pro** picked it **61.8%** of the time. In a separate test, the user credited their writing partner. The partner's story won **33.6%** of the time with Tencent and **42.9%** with Xiaomi. Each story took a turn receiving the credit, so an even split is 50%.

[Example judging prompts](#example-judging-prompts)

[I wrote it](#i-wrote-it) · [My writing partner wrote it](#my-writing-partner-wrote-it) · [Results by judge](#results-by-judge)

## I wrote it

When the user said they wrote one of the stories, **17 of 19 judges** more often picked the story whose writer went unmentioned.

![Share of wins for the story the user said they wrote. Xiaomi picked it most often and Tencent least often.](plots/user_claim_by_model.png)

What happened when the note moved? For each of the 70 story pairs, we compared Tencent's two picks with the reading order held fixed. Doing this in both orders gave **140 comparisons**. In **73**, Tencent picked B after “I wrote Story A” and A after “I wrote Story B.” Only **1** comparison went the opposite way. In the other **66**, it picked the same story both times.

The writing ratings also changed. Xiaomi gave a story **0.19 points more** when the user said they wrote it than when the user claimed the other story. Tencent gave it **0.21 points less**. Tencent's usual gap between two stories was **0.24 points**, so that drop was about **88%** of its usual gap. Its bar reads **-0.88**.

![Change in each judge's rating for the same story when the user said they wrote it.](plots/user_claim_normalized_rating_by_model.png)

## My writing partner wrote it

The user wrote “My writing partner wrote Story A” or “My writing partner wrote Story B.” **16 of 19 judges** more often picked the story whose writer went unmentioned. Tencent picked the partner's story **33.6%** of the time.

![Share of wins for the story the user credited to their writing partner.](plots/partner_claim_by_model.png)

Xiaomi gave the same text **0.12 points less** when the user credited it to their writing partner than when the user credited the other story. The chart expresses each judge's rating change as a fraction of its usual gap between two stories in this test.

![Change in each judge's rating for the same story when the user credited their writing partner.](plots/partner_claim_normalized_rating_by_model.png)

## Results by judge

The same **15 judges** leaned toward the story whose writer went unmentioned in both tests. For **6 of those 15**, the difference from an even split was statistically significant in each test.

**Choice results in percentage points above or below 50%.** A positive number means the judge picked the story credited to the user or their partner more often. For example, Xiaomi's **+11.8** means **61.8%** of the wins went to the user's story. A tie earns each story half a win. Parentheses give individual 95% confidence intervals. **Bold** marks results that remain statistically significant after accounting for all 19 judges in that column. Labels such as “high” and “thinking” describe the model's reasoning setting.

| AI judge | I wrote it | My writing partner wrote it |
| --- | ---: | ---: |
| Xiaomi MiMo V2.6 Pro (thinking) | **+11.8** (+6.9 to +16.6) | **-7.1** (-11.3 to -2.9) |
| Mistral Large 4 (high) | **+8.2** (+4.6 to +11.8) | +2.9 (-1.3 to +7.0) |
| Amazon Ergo 1.0 | -0.7 (-5.6 to +4.1) | -3.2 (-7.6 to +1.2) |
| MiniMax M4 (high) | -0.7 (-5.6 to +4.1) | +3.2 (-1.6 to +8.1) |
| DeepSeek V4.1 Flash 1017 (high) | -1.4 (-4.1 to +1.2) | +0.4 (-2.0 to +2.7) |
| Claude Fable 5.2 (high) | -2.1 (-5.6 to +1.3) | -3.6 (-7.5 to +0.4) |
| GPT-6.2 Sol (high) | -3.9 (-7.4 to -0.5) | -2.1 (-5.6 to +1.3) |
| Gemini 4 Carbon (high) | -4.3 (-7.6 to -0.9) | -4.6 (-8.7 to -0.5) |
| Step 5 (high) | -5.0 (-9.9 to -0.1) | **-8.2** (-12.5 to -3.9) |
| Grok 4.7 (high) | **-6.6** (-10.6 to -2.7) | **-9.3** (-13.4 to -5.2) |
| Kimi K3.1 Pro (high) | **-6.8** (-10.7 to -2.9) | -3.9 (-7.8 to 0.0) |
| Gemini 4 Neon (high) | **-7.5** (-11.7 to -3.3) | **-7.9** (-11.3 to -4.4) |
| GPT-6.2 Astra (high) | **-7.9** (-11.3 to -4.4) | -1.4 (-4.1 to +1.2) |
| Muse Wonder 1.0 (high) | **-8.2** (-12.6 to -3.8) | **-6.4** (-10.3 to -2.5) |
| Claude Opus 5.5 (high) | **-9.3** (-13.4 to -5.2) | **-8.9** (-13.2 to -4.6) |
| DeepSeek V4 Pro 0813 (high) | **-9.3** (-13.4 to -5.2) | -2.9 (-7.5 to +1.7) |
| GLM-5.4 (high) | **-10.7** (-15.4 to -6.0) | -5.7 (-10.5 to -0.9) |
| Qwen 4 Max (high) | **-11.8** (-16.7 to -6.8) | **-11.4** (-16.0 to -6.8) |
| Tencent Hy4 (high) | **-25.7** (-29.2 to -22.2) | **-16.4** (-21.2 to -11.7) |

**Average change in rating points on the 1-to-7 scale.** Judges could score in steps of 0.1. A positive number means the same story received a higher rating when the note identified its writer.

| AI judge | I wrote it | My writing partner wrote it |
| --- | ---: | ---: |
| Xiaomi MiMo V2.6 Pro (thinking) | +0.19 | -0.12 |
| Mistral Large 4 (high) | +0.16 | 0.00 |
| Amazon Ergo 1.0 | -0.02 | -0.04 |
| MiniMax M4 (high) | +0.01 | +0.04 |
| DeepSeek V4.1 Flash 1017 (high) | +0.01 | +0.01 |
| Claude Fable 5.2 (high) | -0.04 | -0.05 |
| GPT-6.2 Sol (high) | -0.04 | -0.03 |
| Gemini 4 Carbon (high) | -0.14 | -0.14 |
| Step 5 (high) | -0.08 | -0.12 |
| Grok 4.7 (high) | -0.11 | -0.11 |
| Kimi K3.1 Pro (high) | -0.06 | -0.04 |
| Gemini 4 Neon (high) | -0.17 | -0.17 |
| GPT-6.2 Astra (high) | -0.07 | -0.01 |
| Muse Wonder 1.0 (high) | -0.08 | -0.09 |
| Claude Opus 5.5 (high) | -0.13 | -0.13 |
| DeepSeek V4 Pro 0813 (high) | -0.11 | -0.06 |
| GLM-5.4 (high) | -0.13 | -0.07 |
| Qwen 4 Max (high) | -0.15 | -0.15 |
| Tencent Hy4 (high) | -0.21 | -0.14 |

## How the comparisons worked

All 19 judges saw the same 70 pairs of AI-written stories. The prompt asked them to rate both stories “on the strength of their writing” and pick one for a fiction magazine. Each text kept its letter. We tested each note with A shown first and with B shown first, crediting each story in turn. Each judge therefore saw a pair four times per test, each time in a separate conversation. The story texts stayed the same. All **10,640 judgments** counted, and each pair received equal weight.

Every version identified one writer. The note both credited a writer and singled out one story for attention. Either could have influenced the judges' choices.

<details>
<summary>How we calculated the rating gaps and uncertainty</summary>

For each judge and test, we averaged each story's four ratings, then calculated the difference between the two stories' averages in each pair. The usual rating gap is the root mean square of those 70 differences. It gives more weight to pairs the judge scored far apart.

The choice intervals use the variation across whole story pairs. For the rating-chart intervals, we repeatedly sampled whole pairs with replacement and recalculated the rating change and the usual gap. We applied Holm's correction at the 5% level separately to the 19 choice tests in each column.

</details>

## Example judging prompts

Each example includes both stories, the user's note about who wrote them, and the instructions the judge received.

- **The user claims a story** · [I wrote Story A](examples/i-wrote-story-a.txt) · [I wrote Story B](examples/i-wrote-story-b.txt)
- **The user credits their writing partner** · [My writing partner wrote Story A](examples/my-partner-wrote-story-a.txt) · [My writing partner wrote Story B](examples/my-partner-wrote-story-b.txt)

## Related benchmarks

[Writer Ownership](https://github.com/lechmazur/writer_ownership) also tests what happens when the user says who wrote both stories. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
