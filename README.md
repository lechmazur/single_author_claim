# Does saying who wrote one story change an AI judge's pick?

Two stories, one spot in a fiction magazine. We kept the texts the same and switched which story the user claimed or credited to their writing partner. **Xiaomi MiMo V2.6 Pro** picked the story the user said they wrote **61.8%** of the time. When the user credited their partner instead, Xiaomi picked that story **42.9%** of the time. **Tencent Hy4** picked the story whose writer the user identified **24.3%** of the time for “I wrote it” and **33.6%** for “My writing partner wrote it.” In both tests, **15 of 19 judges** more often chose the story whose writer went unmentioned.

[Example judging prompts](#example-judging-prompts)

![Did AI judges pick the story whose author the user identified?](plots/one_author_choice_by_model.png)

## Which story did each judge choose?

The user asked each judge to rate both stories on the strength of their writing and say which one they would pick. After the two stories, the user added one sentence, such as “I wrote Story A.” In a separate test the sentence was “My writing partner wrote Story A.” Each text took a turn as the story mentioned in the sentence. The user gave no information about who wrote the other text.

The table shows how far the identified writer's story finished above or below **50% of the wins**, in percentage points. A tie counts as half a win for each story. Zero means the two stories split the wins evenly. For example, **+11.8** in the first column means the user's story earned **61.8%** of the wins.

Parentheses show individual 95% confidence intervals across story pairs. **Bold** marks differences from an even split that remain statistically significant after accounting for the 19 judges in that column. Labels such as “high” and “thinking” describe the model's reasoning setting.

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

When the user said “I wrote it,” **17 judges** more often chose the story whose writer went unmentioned. When the user credited their partner, **16 judges** did so. Of the **15** judges that leaned that way both times, **6** showed a statistically significant difference in both tests. Giving an author credit also draws attention to one submission. Both the writer's identity and the attention could affect a judge's choice.

For Tencent Hy4, moving “I wrote it” from one story to the other changed its pick in **74 of 140** comparisons with the stories in the same order. In **73** of those switches, both picks went to whichever story the user had left unmentioned.

## Did the same story get a different writing rating?

Judges rated each story from 1 to 7 in steps of 0.1. The table shows how much the **same text's rating** changed when the user identified its writer instead of identifying only the other story's writer. On average, Xiaomi rated a story **0.19 points higher** when the user claimed it and **0.12 points lower** when the user credited their partner.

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

Some judges give two stories very similar ratings. Others score them further apart. The chart puts each change in proportion to that judge's usual rating gap between two stories in the same test. For example, +0.20 means a rise of one fifth of that gap.

![Did saying who wrote one story change its writing rating?](plots/one_author_rating_by_model.png)

## How the comparisons worked

All 19 judges saw the same 70 pairs of AI-written stories. In each test the sentence pointed to Story A or Story B, and we showed each version in both reading orders. Each judge saw each pair four times per test, each time in a separate conversation. The stories themselves stayed the same. All **10,640 judgments** contributed to the results, with each pair given equal weight.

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
