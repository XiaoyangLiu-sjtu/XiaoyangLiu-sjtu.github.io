---
permalink: /
title: "Xiaoyang Liu"
description: "Xiaoyang Liu is a PhD candidate at Shanghai Jiao Tong University working on large language model post-training, agentic systems, and formal verification with Lean."
excerpt: "Research in agentic systems, data synthesis, and model evaluation for large language models and formal verification."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="profile-hero" id="about" aria-labelledby="profile-title">
  <div class="profile-hero__content">
    <h1 id="profile-title">Xiaoyang Liu</h1>
    <nav class="profile-links" aria-label="Profile links">
      <a href="mailto:xiaoyang.liu@sjtu.edu.cn">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 7l9 6 9-6"/></svg>
        <span>Email</span>
      </a>
      <a href="https://scholar.google.com/citations?user=BKTfL-gAAAAJ" target="_blank" rel="noopener noreferrer">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 10L12 5 2 10l10 5 10-5z"/><path d="M6 12v5c0 1.5 2.7 3 6 3s6-1.5 6-3v-5"/></svg>
        <span>Google Scholar</span>
      </a>
      <a href="https://github.com/XiaoyangLiu-sjtu" target="_blank" rel="noopener noreferrer">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 2C6.48 2 2 6.58 2 12.26c0 4.54 2.87 8.39 6.84 9.75.5.09.68-.22.68-.49 0-.24-.01-.88-.01-1.73-2.78.62-3.37-1.37-3.37-1.37-.45-1.18-1.11-1.5-1.11-1.5-.91-.64.07-.63.07-.63 1 .07 1.53 1.06 1.53 1.06.89 1.57 2.34 1.12 2.91.85.09-.66.35-1.12.63-1.37-2.22-.26-4.56-1.14-4.56-5.08 0-1.12.39-2.04 1.03-2.76-.1-.26-.45-1.3.1-2.72 0 0 .84-.28 2.75 1.05A9.3 9.3 0 0 1 12 6.84c.85 0 1.71.12 2.51.35 1.91-1.33 2.75-1.05 2.75-1.05.55 1.42.2 2.46.1 2.72.64.72 1.03 1.64 1.03 2.76 0 3.95-2.34 4.82-4.57 5.07.36.32.68.94.68 1.9 0 1.37-.01 2.48-.01 2.82 0 .27.18.59.69.49A10.27 10.27 0 0 0 22 12.26C22 6.58 17.52 2 12 2z"/></svg>
        <span>GitHub</span>
      </a>
    </nav>
    <p class="profile-hero__statement">I am a third-year PhD candidate in the <a href="https://math.sjtu.edu.cn/Default/index/" target="_blank" rel="noopener noreferrer">School of Mathematical Sciences</a> at <a href="https://www.sjtu.edu.cn/" target="_blank" rel="noopener noreferrer">Shanghai Jiao Tong University (SJTU)</a>, advised by <a href="https://math.sjtu.edu.cn/Default/teachershow/tags/MDAwMDAwMDAwMLKIet0" target="_blank" rel="noopener noreferrer">Prof. Tao Luo</a>. My research focuses on large language model post-training, agentic systems, and formal verification with Lean.</p>
  </div>
  <figure class="profile-hero__portrait">
    <div class="profile-hero__frame">
      <img src="/images/profile-photo-portrait.jpg" alt="Portrait of Xiaoyang Liu" width="1024" height="1024">
    </div>
  </figure>
</section>

<section class="home-section" id="research" aria-labelledby="research-title">
  <div class="section-heading">
    <h2 id="research-title">Research</h2>
  </div>
  <div class="section-content">
    <ul class="research-keywords" aria-label="Research keywords">
      <li>LLM</li>
      <li>Lean</li>
      <li>Post-Training</li>
      <li>AI4Math</li>
    </ul>
    <p class="section-lead">My work bridges large language models and formal mathematics in Lean, aiming to make automated theorem proving, mathematical formalization, and verifiable code generation more reliable and scalable across three connected directions.</p>
    <div class="research-areas">
      <article>
        <h3>Agentic Systems</h3>
        <p>Exploring LLM-based agentic workflows for theorem proving and mathematical formalization, with the goal of supporting mathematical research through reliable, verifiable automation.</p>
      </article>
      <article>
        <h3>Data Synthesis</h3>
        <p>Building scalable post-training data pipelines for autoformalization—combining lifting, augmentation, and expert iteration in <a class="work-ref" href="#pub-atlas">ATLAS</a> with operator-tree-guided neuro-symbolic generation and curriculum learning in <a class="work-ref" href="#pub-dsr">DSR</a>.</p>
      </article>
      <article>
        <h3>Model Evaluation</h3>
        <p>Designing faithful evaluation and diagnostic frameworks for formal outputs, spanning structural metrics (<a class="work-ref" href="#pub-gted">GTED</a>, <a class="work-ref" href="#pub-assess">ASSESS</a>), semantic error rectification (<a class="work-ref" href="#pub-formalrx">FormalRx</a>), and adversarial specification testing (<a class="work-ref" href="#pub-veriscale">VeriScale</a>).</p>
      </article>
    </div>
  </div>
