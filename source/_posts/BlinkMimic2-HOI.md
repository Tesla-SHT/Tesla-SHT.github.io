---
title: BlinkMimic2-HOI
abbrlink: e7833917
date: 2026-12-18 16:30:00
aubot: Haotian Shen
aubot_link: https://github.com/Tesla-SHT
categories:
  - Projects
tags:
  - Robotics
  - Humanoid
  - Motion Imitation
cover: /images/BlinkMimic2-HOI/basket.webp
cover_alt: A simulated Unitree G1 carrying a basket with both hands
banner: /images/BlinkMimic2-HOI/banner.webp
excerpt: What happens after a Unitree G1 lets go?
comments: false
---

Of the eight motions I tested, lifting a stamp gave me the smallest tracking error. The stamp stayed just **1.40 cm** from its reference position on average. The basket was a little farther off at **1.68 cm**. Yet the basket passed my test and the stamp failed. The difference showed up in the last half-second, after the robot let go.

I built [BlinkMimic2-HOI](https://github.com/Tesla-SHT/BlinkMimic2-HOI) to study human–object interaction (HOI) with a 41-DoF Unitree G1 and Inspire hands in MuJoCo. In the clips below, the translucent blue robot and object show the reference. The solid ones show what happened in simulation.

<div class="rollouts">
  <figure>
    <video controls playsinline muted preload="metadata" poster="/images/BlinkMimic2-HOI/transfer_basket.webp" src="/images/BlinkMimic2-HOI/transfer_basket.mp4" aria-label="G1 transfers a basket to the table and back in MuJoCo"></video>
    <figcaption>Basket transfer · The basket comes to rest after release.</figcaption>
  </figure>
  <figure>
    <video controls playsinline muted preload="metadata" poster="/images/BlinkMimic2-HOI/grab_stamp_s8.webp" src="/images/BlinkMimic2-HOI/grab_stamp_s8.mp4" aria-label="G1 picks up a stamp and sets it back down in MuJoCo"></video>
    <figcaption>Stamp lift · The stamp keeps rotating slightly on the table.</figcaption>
  </figure>
</div>

## Teaching G1 to handle objects

I adapted Jiayu Li’s [BlinkMimic 2](https://github.com/jyl681/blinkmimic2) to train a separate policy for each interaction. I used retargeted motions from our [DexWeave](https://dexweave.github.io/) work for the HUMOTO and GRAB examples. Each reference gives the robot a sequence of poses to follow at 50 Hz.

First I train the policy to follow the body and finger motion without the object. A learned world model lets the policy practice short stretches of the motion.

Then I put the object into the simulation and fine-tune the policy with proximal policy optimization (PPO) in MuJoCo-Warp. At this point the fingers have to make contact at the right time. Close them a little late and the hands can follow the right path while the basket stays behind.

Neither stage needs a teacher policy. With 1,024 parallel environments on one RTX 4090, the two stages took about **49 minutes per policy** on average across six runs with 4,800 PPO updates each.

## The last half-second

I replayed the [first eight policies](https://github.com/Tesla-SHT/BlinkMimic2-HOI/tree/cc89ecd/pretrained) from frame zero. All eight reached the end of their references, with a mean object position error of **2.87 cm** in world coordinates. **Five of the eight** also passed the physical checks for contact, support and release.

When the reference ends with the object at rest, I check the last 25 frames. The object has to stay on its support, clear of the robot. I measure how far it moves, how much its orientation changes and how fast it rotates.

The stamp stayed on the table and moved only **1.6 mm** during that window. But its root mean square angular speed was **1.56 rad/s**, well above the **0.10 rad/s** limit. A small wobble is easy to miss at normal playback speed. Now, when I look at a placement, I check the object’s motion after the fingers open.

## Replay the basket on a CPU

The [GitHub repository](https://github.com/Tesla-SHT/BlinkMimic2-HOI) includes the ONNX policies, motion references and object meshes. On a Linux desktop with [uv](https://docs.astral.sh/uv/), you can watch the basket transfer without training a policy.

<pre><code class="language-bash">git clone https://github.com/Tesla-SHT/BlinkMimic2-HOI.git
cd BlinkMimic2-HOI
uv sync --frozen --python 3.11
uv run --frozen python scripts/blink_hoi.py \
  replay transfer_basket --viewer
</code></pre>

You can also reproduce the stamp’s [physical evaluation](https://github.com/Tesla-SHT/BlinkMimic2-HOI#physical-hoi-evaluation) on a headless machine.

<pre><code class="language-bash">uv run --frozen python scripts/blink_hoi.py \
  eval grab_stamp_s8 --output runs/stamp
</code></pre>

Expect the evaluator to print `failed` for this policy. Open `runs/stamp/grab_stamp_s8-nominal/report.json` and look under `post_release_settling` to see which check it missed.
