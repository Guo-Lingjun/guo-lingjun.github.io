---
layout: archive
title: "About Me"
permalink: /
author_profile: false
# List publication record paths in the order they should appear on the homepage.
selected_publications:
  - _publications/2025-progressive-sampling
  - _publications/2026-local-linearly
  - _publications/2026-quadratic-penalty
---

<div class="academic-intro">
  <img class="academic-intro__photo" src="{{ '/images/headshot.png' | relative_url }}" alt="Portrait of Lingjun Guo">
  <div class="academic-intro__text">
    <h1>Lingjun Guo</h1>
    <p>Ph.D. Candidate in Industrial and Systems Engineering<br>
    <a href="https://www.lehigh.edu/">Lehigh University</a><br>
    Bethlehem, Pennsylvania, USA<br>
    Email: <a href="mailto:lig423@lehigh.edu">lig423@lehigh.edu</a><br>
    <a href="/cv/">Curriculum Vitae</a></p>
  </div>
</div>

---

## Short Bio

I am a Ph.D. candidate in the Department of Industrial and Systems Engineering at Lehigh University, advised by Professor Frank E. Curtis and Professor Daniel P. Robinson. My research focuses on designing theoretically rigorous and computationally efficient algorithms for continuous, smooth, stochastic constrained optimization. I am particularly interested in methods that use sampled function values and gradients efficiently, with applications in machine learning and scientific computing.

Before joining Lehigh, I received an M.Eng. in Industrial and Operations Engineering from the University of Michigan, Ann Arbor, and a B.S. in Applied Mathematics from Fudan University.

I am a student member of the [OptML Lab](https://optml.lehigh.edu).

---

## Research Interests

- Nonlinear and nonconvex optimization
- Stochastic constrained optimization
- Stochastic first-order methods
- Optimization for machine learning
- Optimization in scientific and engineering applications

---

## Education

- **Ph.D. in Industrial and Systems Engineering**, Lehigh University, current
- **M.Eng. in Industrial and Operations Engineering**, University of Michigan, Ann Arbor, 2023
- **B.S. in Applied Mathematics**, Fudan University, 2020

---

## Selected Publications

<ul>
{% for publication_path in page.selected_publications %}
  {% assign post = site.publications | where: "path", publication_path | first %}
  {% if post %}
  <li><a href="{% if post.paperurl %}{{ post.paperurl }}{% else %}{{ post.url | relative_url }}{% endif %}">{{ post.title | escape }}</a>{% if post.status %} — {{ post.status | escape }}{% endif %}{% if post.award %}; <strong>{{ post.award | replace_first: "Winner, ", "winner of the " | escape }}</strong>{% endif %}.</li>
  {% endif %}
{% endfor %}
</ul>

See the full [Publications and Presentations](/publications/) page.

---

## Skills & Interests

- **Technical:** Python, MATLAB, LaTeX.
- **Languages:** Mandarin Chinese (including Sichuan dialect).
- **Outside research:** Cooking — especially braised pork ribs, sweet-and-sour pork ribs, and braised pork rice — and making Moka coffee. Still learning!

---

## Contact

Email: [lig423@lehigh.edu](mailto:lig423@lehigh.edu)  
[Google Scholar](https://scholar.google.com/citations?user=4dZktB4AAAAJ&hl=en) · [GitHub](https://github.com/Guo-Lingjun) · [Curriculum Vitae](/cv/)
