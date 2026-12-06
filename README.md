---
layout: home
permalink: /
title: Data Modeling Hub
---

<style>
.dmh-quick-caller{--navy:#1f3a5f;position:fixed;right:0;top:50%;z-index:1000;transform:translateY(-50%) rotate(180deg);writing-mode:vertical-rl;text-orientation:mixed;display:flex;align-items:center;justify-content:center;border:0;border-radius:0 8px 8px 0;background:var(--navy);color:#fff;padding:.75rem .55rem;box-shadow:-4px 8px 24px rgba(31,58,95,.18);font:800 .78rem/1 -apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;letter-spacing:.12em;text-transform:uppercase;cursor:pointer}
.dmh-quick-caller:hover{background:#2b4d78}
.dmh-quick-caller.is-hidden{transform:translate(110%, -50%) rotate(180deg)}
.dmh-drawer{--navy:#1f3a5f;--muted:#5b6678;--rule:#d9dee7;--amber:#8a5a12;--np:#5a3e8a;position:fixed;top:0;right:0;z-index:1100;width:min(430px,92vw);height:100vh;background:#fff;border-left:1px solid var(--rule);box-shadow:-12px 0 36px rgba(31,58,95,.16);transform:translateX(104%);transition:transform .28s ease;overflow-y:auto;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif}
.dmh-drawer.is-open{transform:translateX(0)}
.dmh-drawer-head{position:sticky;top:0;z-index:2;display:flex;justify-content:space-between;align-items:center;padding:.8rem 1rem;border-bottom:1px solid var(--rule);background:rgba(255,255,255,.96)}
.dmh-drawer-head strong{color:var(--navy);font-size:.78rem;letter-spacing:.12em;text-transform:uppercase}
.dmh-drawer-close{display:grid;width:36px;height:36px;place-items:center;border:1px solid var(--rule);border-radius:50%;background:#fff;color:var(--navy);font-size:1.25rem;line-height:1;cursor:pointer}
.dmh-drawer-close:hover{background:#f1f4f9}
.dmh-drawer-body{padding:1.35rem}
.dmh-drawer-body .eyebrow{color:var(--navy);font-size:.72rem;font-weight:800;letter-spacing:.14em;text-transform:uppercase}
.dmh-drawer-body h2{margin:.55rem 0 .5rem;border:0;padding:0;color:var(--navy);font:700 1.65rem/1.18 Georgia,"Times New Roman",serif}
.dmh-drawer-body p{color:var(--muted);line-height:1.55}
.dmh-drawer-body .labels{display:flex;gap:.45rem;flex-wrap:wrap;margin:.9rem 0}
.dmh-drawer-body .label{border-radius:999px;padding:.22rem .62rem;font-size:.76rem;font-weight:700}
.dmh-drawer-body .unknown{background:#fdf6e7;color:var(--amber);border:1px solid #ecd9ae}
.dmh-drawer-body .provided{background:#f3eefa;color:var(--np);border:1px solid #ddd0f0}
.dmh-drawer-body .applicable{background:#eaeef4;color:#44546a;border:1px solid #d3dae5}
.dmh-drawer-card{margin:1.15rem 0;padding:1rem;border:1px solid var(--rule);border-top:3px solid var(--navy);border-radius:6px;background:#f8fafc}
.dmh-drawer-card strong{display:block;margin-bottom:.25rem;color:var(--navy)}
.dmh-drawer-card span{color:var(--muted);font-size:.9rem}
.dmh-drawer-body a.button{display:inline-flex;align-items:center;justify-content:center;width:100%;gap:.45rem;margin-top:.35rem;border:1px solid var(--navy);border-radius:4px;padding:.68rem .85rem;background:var(--navy);color:#fff;text-decoration:none;font-weight:700}
.dmh-drawer-body a.button:hover{background:#fff;color:var(--navy)}
.dmh-drawer-backdrop{position:fixed;inset:0;z-index:1050;background:rgba(28,38,53,.18);opacity:0;pointer-events:none;transition:opacity .28s ease}
.dmh-drawer-backdrop.is-open{opacity:1;pointer-events:auto}
@media(max-width:720px){.dmh-quick-caller{top:50%;bottom:auto;transform:translateY(-50%) rotate(180deg);padding:.65rem .5rem}.dmh-quick-caller.is-hidden{transform:translate(110%, -50%) rotate(180deg)}.dmh-drawer{width:min(92vw,430px)}}
@media(prefers-reduced-motion:reduce){.dmh-drawer,.dmh-drawer-backdrop{transition:none}}
</style>

<button class="dmh-quick-caller" id="dmhQuickCaller" type="button" aria-controls="dmhQuickDrawer" aria-expanded="false">
  Quick bytes
</button>

<div class="dmh-drawer-backdrop" id="dmhDrawerBackdrop" aria-hidden="true"></div>
<aside class="dmh-drawer" id="dmhQuickDrawer" aria-label="Quick Bytes" aria-hidden="true">
  <div class="dmh-drawer-head">
    <strong>Quick Byte</strong>
    <button class="dmh-drawer-close" id="dmhDrawerClose" type="button" aria-label="Close Quick Byte">×</button>
  </div>
  <div class="dmh-drawer-body">
    <div class="eyebrow">Data Modeling · 7 min read</div>
    <h2>Handling NULLs in Data Models</h2>
    <p>Not every missing value means the same thing. Separate the meaning and give every data gap an owner.</p>
    <div class="labels" aria-label="NULL meanings">
      <span class="label unknown">Unknown</span>
      <span class="label provided">Not provided</span>
      <span class="label applicable">Not applicable</span>
    </div>
    <div class="dmh-drawer-card"><strong>The key insight</strong><span>Keep the fact foreign key valid, then classify the missing dimension value by agreed business rules.</span></div>
    <a class="button" href="{{ '/quick-bytes/handling-nulls/' | relative_url }}">Open the full quick byte <span aria-hidden="true">→</span></a>
    <h2>Bridge Fact Tables</h2>
    <p>Model split payments and split claims at the allocation grain, then preserve claim and payment totals at their own grains.</p>
    <div class="labels" aria-label="Bridge fact concepts">
      <span class="label unknown">One allocation</span>
      <span class="label provided">One claim</span>
      <span class="label applicable">One payment</span>
    </div>
    <div class="dmh-drawer-card"><strong>The key insight</strong><span>Aggregate bridge measures before joining them back to claims or payments, or reporting totals will multiply.</span></div>
    <a class="button" href="{{ '/quick-bytes/bridge-fact-table/' | relative_url }}">Open the bridge fact quick byte <span aria-hidden="true">→</span></a>
  </div>
</aside>

<script>
(function () {
  var caller = document.getElementById('dmhQuickCaller');
  var drawer = document.getElementById('dmhQuickDrawer');
  var backdrop = document.getElementById('dmhDrawerBackdrop');
  var closeButton = document.getElementById('dmhDrawerClose');

  function openDrawer() {
    drawer.classList.add('is-open');
    backdrop.classList.add('is-open');
    caller.classList.add('is-hidden');
    drawer.setAttribute('aria-hidden', 'false');
    caller.setAttribute('aria-expanded', 'true');
    backdrop.setAttribute('aria-hidden', 'false');
    closeButton.focus();
  }

  function closeDrawer() {
    drawer.classList.remove('is-open');
    backdrop.classList.remove('is-open');
    caller.classList.remove('is-hidden');
    drawer.setAttribute('aria-hidden', 'true');
    caller.setAttribute('aria-expanded', 'false');
    backdrop.setAttribute('aria-hidden', 'true');
    caller.focus();
  }

  caller.addEventListener('click', openDrawer);
  closeButton.addEventListener('click', closeDrawer);
  backdrop.addEventListener('click', closeDrawer);
  document.addEventListener('keydown', function (event) {
    if (event.key === 'Escape' && drawer.classList.contains('is-open')) closeDrawer();
  });
})();
</script>

<h1 align="center" style="color:green;"> Welcome to the Data Modeling Hub </h1>

<p align="center" style="color:blue;">
  “Knowledge cannot be taken away from anyone except by obsolescence.”
  ― Dr. A.P.J. Abdul Kalam
</p>

## About

Welcome to the Data Modeling Hub, a space dedicated to helping individuals learn and master the art of data modeling. Whether you're a beginner looking to understand the basics or an experienced professional seeking advanced techniques, you've come to the right place.

## What is Data Modeling?

Data modeling is the process of creating a visual representation of data structures, relationships, and rules to facilitate understanding, communication, and analysis within an organization. It serves as a blueprint for designing databases and applications, ensuring data integrity, efficiency, and alignment with business objectives.

## Why Learn Data Modeling?

- **Improve Decision Making:** Effective data modeling enables informed decision-making by providing insights into complex data relationships and dependencies.
- **Enhance Data Quality:** By defining clear data structures and constraints, data modeling helps maintain data accuracy and consistency.
- **Optimize Performance:** Well-designed data models optimize database performance, reducing query execution times and resource consumption.
- **Facilitate Collaboration:** Data models serve as a common language for stakeholders, promoting collaboration and alignment across teams.

## What You'll Find Here

- **Tutorials:** Step-by-step guides covering the fundamentals of data modeling, from entity-relationship diagrams to normalization techniques.
- **Best Practices:** Tips and best practices for designing efficient, scalable, and maintainable data models.
- **Case Studies:** Real-world examples and case studies demonstrating the application of data modeling principles in various industries.
- **Resources:** Curated resources, books, and tools to further your understanding and skills in data modeling.

## Get Started

Ready to dive into the world of data modeling? Check out the following chapters to begin your journey. Whether you're a beginner or an expert, there's something here for everyone.
  1. [Introduction to data modeling](introduction.md)
  2. [Star schema](star-schema.md)
  3. [Snowflake Schema](snowflake-schema.md)
  4. [Data Vault 2.0](data-vault.md)
  5. [Schema Design Examples](Sample_Data_Models.md)




> © 2024 [atanuconsulting.in](https://www.atanuconsulting.in "Atanu Consulting")  | [LinkedIn](https://www.linkedin.com/in/dasatanu10 "LinkedIn Page") | [email](mailto:atanu10.yt@gmail.com "Send mail")