</section>

<section class="home-section" id="publications" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Publications</h2>
  </div>
  <div class="section-content">
    <p class="publication-note"><strong>*</strong> Equal contribution. <strong>†</strong> Corresponding author.</p>

    <article class="publication" id="pub-veriscale">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--main">ICLR 2027</span>
        <span class="publication__topic">Model Evaluation</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2605.22368" target="_blank" rel="noopener noreferrer">VeriScale: Adversarial Test-Suite Scaling for Formal Specification Evaluation</a></h3>
      <p class="publication__authors">Yifan Bai<sup>*</sup>, <strong>Xiaoyang Liu<sup>*</sup></strong>, Zihao Mou, Guihong Wang, Jian Yu, Shuhan Xie, Yantao Li, Yangyu Zhang, Jiashuo Zhang, Jingwei Liang<sup>†</sup>, Tao Luo<sup>†</sup></p>
      <p class="publication__summary">Scales and compresses test suites via adversarial implementations to expose unsound or incomplete formal specifications in Lean 4.</p>
      <p class="publication__links">
        <a href="https://arxiv.org/abs/2605.22368" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://github.com/XiaoyangLiu-sjtu/VeriScale" target="_blank" rel="noopener noreferrer">GitHub</a>
      </p>
    </article>

    <article class="publication" id="pub-dsr">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--main">ICML 2026</span>
        <span class="publication__topic">Data Synthesis</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2604.19000" target="_blank" rel="noopener noreferrer">Decompose, Structure, and Repair: A Neuro-Symbolic Framework for Autoformalization via Operator Trees</a></h3>
      <p class="publication__authors"><strong>Xiaoyang Liu</strong>, Zineng Dong, Yifan Bai, Yantao Li, Yuntian Liu, Tao Luo<sup>†</sup></p>
      <p class="publication__summary">Uses operator-tree decomposition to guide statement autoformalization, paired with targeted Lean repair and curriculum-driven data synthesis.</p>
      <p class="publication__links">
        <a href="https://proceedings.mlr.press/v306/liu26z.html" target="_blank" rel="noopener noreferrer">Official</a>
        <a href="https://arxiv.org/abs/2604.19000" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://github.com/XiaoyangLiu-sjtu/DSR" target="_blank" rel="noopener noreferrer">GitHub</a>
      </p>
    </article>

    <article class="publication" id="pub-formalrx">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--main">ICML 2026</span>
        <span class="publication__topic">Model Evaluation</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2607.04655" target="_blank" rel="noopener noreferrer">FormalRx: Rectify and eXamine Semantic Failures in Autoformalization</a></h3>
      <p class="publication__authors">Haocheng Wang<sup>*</sup>, Baiyu Huang<sup>*</sup>, Yingjia Wan<sup>*</sup>, Xiao Zhu, <strong>Xiaoyang Liu</strong>, Yinya Huang<sup>†</sup>, Zhijiang Guo<sup>†</sup></p>
      <p class="publication__summary">Diagnoses fine-grained semantic mismatches in autoformalized Lean statements and turns error analysis into actionable statement corrections.</p>
      <p class="publication__links">
        <a href="https://proceedings.mlr.press/v306/wang26cg.html" target="_blank" rel="noopener noreferrer">Official</a>
        <a href="https://arxiv.org/abs/2607.04655" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://huggingface.co/collections/LARK-Lab/formalrx" target="_blank" rel="noopener noreferrer">HuggingFace</a>
      </p>
    </article>

    <article class="publication" id="pub-assess">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--main">ICLR 2026</span>
        <span class="publication__topic">Model Evaluation</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2509.22246" target="_blank" rel="noopener noreferrer">ASSESS: A Semantic and Structural Evaluation Framework for Statement Similarity</a></h3>
      <p class="publication__authors"><strong>Xiaoyang Liu<sup>*</sup></strong>, Tao Zhu<sup>*</sup>, Zineng Dong, Yuntian Liu, Qingfeng Guo, Zhaoxuan Liu, Yu Chen, Tao Luo<sup>†</sup></p>
      <p class="publication__summary">Combines semantic alignment with formal structural comparison to more faithfully judge equivalence between autoformalized and reference statements.</p>
      <p class="publication__links">
        <a href="https://proceedings.iclr.cc/paper_files/paper/2026/hash/e85ab050f8b6eb1d6095fba8731842a9-Abstract-Conference.html" target="_blank" rel="noopener noreferrer">Official</a>
        <a href="https://arxiv.org/abs/2509.22246" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://github.com/XiaoyangLiu-sjtu/ASSESS" target="_blank" rel="noopener noreferrer">GitHub</a>
      </p>
    </article>

    <article class="publication" id="pub-atlas">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--main">NeurIPS 2025</span>
        <span class="publication__topic">Data Synthesis</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2502.05567" target="_blank" rel="noopener noreferrer">ATLAS: Autoformalizing Theorems through Lifting, Augmentation, and Synthesis of Data</a></h3>
      <p class="publication__authors"><strong>Xiaoyang Liu</strong>, Kangjie Bao, Jiashuo Zhang, Yunqi Liu, Yu Chen, Yuntian Liu, Yang Jiao<sup>†</sup>, Tao Luo<sup>†</sup></p>
      <p class="publication__summary">Scales theorem autoformalization training data via concept lifting, systematic augmentation, and expert-iteration synthesis for Lean.</p>
      <p class="publication__links">
        <a href="https://proceedings.neurips.cc/paper_files/paper/2025/hash/5159aaee380391c366b27994ed225e4f-Abstract-Conference.html" target="_blank" rel="noopener noreferrer">Official</a>
        <a href="https://arxiv.org/abs/2502.05567" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://github.com/XiaoyangLiu-sjtu/ATLAS" target="_blank" rel="noopener noreferrer">GitHub</a>
      </p>
    </article>

    <article class="publication" id="pub-gted">
      <div class="publication__meta">
        <span class="publication__venue publication__venue--workshop">ICML 2025 · AI4Math Workshop</span>
        <span class="publication__topic">Model Evaluation</span>
      </div>
      <h3><a href="https://arxiv.org/abs/2507.07399" target="_blank" rel="noopener noreferrer">Generalized Tree Edit Distance (GTED): A Faithful Evaluation Metric for Statement Autoformalization</a></h3>
      <p class="publication__authors">Yuntian Liu<sup>*</sup>, Tao Zhu<sup>*</sup>, <strong>Xiaoyang Liu<sup>*</sup></strong>, Yu Chen, Zhaoxuan Liu, Qingfeng Guo, Jiashuo Zhang, Kangjie Bao, Tao Luo<sup>†</sup></p>
      <p class="publication__summary">Introduces a generalized tree-edit-distance metric over formal expression trees to capture both syntactic structure and mathematical equivalence.</p>
      <p class="publication__links">
        <a href="https://openreview.net/forum?id=824rq5iguB" target="_blank" rel="noopener noreferrer">Official</a>
        <a href="https://arxiv.org/abs/2507.07399" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a href="https://github.com/XiaoyangLiu-sjtu/GTED" target="_blank" rel="noopener noreferrer">GitHub</a>
      </p>
    </article>
  </div>
</section>

<section class="home-section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading">
    <h2 id="experience-title">Experience</h2>
  </div>
  <div class="section-content">
    <article class="experience-item">
      <div class="experience-item__header">
        <div>
          <h3>Post-Training Research Intern</h3>
          <p class="experience-item__org">Wizard Intelligence Learning Lab (Will)</p>
        </div>
        <p class="experience-item__meta">Jul 2026 – Present · Shanghai, China</p>
      </div>
    </article>
  </div>
</section>

<footer class="home-footer" id="contact">
  <div class="home-footer__contact">
    <span class="home-footer__name">Xiaoyang Liu</span>
    <a class="home-footer__email" href="mailto:xiaoyang.liu@sjtu.edu.cn">xiaoyang.liu@sjtu.edu.cn</a>
  </div>
  <p class="home-footer__meta">Shanghai, China · Updated December 2026</p>
</footer>
