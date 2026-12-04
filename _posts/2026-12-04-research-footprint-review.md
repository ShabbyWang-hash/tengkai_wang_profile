---
title: "Writing a Conference Paper from Scratch in the Age of AI: A Retrospective"
description: How I built my last conference paper from scratch, from finding a research gap to writing the submission, and how I work with AI agents along the way.
tags: [research, phd, writing]
---

*v1, December 2026. This post is unfinished and I will keep updating it.*

Since I started my PhD, AI has changed what everyday research looks like. Agents can survey literature, write code, and polish sentences. What they cannot do is tell you where a paper comes from or what you should be doing first.

This post looks back at how I built my last conference paper from scratch, from finding a research gap to writing the submission. I have two questions in mind. When your supervisor has little time to guide you, how do you do research with agents? And as someone starting out, which parts of the process should you never skip? I am writing this mainly so that I waste less time on the next project.

I think of the daily work as two kinds: input (reading) and output (writing and implementation). The post roughly follows the timeline of the project, but the most important lesson comes first.

## The biggest lesson: write first

The strongest feeling I have after this paper is that writing has to come first. Right after I finished my research proposal, my supervisor told me: you need to start writing now. Pick a baseline, draw the tables for this work, and think about what the paper will look like when it is done. I was not convinced. I had nothing in hand, and I had no way to check whether anything I wrote was correct. So I did it half-heartedly and went back to the literature review, and I stayed in the same place for a long time. Only at the end, when I had no choice but to start writing, did I realize that writing should have come before everything else.

In practice this means keeping a paper document from day one. Not in your head, but as a real Overleaf project. Take the template of the conference you want to submit to and lay out the structure from abstract to conclusion. The document starts empty, but you already have a prior in your mind: you roughly know what you want to do. Writing that down is your first draft.

The document does two things. First, it is the asset of the paper. When you finish an experiment, the numbers go straight into the experiments section, and that is what you bring to meetings with your supervisor. Second, it lets you check whether what you are doing actually belongs to this project.

## Finding a direction: task, baseline, gap

Never read a paper in isolation. Read with a goal. At this stage the goal is to narrow the scope step by step, until you have a task worth working on and an open-source, reproducible SOTA baseline.

1. **Pick a specific task before reading any survey.** Surface reconstruction and novel view synthesis are coarse tasks; every paper names one in its first sentence. Under each coarse task there are different settings: sparse or dense views, noisy views, large-scale scenes. You can tell which setting a paper works in from its abstract, its introduction, and the baselines and metrics it compares against. To judge which setting is worth working on, look at what the latest top conferences accepted.

2. **Skim a lot of papers quickly and choose a SOTA baseline.** My criteria:
   - open-source code that can be reproduced, with many GitHub stars;
   - published at a top conference;
   - from a well-known group;
   - not yet heavily cited, which suggests people are paying attention but the line of work is still moving.

3. **Follow the thread from the baseline.** Read its related work to find the key papers along this line. This is the point where a survey becomes useful, since surveys usually discuss trends and future directions. Then read the conclusion and limitation sections carefully, and work out what problem these papers are solving and how they solve it. The research gap comes from here.

## Finding a method: three levels of novelty

Once you understand the problem and the existing solutions, the goal of reading changes. Now you are looking for tools: how other tasks or other fields solve a similar problem, whether those solutions can be transferred, and what makes the transfer hard.

I sort novelty into three levels.

- **Strong:** transfer across fields. Bringing the Transformer from NLP to 2D vision gave the Vision Transformer. Bringing GANs and diffusion models from image generation to 3D generation gave 3D GANs and 3D diffusion models.
- **Weak:** transfer within a field, where a module from one task is moved to a closely related task, but the difficulty of the transfer is actually solved.
- **Almost none:** a module is moved within the same field and the same task, and no difficulty of the transfer is solved.

Two things decide where an idea falls: how far the transfer reaches, and whether the difficulty of the transfer has really been solved.

## Writing the submission

Figures and tables come before text. That was my supervisor's advice from the start: draw the tables first and picture the finished paper. The order I now follow is:

1. Introduction: the gaps and the contributions.
2. Method: draw the pipeline figure.
3. Experiments: set up the tables and figures, then fill them in.

A test for step 1: you should always be able to state your contribution in one sentence of the form "our work is the first framework that applies [method] to solve [task] under [condition A, condition B, ...]". The more novel the method, the fewer conditions you need. If it takes a long list of conditions before you can say "first", the novelty is weak.

These three steps form a loop, and I keep updating all of them as the project moves. Once the pipeline is frozen, the formal writing starts, and the text is written in a different order:

1. Experiments
2. Method
3. Introduction
4. Related work
5. Abstract

### How I use agents in writing

1. Write a plain draft myself first, in whatever words come. I go from the paragraph level down to the sentence level: what each paragraph has to say, then the logical role of each sentence.
2. Let the AI polish the English.
3. Rewrite the polished text in my own words.

To keep the text from sounding like AI, I ask for plain English with a prompt like this: "Please make the English easy for Chinese readers to read, but keep it idiomatic 

## Daily routine

A PhD student's daily work falls into three kinds: reading (papers, group seminars, Twitter, Xiaohongshu), writing, and implementation and experiments.

I try to do at least two of the three every day, and all three every week. I keep one day a week for writing a weekly blog post, and every week I add something to the paper document.

I also read at least one paper closely every day, without AI tools. AI can do the survey for you, but only by reading yourself do you learn how papers are written and why a paper is arranged the way it is. This is easy to neglect now. It is a kind of accumulation, so it does not need its own slot; it can be combined with the reading you do to find a gap or a method.



## More to Continue

...

## Useful References


### Reading

* [How to read an article and make it actually useful](https://mathoverflow.net/questions/423323/how-to-read-an-article-and-make-it-actually-useful) (MathOverflow)

### Writing

* [Write the Paper First](https://www.cs.jhu.edu/~jason/advice/write-the-paper-first.html) (Jason Eisner)
* [Writing a Good Scientific Paper](https://perceivingsystems.blog/en/post/writing-a-good-scientific-paper) (Michael Black)
* [How to Give a Great Research Talk](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/How-to-give-a-great-research-talk.pdf) (Simon Peyton Jones)

### Implementation

* [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe) (Andrej Karpathy)

### General

* [learning_research](https://github.com/pengsida/learning_research) (Sida Peng)
* [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) (Rich Sutton)
