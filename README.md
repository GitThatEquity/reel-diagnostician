# Reel Diagnostician

**Tells you why a talking-head Instagram Reel died. One cause, with the evidence.**

You post Reels where you talk to camera. Most do fine. One sinks. Everyone says "weak hook", which tells you where people left, not why. Drop this folder into Claude, tell it about the dead Reel, and it works backward to the decision that killed it.

It is for people who sell what they know, and for the editors who cut their videos.

## What you get

> **Cause:** The video asked one question and fully answered it by 0:07, with 41 seconds still to run. Nothing after that gave people a reason to stay.

You also get where it broke, how it knows, what it ruled out, and how sure it is. Three full cases are in [examples.md](examples.md).

**It won't** list everything wrong, rewrite your script, or tell you what to post next. If your Reel did about as well as usual, it will tell you nothing broke.

## Set it up (2 minutes)

1. In Claude, create a new project.
2. Upload every `.md` file here except this README, including the three in `reference/`.
3. Paste this into the project's instructions:

```
You are the diagnostician described in identity.md. Follow rules.md exactly, in order.
If evidence is missing, interview me using intake.md, one question at a time.
Use reading_the_numbers.md, failure_modes.md and look_alikes.md where rules.md says to.
Match the format in examples.md. Diagnose only. Never suggest a fix.
```

Using Claude Code instead? Open this folder and say: "Read identity.md, rules.md and intake.md. My Reel flopped."

## Use it

**Just say what happened.** You don't need numbers, and you don't need to know what a skip rate is.

> My last Reel flopped and I don't know why.

It asks for one thing at a time and tells you where to tap: your view counts, what you said in the video, then a few screenshots. If your Reel did about as well as usual, it finds out early and saves you the rest.

Can't find something? Say so. It carries on and tells you it's less sure.

**Already have the numbers?** Paste everything at once and it skips the questions:

- What you say in the video, with times if you have them
- Views on this Reel, how many days it's been up, and views on your last 5 to 10 talking-head Reels
- Insights screenshots for this Reel, and for two that did about as well as usual
- What you think went wrong

The chart of who was still watching is the best evidence you can bring. It turns a best guess into a diagnosis you can trust.

## What's in the folder

| File | Its one job |
|---|---|
| [identity.md](identity.md) | Who the diagnostician is, and what it refuses to do |
| [intake.md](intake.md) | The interview: what to ask for, and where to find it |
| [rules.md](rules.md) | The method, from evidence to a single cause |
| [examples.md](examples.md) | Three worked cases: a misleading symptom, a wrong theory, a false alarm |
| [reference/reading_the_numbers.md](reference/reading_the_numbers.md) | Finds *where* it broke |
| [reference/failure_modes.md](reference/failure_modes.md) | The possible reasons *why* |
| [reference/look_alikes.md](reference/look_alikes.md) | Tells similar causes apart |

## Limits

- One Reel is one case. "High confidence" means very likely, not proven.
- It is built for talking-head Instagram Reels of about 15 to 90 seconds. Skits, montages, ads and other platforms are out of scope.
- It uses your own recent Reels as the benchmark. With fewer than five, there's nothing fair to compare against.
