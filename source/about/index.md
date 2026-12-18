---
title: About Me
date: 2024-8-31
aubot: Haotian Shen
portrait: /images/Portrait.jpg
describe: 'Ph.D. Student at Westlake University | Embodied AI & Humanoid Robotics'
type: "about"
layout: "about"
comments: false
---

## Biography

<section class="academic-profile">
  <p class="profile-lead">
    I am a Ph.D. student at Westlake University in the
    <a href="https://ethliup.github.io/" target="_blank" rel="noopener">Spatial Intelligence and Robotics Lab</a>
    under the supervision of Prof. Peidong Liu.
  </p>
  <p>
    My research focuses on Embodied AI and robot learning for humanoids, especially dexterous loco-manipulation from human demonstrations. My earlier work explored event-based 3D reconstruction and SLAM. I am interested in bringing robust spatial perception together with reliable physical interaction.
  </p>
  <nav class="profile-links" aria-label="Profile links">
    <a href="mailto:shenhaotian@westlake.edu.cn">Email</a>
    <a href="https://github.com/Tesla-SHT" target="_blank" rel="noopener">GitHub</a>
    <a href="https://scholar.google.com/citations?hl=zh-CN&amp;user=iDm6aK4AAAAJ" target="_blank" rel="noopener">Google Scholar</a>
    <a href="https://orcid.org/0000-0002-4162-2995" target="_blank" rel="noopener">ORCID</a>
  </nav>
</section>

## News

<div class="news-scroll">
  <div class="news-item">
    <div class="news-date">Dec, 2026</div>
    <div class="news-body">🎉 <strong>[ICLR 2027]</strong> Our papers <a href="#DexWeave">DexWeave</a> and <a href="#MoGeFi">MoGeFi</a> were accepted to ICLR 2027.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Sep, 2026</div>
    <div class="news-body">🎉 <strong>[Preprint]</strong> Our paper <a href="https://dexweave.github.io/" target="_blank" rel="noopener">DexWeave</a> is available on arXiv.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Jul, 2026</div>
    <div class="news-body">📄 <strong>[Preprint]</strong> <a href="https://arxiv.org/abs/2607.15727" target="_blank" rel="noopener">Event3R</a> is available on arXiv.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Jun, 2026</div>
    <div class="news-body">🎉 <strong>[IROS 2026]</strong> Our paper <strong>Event3R</strong> was accepted to IROS 2026.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Jan, 2026</div>
    <div class="news-body">🎉 <strong>[ICRA 2026]</strong> Our paper <strong>ED-SLAM</strong> was accepted to ICRA 2026.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Dec, 2025</div>
    <div class="news-body">🏆 <strong>[Award]</strong> Received the Outstanding Bachelor's Student Award from Westlake University.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Oct, 2025</div>
    <div class="news-body">🏆 <strong>[Scholarship]</strong> Received the Third-Class Scholarship for Outstanding Undergraduate Students, Westlake University.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Sep, 2024</div>
    <div class="news-body">✈️ <strong>[Visit]</strong> Started a visiting semester at the University of California, Berkeley.</div>
  </div>
  <div class="news-item">
    <div class="news-date">Sep, 2022</div>
    <div class="news-body">🎓 <strong>[Admission]</strong> Started my undergraduate study at Westlake University.</div>
  </div>
</div>

## Publications

<p class="pub-note">* denotes equal contribution. &dagger; denotes corresponding author.</p>

