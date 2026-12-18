<div align="center">

<a href="https://monkeyproof.dev/bootcamp/">
  <img src="https://monkeyproof.dev/monkeyproof-og.png" alt="MonkeyProof: a grinning monkey in code-tag sunglasses resting on a banana" width="720" />
</a>

# 🍌 Banana Bootcamp

### The code behind the [MonkeyProof](https://monkeyproof.dev) courses. Clone it, break it, fix it, repeat.

[![Courses on monkeyproof.dev](https://img.shields.io/badge/courses-monkeyproof.dev%2Fbootcamp-f59e0b?style=for-the-badge)](https://monkeyproof.dev/bootcamp/)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Solutions included](https://img.shields.io/badge/solutions-included%20(no%20peeking)-8b5cf6?style=for-the-badge)](#the-rules-of-the-cage)

</div>

---

Reading about code is like reading about swimming. You feel great about it right up until you hit the water.

The Banana Bootcamp is the hands-on side of [monkeyproof.dev](https://monkeyproof.dev). Every course is a series of lessons on the blog, written in the usual tone: casual, a bit sarcastic, technically accurate. This repo holds everything those lessons point at. The code shown on screen, the exercises at the end of each lesson, and the solutions for when you have stared at a stack trace long enough.

No signup, no paywall, no "unlock lesson 3 for $49". Just a repo and a monkey who has broken enough things to have opinions.

## How it works

1. Pick a course on **[monkeyproof.dev/bootcamp](https://monkeyproof.dev/bootcamp/)** and read the lesson.
2. Open the matching folder here. Every lesson page has a *Code for this lesson* box that takes you straight to it.
3. Run the example and poke at it until it misbehaves.
4. Do the exercises. Then, and only then, open the solutions.

The folders mirror the URLs, so you never have to hunt:

```text
monkeyproof.dev/bootcamp/go-from-zero/02-types/
                         └──────────┬─────────┘
MonkeyProof.Bootcamp/    go-from-zero/02-types/
```

## What's inside

```text
MonkeyProof.Bootcamp/
└── <course>/
    ├── README.md          # what the course covers, prerequisites, setup
    └── <NN-lesson>/
        ├── example/       # the code shown in the lesson, ready to run
        ├── exercises/     # what to build, with a starter skeleton
        └── solutions/     # one way to solve them (not the only one)
```

## Courses

| Course | Level | Status |
| --- | --- | --- |
| *The first course is being typed by a very focused monkey.* | | 🥚 incubating |

Hit **Watch → Custom → Releases** (or just star the repo) and you will know when it hatches. The [RSS feed](https://monkeyproof.dev/rss.xml) gets every new lesson too.

## Quick start

```bash
git clone https://github.com/davidemaggi/MonkeyProof.Bootcamp.git
cd MonkeyProof.Bootcamp/<course>/<NN-lesson>/example
```

Each course README lists what to install and how to run things. Every lesson is self-contained, so you can jump straight to lesson 7 if lessons 1 to 6 feel beneath you. No judgement. Some judgement.

## The rules of the cage

1. **Try the exercise before opening the solution.** The solution sits one folder away, and nobody is watching. You will learn more from twenty minutes of being stuck than from two minutes of reading the answer.
2. **Break things on purpose.** Delete a line and see what explodes. Error messages are free lessons with terrible UX.
3. **The solution is a solution.** If yours is different and it works, it's probably fine. If it's better, open a PR and show off.
4. **Commit early.** Create a branch or fork before you start hacking, so you can always get back to a version that worked.

## Found a bug?

Monkeys wrote this, so you might. If an example doesn't run, a solution is wrong, or a lesson and its code disagree, [open an issue](https://github.com/davidemaggi/MonkeyProof.Bootcamp/issues) and say which course and lesson. Pull requests that fix bugs or add a smarter solution are welcome. For bigger changes, open an issue first so we can talk about it.

## Spread the bananas

If a lesson saved you an afternoon (or ruined one in a useful way):

- ⭐ star the repo, so the next person finds it faster
- 🔗 share a lesson with the colleague who still says "it works on my machine"
- 📰 follow along on [monkeyproof.dev](https://monkeyproof.dev) or via [RSS](https://monkeyproof.dev/rss.xml)

## License

All the code in this repo is [MIT](LICENSE): copy it, ship it, put it in production (please test it first). The lessons themselves live on [monkeyproof.dev](https://monkeyproof.dev).

<div align="center">
<br />
<sub>Made by <a href="https://davidemaggi.dev">Davide Maggi</a>, with bananas and the occasional production incident.<br />Now go break something. In staging, please.</sub>
</div>
