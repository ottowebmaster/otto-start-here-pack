# Start here: prompt pack

Use these with Otto connected in Claude or ChatGPT.

**How to use it**

1. Open Claude (or ChatGPT) with Otto connected. Not connected yet? Go to ottowebmaster.com/mcp and connect it first; it takes about a minute.
2. Paste prompt 1 first. It learns about your account and the rest build on it.
3. Paste the others whenever you need them. Each one pulls your real numbers through Otto, so there's nothing to export.

For people who signed up but haven't connected an account. Six prompts, about 10 minutes in total.

## 1. Set up Otto with me
*What you get: every account connected, in order, with a link for each.* Skill: `otto-start`

```
Use the otto-start skill. Help me set up Otto. More than one business: ask which first. Several accounts on a platform: list them by name and ask which before any numbers. Check which sources are connected. One connected social account: last 7 full days of views against the usual week (median of the 4 weeks before, each pulled separately; never average reach). Name the account. If the biggest of those four is more than 5 times the smallest, there is no usual week: give this week and the range, and whether they fell or rose. Nearly empty: say so and show the last 28 instead. Then two missing sources that fit the business, each with a connect link and one line on what it unlocks. No link: name it in one line, don't invent one. Nothing selected: give that link and say to choose the account. One next step.
```

## 2. "I can't see my Instagram"
*What you get: the exact fix, step by step.* Skill: `otto-start`

```
Use the otto-start skill. My Instagram isn't showing up in Otto. If I have more than one business in Otto, ask which one first. Using Otto, list the Instagram accounts linked to the Facebook Pages selected in Otto, and say for each whether it's selected (names only, no ids). If you see more than one, ask which I mean, by name. If mine is there and working, say so, show its follower count as proof, and ask where in Otto it isn't showing. If it's linked but not selected, give the connect link and tell me to choose it there. If it isn't in the list at all, the cause is one of two things: it isn't a Business or Creator account, or it isn't linked to a Facebook Page. Give me the checks for both, in order. If I fix something and say done, check again.
```

## 3. My last 7 days in 5 lines
*What you get: a first snapshot of whatever you just connected.* Skill: `daily-pulse`

```
Use the daily-pulse skill. Using Otto, how my last 7 full days (ending yesterday) went, in 5 lines plus one caveat if needed. More than one business: ask which first. Several social accounts: list them by name and ask which. Views for those 7 days against the usual week: pull each of the 4 weeks before separately, use the median, never average reach. If the biggest of those four is more than 5 times the smallest, there is no usual week: give this week and the range, and say if they fell or rose each week. Account views can include ads and stories. Best and worst post from those 7 days, against the median of my last 10 (views so far; under 7 days old is provisional), and one thing to do in the next 7 days. Nothing posted, or fewer than 5 posts: say so instead of guessing.
```

## 4. What can Otto do for my business?
*What you get: a short list of what Otto can do with the accounts you have.*

```
I run [describe your business in one line, or leave this and work it out from my accounts]. If I have more than one business in Otto, ask which one first. Using Otto, look at the accounts selected for that business and tell me the five most useful things you can do for me with them, five in total. Mark each as: can do right now in this chat, needs another source connected (give that source's connect link), or Pro (posting, scheduling and comment auto-replies are Pro; you can't see my plan, so just say so). Treat a source with nothing selected as not connected. If a missing source has no connect link, name it in one line and don't invent one. Don't pad: if nothing useful is missing, say that. End with the one you'd start with and the exact sentence I should send you to start it.
```

## 5. Make my first post with Otto
*What you get: one finished post, modelled on what has already worked for you.*

```
Using Otto, find my best post by views from the last 28 days, against the median of those posts, and say in one line why it worked, from the caption and the numbers. More than one business: ask which first. Several accounts: list them by name and ask which. Then write the next post for that account, modelled on it: [topic, or leave this: suggest three, pick the strongest, and write it]. Opening line, full caption, what the image or video should show, and the best day and time from my history (say how many posts that rests on). If those posts fall in one short burst, say so and skip the weekday. Under 8 posts, skip the comparison and the timing, say so, and base it on the business. Don't post anything. One next step: I post it, or Otto Pro schedules it.
```

## 6. Remember my business
*What you get: a brand card Claude reuses so you never repeat yourself.* Skill: `brand-brain`

```
Use the brand-brain skill. Build a short brand card from what Otto can see. More than one business: ask which first. Several accounts: list them by name and ask which. Use up to 50 recent posts (best = most views; say how many you read), non-brand Search Console queries, and real comments (skip mine; a repeated one-word ask is a pattern). If the queries are the brand name, say so and don't invent a topic. Cover what I sell, who buys, how I talk, words I use, and what my 3 best posts share. Only what the data shows; label guesses. The card first, as one block for a Claude Project, then up to 4 questions, including words to avoid. One thing to make next.
```