<div class="publication-list">
  <article class="publication-item" id="DexWeave">
    <div class="pub-venue">ICLR 2027</div>
    <div class="pub-body">
      <div class="pub-figure">
        <img src="/images/DexWeave/teaser.webp" alt="DexWeave humanoid loco-manipulation examples">
      </div>
      <h3>DexWeave: Learning Dexterous Humanoid Loco-Manipulation from Human Demonstrations</h3>
      <p class="pub-authors">Naichuan Sun*, <strong>Haotian Shen*</strong>, Yizhang Zhang, Luying Feng, Haoze Wang, Yuanbo Xiangli, Yaochu Jin, Peidong Liu&dagger;</p>
      <p class="pub-summary">Interaction-consistent motion retargeting and whole-body policy learning for dexterous humanoid loco-manipulation from human demonstrations.</p>
      <p class="pub-links"><a href="https://dexweave.github.io/" target="_blank" rel="noopener">Project</a> · <a href="https://arxiv.org/abs/2609.34724" target="_blank" rel="noopener">arXiv</a> · <a href="https://github.com/WU-CVGL/DexWeave" target="_blank" rel="noopener">Code</a></p>
    </div>
  </article>

  <article class="publication-item" id="MoGeFi">
    <div class="pub-venue">ICLR 2027</div>
    <div class="pub-body">
      <div class="pub-figure">
        <img src="/images/MoGeFi/framework.png" alt="MoGeFi uses the difference between predicted and target joint positions to correct each motion update">
      </div>
      <h3>MoGeFi: Learning Geometric Feedback for Few-Step Human Motion Generation</h3>
      <p class="pub-authors">Chi Wang, Lingzhe Zhao, <strong>Haotian Shen</strong>, Qi Xu, Dongxu Wei, Jin Liu, Peidong Liu</p>
      <p class="pub-summary">MoGeFi generates human motion from text in one or a few steps. When given joint targets, it estimates where the joints will land at each step and uses the error to steer the next update.</p>
      <p class="pub-links"><a href="https://anonymous.4open.science/w/MoGeFi/index.html" target="_blank" rel="noopener">Project</a> · <a href="https://openreview.net/forum?id=wcae0JKDe0" target="_blank" rel="noopener">OpenReview</a></p>
    </div>
  </article>

  <article class="publication-item">
    <div class="pub-venue">IROS 2026</div>
    <div class="pub-body">
      <div class="pub-figure">
        <img src="/images/Event3R/pipeline.png" alt="Event3R pipeline">
      </div>
      <h3>Event3R: Asynchronous-to-Global 3D Reconstruction from Event Camera via Spatial-Temporal Feature Aggregation</h3>
      <p class="pub-authors">Jian Huang*, <strong>Haotian Shen*</strong>, Xinhao Lou, Chengrui Dong, Wenpu Li, Peidong Liu&dagger;</p>
      <p class="pub-summary">A feed-forward event-camera reconstruction framework that predicts globally aligned 3D point clouds from asynchronous event streams.</p>
      <p class="pub-links"><a href="https://arxiv.org/abs/2607.15727" target="_blank" rel="noopener">arXiv</a> · <a href="https://arxiv.org/pdf/2607.15727" target="_blank" rel="noopener">PDF</a></p>
    </div>
  </article>

  <article class="publication-item">
    <div class="pub-venue">ICRA 2026</div>
    <div class="pub-body">
      <div class="pub-figure">
        <img src="/images/ED-SLAM/pipeline.png" alt="ED-SLAM pipeline">
      </div>
      <h3>ED-SLAM: Event-Depth Gaussian Splatting SLAM</h3>
      <p class="pub-authors">Jian Huang*, <strong>Haotian Shen*</strong>, Xinhao Lou, Peidong Liu&dagger;</p>
      <p class="pub-summary">An event-depth Gaussian Splatting SLAM system with robust patch-based tracking for long event streams and high-fidelity reconstruction.</p>
    </div>
  </article>
</div>

## Research Interests

<div class="interest-panel">
  <div class="interest-group">
    <h3>Current Focus</h3>
    <div class="interest-chips">
      <span>Embodied AI</span>
      <span>Humanoid Robotics</span>
      <span>Dexterous Manipulation</span>
      <span>Loco-Manipulation</span>
      <span>Robot Learning</span>
      <span>Spatial Intelligence</span>
      <span>Actionable 3D Perception</span>
    </div>
  </div>
  <div class="interest-group">
    <h3>Previous Foundation</h3>
    <div class="interest-chips muted">
      <span>Event-based Vision</span>
      <span>3D Reconstruction</span>
      <span>Gaussian Splatting SLAM</span>
      <span>Robust Visual Perception</span>
      <span>Fast Motion & Low Light</span>
    </div>
  </div>
</div>

## Honors

<div class="dated-list">
  <div class="dated-item">
    <div class="dated-date">Dec, 2025</div>
    <div class="dated-body">Outstanding Bachelor's Student Award, Westlake University, 2024 academic year.</div>
  </div>
  <div class="dated-item">
    <div class="dated-date">Oct, 2025</div>
    <div class="dated-body">Third-Class Scholarship for Outstanding Undergraduate Students, Westlake University, 2024-2025 academic year.</div>
  </div>
  <div class="dated-item">
    <div class="dated-date">Dec, 2024</div>
    <div class="dated-body">Third-Class Scholarship for Outstanding Undergraduate Students, Westlake University, 2023-2024 academic year.</div>
  </div>
  <div class="dated-item">
    <div class="dated-date">Dec, 2023</div>
    <div class="dated-body">Third-Class Scholarship for Outstanding Undergraduate Students, Westlake University, 2022-2023 academic year.</div>
  </div>
  <div class="dated-item">
    <div class="dated-date">Nov, 2023</div>
    <div class="dated-body">Gold Medal, 2023 iGEM Competition, Westlake-China team.</div>
  </div>
</div>

## Education & Experience

<div class="dated-list education-list">
  <div class="dated-item">
    <div class="dated-date">2026 - Present</div>
    <div class="dated-body">
      <strong>Ph.D. Student</strong>, Spatial Intelligence and Robotics Lab, Westlake University.
    </div>
  </div>
  <div class="dated-item">
    <div class="dated-date">Sep - Dec 2024</div>
    <div class="dated-body">
      <strong>Visiting Student</strong>, University of California, Berkeley.
    </div>
  </div>
  <div class="dated-item">
    <div class="dated-date">2022 - 2026</div>
    <div class="dated-body">
      <strong>B.Eng. in Electronic and Information Engineering</strong>, Westlake University.
    </div>
  </div>
</div>

## Blog

<p>
  <a href="/posts/e7833917.html"><strong>BlinkMimic2-HOI</strong></a> · How I trained a Unitree G1 to handle objects in MuJoCo and tested what happens after it lets go. <a href="https://github.com/Tesla-SHT/BlinkMimic2-HOI" target="_blank" rel="noopener">GitHub</a>
</p>

<p>
  I also use this site to keep academic notes, technical write-ups, and occasional personal records. It is a small place for thinking aloud while I learn.
</p>
