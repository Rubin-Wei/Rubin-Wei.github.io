---
permalink: /
title: "Rubin Wei"
excerpt: "Rubin Wei — Research Homepage"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<div class="rubin-home">
  <section class="rubin-hero" id="about">
    <aside class="rubin-profile" aria-label="Rubin Wei profile">
      <div class="rubin-profile__portrait">
        <img src="{{ '/images/profile.png' | relative_url }}" alt="Rubin Wei" width="360" height="360">
      </div>
      <h1 class="rubin-profile__name">Rubin Wei</h1>
      <p class="rubin-profile__caption">Ph.D. Student · SJTU</p>
    </aside>

    <div class="rubin-hero__copy">
      <p class="rubin-hero__lead">
        I’m a second-year Ph.D. student in Computer Science at the
        <a href="https://soai.sjtu.edu.cn/">School of Artificial Intelligence, Shanghai Jiao Tong University (SJTU)</a>,
        advised by Prof. <a href="https://hantek.github.io/">Zhouhan Lin</a> in the
        <a href="https://github.com/LUMIA-Group">Language Understanding and Machine Intelligence Algorithms (LUMIA) Group</a>.
        Previously, I received my B.E. in Information Security from <a href="https://www.whu.edu.cn/">Wuhan University</a>.
      </p>
      <p class="rubin-hero__research">
        I work on <strong>pretraining</strong>, <strong>model architectures</strong>, and <strong>data curation and synthesis</strong> for large language models.
      </p>
    </div>

    <div class="rubin-links" aria-label="Profiles and contact">
      <div class="rubin-email" data-email-contact>
        <button class="rubin-email__trigger" type="button" aria-expanded="false" aria-controls="rubin-email-popover" aria-label="Email Rubin Wei at weirubinn@gmail.com" title="weirubinn@gmail.com">
          <i class="fa-solid fa-envelope" aria-hidden="true"></i>
        </button>
        <div class="rubin-email__popover" id="rubin-email-popover" role="group" aria-label="Email options" hidden>
          <span class="rubin-email__address">weirubinn@gmail.com</span>
          <div class="rubin-email__actions">
            <button class="rubin-email__action rubin-email__copy" type="button" data-email="weirubinn@gmail.com">Copy</button>
            <button class="rubin-email__action rubin-email__send" type="button" data-email="weirubinn@gmail.com">Send Email</button>
          </div>
          <span class="sr-only rubin-email__status" role="status" aria-live="polite"></span>
        </div>
      </div>
      <a href="https://scholar.google.com/citations?user=ryJdVf4AAAAJ&amp;hl=zh-CN" aria-label="Google Scholar" title="Google Scholar"><i class="fa-brands fa-google-scholar" aria-hidden="true"></i></a>
      <a href="https://github.com/Rubin-Wei" aria-label="GitHub" title="GitHub"><i class="fa-brands fa-github" aria-hidden="true"></i></a>
      <a href="https://www.linkedin.com/in/rubin-wei-41122737b/" aria-label="LinkedIn" title="LinkedIn"><i class="fa-brands fa-linkedin-in" aria-hidden="true"></i></a>
      <a href="https://twitter.com/binnn1102" aria-label="X" title="X"><i class="fa-brands fa-x-twitter" aria-hidden="true"></i></a>
      <a href="/images/wechat-qr.jpg" target="_blank" rel="noopener" aria-label="WeChat" title="WeChat"><i class="fa-brands fa-weixin" aria-hidden="true"></i></a>
    </div>

    <div class="research-thread" aria-label="Research interests">
      <article>
        <svg viewBox="0 0 40 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true">
          <path d="M3 6v22h34"/>
          <path d="M7 5c4 15 8 18 29 18V5Z" fill="var(--rubin-blue-soft)" stroke="none"/>
          <path d="M7 5c4 15 8 18 29 18M15 4c3 10 8 12 21 12" />
        </svg>
        <div><strong>Pretraining</strong><p>How can we scale pretraining efficiently as models, datasets, and compute budgets grow?</p></div>
      </article>
      <article>
        <svg viewBox="0 0 40 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true">
          <path d="M11 16h5q4 0 4-4V9q0-3 4-3h5M11 16h5q4 0 4 4v3q0 3 4 3h5"/>
          <rect x="2" y="11" width="10" height="10" rx="2" fill="var(--rubin-blue-soft)"/>
          <rect x="29" y="2" width="8" height="8" rx="1.5"/>
          <rect x="29" y="22" width="8" height="8" rx="1.5"/>
        </svg>
        <div><strong>Model Architectures</strong><p>How can we design language models that predict both tokens and higher-level concepts?</p></div>
      </article>
      <article>
        <svg viewBox="0 0 40 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true">
          <path d="m3 21 17 8 17-8M3 15l17 8 17-8"/>
          <path d="m3 9 17-7 17 7-17 8Z" fill="var(--rubin-blue-soft)"/>
          <path d="m14 9 6-2.5L26 9l-6 2.5Z" fill="currentColor" stroke="none"/>
        </svg>
        <div><strong>LLM Memory</strong><p>How can language models store knowledge in parametric memory and recall it when needed?</p></div>
      </article>
    </div>
  </section>

  <section class="rubin-section rubin-news" id="news">
    <header class="rubin-section__header">
      <h2>News</h2>
    </header>
    <div class="news-list news-list--selected">
      <article class="news-list__opportunity"><time>Open</time><p>I am currently seeking <em>research internship opportunities</em> with <strong>foundation model teams</strong>, especially in pretraining.</p></article>
      <article><time>2026.12</time><p><a href="#memory-decoder-at-scale">Memory Decoder at Scale</a> accepted to <strong class="news-venue news-venue--iclr">ICLR 2027</strong>.</p></article>
      <article><time>2026.12</time><p><a href="#habit-bench">HABIT-Bench</a> accepted to <strong class="news-venue news-venue--iclr">ICLR 2027</strong>.</p></article>
      <article><time>2026.11</time><p><a href="#archspace">ArchSpace</a> released on <strong>arXiv</strong>.</p></article>
      <article><time>2026.10</time><p><a href="#mixture-of-memories">Mixture-of-Memories</a> released on <strong>arXiv</strong>.</p></article>
      <article><time>2026.10</time><p><a href="#deep-fusion-memory">Deep Fusion Memory</a> released on <strong>arXiv</strong>.</p></article>
      <article><time>2026.10</time><p><a href="#habit-bench">HABIT-Bench</a> released on <strong>arXiv</strong>.</p></article>
      <article><time>2026.09</time><p><a href="#ncp-archpreview">NCP-ArchPreview</a> <strong class="news-venue news-venue--report">Technical Report</strong> released.</p></article>
      <article><time>2026.08</time><p><a href="#intern-s2-preview">Intern-S2-Preview</a> <strong class="news-venue news-venue--report">Technical Report</strong> released.</p></article>
      <article><time>2026.07</time><p><a href="#memory-decoder-at-scale">Memory Decoder at Scale</a> released.</p></article>
      <article><time>2026.07</time><p><a href="#memsft">MemSFT</a> released.</p></article>
      <article><time>2026.01</time><p><a href="#mlp-memory">MLP Memory</a> accepted to <strong class="news-venue news-venue--iclr">ICLR 2026</strong>.</p></article>
      <article><time>2025.09</time><p><a href="#memory-decoder">Memory Decoder</a> accepted to <strong class="news-venue news-venue--neurips">NeurIPS 2025</strong>.</p></article>
    </div>
  </section>

  <section class="rubin-section rubin-internship" id="shanghai-ai-lab">
    <header class="rubin-section__header" id="research">
      <h2>Pretraining at <a href="https://www.shlab.org.cn/">Shanghai AI Lab</a></h2>
    </header>
    <p>Since April 2026, I’ve been a research intern and a <strong>core member of the pretraining team</strong>. My main responsibilities include:</p>
    <ul class="internship-work" role="list">
      <li><strong>Curating data and building evaluation sets</strong></li>
      <li><strong>Designing residual connections</strong></li>
      <li><strong>Engram Research</strong></li>
      <li><strong>Scaling Ladder</strong></li>
      <li><strong>Leading large-scale pretraining</strong></li>
      <li><strong>Improving training stability</strong></li>
    </ul>
  </section>

  <section class="rubin-section rubin-work rubin-reports" id="technical-reports">
    <header class="rubin-section__header">
      <h2>Technical Reports</h2>
      <a class="section-jump" href="#publications">Selected Publications</a>
    </header>
    <div class="project-list">
      <article class="project-card project-card--ncp" id="ncp-archpreview">
        <a class="project-card__visual" href="https://arxiv.org/abs/2609.10715" aria-label="Read NCP-ArchPreview on arXiv">
          <span class="project-card__badge project-card__badge--report">Technical Report · 2026</span>
          <img src="{{ '/images/publications/ncp-archpreview-overview.png' | relative_url }}" alt="Overview of the NCP-ArchPreview architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h3><a href="https://arxiv.org/abs/2609.10715"><strong>NCP-ArchPreview</strong> Technical Report: Moving towards Latent Space Language Models through Next Concept Prediction</a></h3>
          <p class="project-card__authors">The Intern-NCP Team, Shanghai AI Laboratory &amp; LUMIA Lab, Shanghai Jiao Tong University</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2609.10715">arXiv</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/collections/ArchSpace-Collection/ncp-archpreview">Hugging Face</a>
            <a class="project-link project-link--code" href="https://github.com/InternLM/lmdeploy">LMDeploy</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/ncp_olmo_eval">Evaluation Code</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--intern" id="intern-s2-preview">
        <a class="project-card__visual" href="https://arxiv.org/abs/2608.13505" aria-label="Read Intern-S2-Preview on arXiv">
          <span class="project-card__badge project-card__badge--report">Technical Report · 2026</span>
          <img src="{{ '/images/publications/intern-s2-memory.svg' | relative_url }}" alt="Memory Decoder extension architecture for Intern-S2-Preview-397B" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h3><a href="https://arxiv.org/abs/2608.13505"><strong>Intern-S2-Preview</strong>: Scientific Agentic Foundation Model</a></h3>
          <p class="project-card__authors">Intern-S2-Preview Team, Shanghai AI Laboratory</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2608.13505">arXiv</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/internlm/Intern-S2-Preview">Hugging Face</a>
          </div>
        </div>
      </article>
    </div>
  </section>

  <section class="rubin-section rubin-work" id="publications">
    <header class="rubin-section__header">
      <h2>Selected Publications</h2>
      <a class="section-jump" href="#technical-reports">Technical Reports</a>
    </header>

    <p class="all-publications">All publications on <a href="https://scholar.google.com/citations?user=ryJdVf4AAAAJ&amp;hl=en">Google Scholar</a>.</p>

    <div class="project-list">
      <h3 class="publication-role">First Author</h3>
      <article class="project-card project-card--scale" id="memory-decoder-at-scale">
        <a class="project-card__visual" href="https://rubin-wei.github.io/memory-decoder-at-scale/" aria-label="Open the Memory Decoder at Scale project page">
          <span class="project-card__badge project-card__badge--iclr">ICLR 2027</span>
          <img src="{{ '/images/publications/memory-decoder-scale-overview.png' | relative_url }}" alt="Training and inference overview for Memory Decoder at Scale" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2607.27919"><strong>Memory Decoder at Scale</strong>: A Pretrained, Parametric Long-Term Memory</a></h4>
          <p class="project-card__authors"><strong>Rubin Wei</strong>, Jiaqi Cao, Jiarui Wang, Junming Zhang, Qipeng Guo, Bowen Zhou, Zhouhan Lin</p>
          <p class="project-card__venue">International Conference on Learning Representations (ICLR), 2027</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2607.27919">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/MemoryDecoder-at-Scale">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/collections/Rubin-Wei/memorydecoder-at-scale">Hugging Face</a>
            <a class="project-link project-link--web" href="https://rubin-wei.github.io/memory-decoder-at-scale/">Webpage</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--dfm" id="deep-fusion-memory">
        <a class="project-card__visual" href="https://arxiv.org/abs/2610.25100" aria-label="Read Deep Fusion Memory on arXiv">
          <span class="project-card__badge project-card__badge--preprint">arXiv · 2026</span>
          <img src="{{ '/images/publications/deep-fusion-memory-overview.png' | relative_url }}" alt="Overview of the Deep Fusion Memory architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2610.25100"><strong>Deep Fusion Memory</strong>: A Chunk-Level Parametric Memory for Large Language Models</a></h4>
          <p class="project-card__authors"><strong><a href="https://openreview.net/profile?id=~Rubin_Wei1">Rubin Wei</a></strong><sup>1</sup>, <a href="https://openreview.net/profile?id=~Siyuan_Sun3">Siyuan Sun</a><sup>2</sup>, <a href="https://openreview.net/profile?id=~Hao_Sun51">Hao Sun</a><sup>3</sup>, <a href="https://openreview.net/profile?id=~Yuliang_Liu5">Yuliang Liu</a><sup>4</sup>, <a href="https://openreview.net/profile?id=~Xiang_Shi9">Xiang Shi</a><sup>5</sup>, <a href="https://openreview.net/profile?id=~Jiarui_Wang10">Jiarui Wang</a><sup>1</sup>, <a href="https://openreview.net/profile?id=~Junming_Zhang2">Junming Zhang</a><sup>1</sup>, <a href="https://openreview.net/profile?id=~Zhouhan_Lin1">Zhouhan Lin</a><sup>1</sup></p>
          <p class="project-card__venue">arXiv preprint, 2026</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2610.25100">arXiv</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--mlp" id="mlp-memory">
        <a class="project-card__visual" href="https://arxiv.org/abs/2508.01832" aria-label="Read MLP Memory on arXiv">
          <span class="project-card__badge project-card__badge--iclr">ICLR 2026</span>
          <img src="{{ '/images/publications/mlp-memory-overview.png' | relative_url }}" alt="Overview of the MLP Memory architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2508.01832"><strong>MLP Memory</strong>: A Retriever-Pretrained Memory for Large Language Models</a></h4>
          <p class="project-card__authors"><strong>Rubin Wei</strong>*, Jiaqi Cao*, Jiarui Wang, Jushi Kai, Qipeng Guo, Bowen Zhou, Zhouhan Lin</p>
          <p class="project-card__venue">International Conference on Learning Representations (ICLR), 2026</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2508.01832">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/MLPMemory">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/collections/Rubin-Wei/mlpmemory">Hugging Face</a>
          </div>
          <p class="project-card__note">* Equal Contribution</p>
        </div>
      </article>

      <h3 class="publication-role">Co-author</h3>
      <article class="project-card project-card--habit" id="habit-bench">
        <a class="project-card__visual" href="https://arxiv.org/abs/2610.24520" aria-label="Read HABIT-Bench on arXiv">
          <span class="project-card__badge project-card__badge--iclr">ICLR 2027</span>
          <img src="{{ '/images/publications/habit-bench-overview.png' | relative_url }}" alt="Overview of the HABIT-Bench framework" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2610.24520"><strong>HABIT-Bench</strong>: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory</a></h4>
          <p class="project-card__authors">Junming Zhang, <strong>Rubin Wei</strong>, Xu Cheng, Hao Sun, Jiarui Wang, Ruoxi Cheng, Xiquan Wang, Peisong Wu, Mingsong Chen, Zhouhan Lin</p>
          <p class="project-card__venue">International Conference on Learning Representations (ICLR), 2027</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2610.24520">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/habit-bench/">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/datasets/hollyming/HABIT-Bench">Hugging Face</a>
            <a class="project-link project-link--web" href="https://hollyming.github.io/habit-bench-site/">Webpage</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--archspace" id="archspace">
        <a class="project-card__visual" href="https://www.archspace.live/" aria-label="Open the ArchSpace project page">
          <span class="project-card__badge project-card__badge--preprint">arXiv · 2026</span>
          <img src="{{ '/images/publications/archspace-overview.png' | relative_url }}" alt="ArchSpace workflow: compare architectures across compute budgets, then validate them with longer training" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2611.17332"><strong>ArchSpace</strong>: Recording, Reviewing, and Referencing LLM Architecture Research</a></h4>
          <p class="project-card__authors">Jie Wang, Tong Zhu, Jiahao Kuang, Zhe Xu, Mowen Ruan, Yunkai Chai, Yuliang Liu, Dehong Zheng, <strong>Rubin Wei</strong>, Yu Cheng, Bowen Zhou, Tao Ji, Zhouhan Lin, Qi Zhang</p>
          <p class="project-card__venue">arXiv preprint, 2026</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2611.17332">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/InternLM/archspace">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/ArchSpace-Collection">Hugging Face</a>
            <a class="project-link project-link--web" href="https://www.archspace.live/">Webpage</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--mom" id="mixture-of-memories">
        <a class="project-card__visual" href="https://arxiv.org/abs/2610.25425" aria-label="Read Mixture-of-Memories on arXiv">
          <span class="project-card__badge project-card__badge--preprint">arXiv · 2026</span>
          <img src="{{ '/images/publications/mixture-of-memories-overview.png' | relative_url }}" alt="Overview of the Mixture-of-Memories architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2610.25425"><strong>Mixture-of-Memories</strong>: Low-Overhead Language Modeling with Modular Knowledge Injection</a></h4>
          <p class="project-card__authors">Yifan Lu, <strong>Rubin Wei</strong>, Ziyun Zou, Junhong Liang, Haolin Yang, Xinlin Zhuang, Abhijit Das, Adinath Madhavrao Dukre, Shadab Khan, Zhouhan Lin, Imran Razzak</p>
          <p class="project-card__venue">arXiv preprint, 2026</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2610.25425">arXiv</a>
          </div>
        </div>
      </article>

      <article class="project-card project-card--memsft" id="memsft">
        <a class="project-card__visual" href="https://arxiv.org/abs/2607.25614" aria-label="Read MemSFT on arXiv">
          <span class="project-card__badge project-card__badge--preprint">Preprint · 2026</span>
          <img src="{{ '/images/publications/memsft-overview.svg' | relative_url }}" alt="Overview of the MemSFT architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2607.25614"><strong>MemSFT</strong>: Mitigating Alignment Tax with an External Parametric Memory</a></h4>
          <p class="project-card__authors">Jiarui Wang*, Xiang Shi*, Jiaqi Cao, <strong>Rubin Wei</strong>, Xiquan Wang, Hao Sun, Jingzhi Wang, Zhiqi Yang, Qipeng Guo, Bowen Zhou, Zhouhan Lin</p>
          <p class="project-card__venue">Preprint, 2026</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2607.25614">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/MemSFT">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/collections/Jiarui-Wang/memsft">Hugging Face</a>
          </div>
          <p class="project-card__note">* Equal Contribution</p>
        </div>
      </article>

      <article class="project-card project-card--decoder" id="memory-decoder">
        <a class="project-card__visual" href="https://arxiv.org/abs/2508.09874" aria-label="Read Memory Decoder on arXiv">
          <span class="project-card__badge project-card__badge--neurips">NeurIPS 2025</span>
          <img src="{{ '/images/publications/memory-decoder-overview.png' | relative_url }}" alt="Overview of the Memory Decoder architecture" loading="lazy">
        </a>
        <div class="project-card__copy">
          <h4><a href="https://arxiv.org/abs/2508.09874"><strong>Memory Decoder</strong>: A Pretrained, Plug-and-Play Memory for Large Language Models</a></h4>
          <p class="project-card__authors">Jiaqi Cao*, Jiarui Wang*, <strong>Rubin Wei</strong>, Qipeng Guo, Kai Chen, Bowen Zhou, Zhouhan Lin</p>
          <p class="project-card__venue">Annual Conference on Neural Information Processing Systems (NeurIPS), 2025</p>
          <div class="project-card__links">
            <a class="project-link project-link--paper" href="https://arxiv.org/abs/2508.09874">arXiv</a>
            <a class="project-link project-link--code" href="https://github.com/LUMIA-Group/MemoryDecoder">Code</a>
            <a class="project-link project-link--hf" href="https://huggingface.co/collections/Clover-Hill/memorydecoder">Hugging Face</a>
          </div>
          <p class="project-card__note">* Equal Contribution</p>
        </div>
      </article>
    </div>
  </section>
</div>
