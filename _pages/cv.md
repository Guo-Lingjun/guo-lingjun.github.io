---
layout: archive
title: ""
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D. Candidate in Industrial and Systems Engineering, Lehigh University,
  * Dissertation committee: Frank Curtis, Daniel Robinson, Akwum Onwunta, [George Lan](https://sites.gatech.edu/guanghui-lan/)
* M.Eng. in IOE, University of Michigan, Ann Arbor, 2023
  * Advisor: [Salar Fattahi](https://fattahi.engin.umich.edu/) 
* B.S. in Applied Mathematics, Fudan University, 2020
  
<!-- 
Work experience
======
* Feb, 2022 -- Nov, 2022: Research Intern (Unpaid)
  * University of Michigan, Ann Arbor
  * Topic: 
  * Supervisor: Jianhao Ma, Salar Fattahi

* 2020 -- 2021: Research Intern (Unpaid)
  * Fudan University
  * Topic: 
  * Supervisor: Rujun Jiang, Xudong Li
-->

Skills
======
* Latex, MATLAB, Python, Mandarin (Sichuan dialect)
* Cooking
  * Braised Pork Ribs（红烧排骨）
  * Sweet and Sour Pork Ribs（糖醋排骨）
  * Braised Rice with Pork and Soy Sauce（卤肉饭）
  * Making good Moka coffee
  * still learning!

Publications
======
<ul class="compact-academic-list">
{% for post in site.publications reversed %}
  {% include compact-publication.html %}
{% endfor %}
</ul>

Presentations
======
<ul class="compact-academic-list">
{% for post in site.talks reversed %}
  {% include compact-talk.html %}
{% endfor %}
</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Disclaimer
======

