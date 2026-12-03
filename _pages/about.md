---
permalink: /
title: "Shutong Chen (陈疏桐)"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
I am a Ph.D. candidate in the Department of Engineering at [King’s College London (KCL)](https://www.kcl.ac.uk/), London, United Kingdom, under the supervision of [Prof. Yansha Deng](https://www.kcl.ac.uk/people/yansha-deng), and in collaboration with Toshiba Europe Ltd., where I am co-supervised by [Dr. Adnan Aijaz](https://adnanaijaz.com/) and [Dr. Yichao Jin](https://scholar.google.com/citations?user=prcqwqAAAAAJ&hl=en).

Prior to this, I obtained my Master’s degree in Internet Engineering from [the Department of Electronic and Electrical Engineering at University College London](https://www.ucl.ac.uk/engineering/electronic-electrical-engineering) in 2023 under the supervision of [Prof. Miguel Rio](https://www.ee.ucl.ac.uk/~uczamjr/), and my Bachelor’s degree in Communication Engineering from [the School of Microelectronics and Communication Engineering at Chongqing University](http://www.ccee.cqu.edu.cn/NewEnglish/Home.htm) in 2022 under the supervision of [Prof. Zhengchuan Chen](https://scholar.google.com/citations?user=ZxsMQYgAAAAJ&hl=en).

My research interests include:
- **Goal-oriented Semantic Communications**
- **Digital Twin for Robotics**
- **Large Language Models**
- Age of Information (Previous)

Feel free to drop me an **email (shutong.chen@kcl.ac.uk)** or add me on **Steam (889940925)** if you have any questions (▰˘◡˘▰). 

<h1 id="education" class="home-section-title">Education</h1>

* Ph.D in AI for Wireless Communications, King's College London, 2023.9 - 2027.8 (expected)
* M.S. in Internet Engineering, University College London, 2022.9 - 2023.9
* B.S. in Communication Engineering, Chongqing University, 2018.9 - 2022.6

<h1 id="demo" class="home-section-title">Demo</h1>

<h2 style="margin: 0 0 0.35em; padding: 0; border: 0; font-size: 1em;
           text-align: center; color: color-mix(in srgb, var(--global-text-color) 60%, #666);">
  Task: Fault Detection and Recovery in Mobile Pick-and-Place
</h2>
<video controls playsinline preload="metadata" width="960" height="540"
       style="display: block; width: 100%; height: auto;"
       aria-label="Fault detection and recovery in mobile pick-and-place at 2× speed"
       poster="{{ '/files/robot-demo-2x.jpg' | relative_url }}">
  <source src="{{ '/files/robot-demo-2x.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/files/robot-demo-2x.mp4' | relative_url }}">Download the demo video</a>
</video>

<h1 id="publication" class="home-section-title">Publication</h1>

{% assign papers_all = site.data.papers %}
{% for paper in papers_all %}
<table>
  <tr>
    <td width="280">
      <a href="{{ paper.arxiv }}">
        <img src="{{ paper.image }}" width="270">
      </a>
    </td>
    <td>
      <b>{{ forloop.index }}. {{ paper.title }}</b><br>
      {{ paper.authors }}<br>
      {{ paper.venue }}<br>
      <span style="color:#CC5500">
        <b>{{ paper.tag | split: ":" | first }}</b>:
        <i>{{ paper.tag | split: ":" | last | strip }}</i>
      </span><br>
      <span style="color:green">{{ paper.summary }}</span><br>
      <img src="{{ '/images/pdf.jpg' | relative_url }}" width="12">
      <a href="{{ paper.pdf }}">PDF</a>
      {% if paper.demo %}
        | <img src="{{ '/images/website.png' | relative_url }}" width="12">
        <a href="{{ paper.demo }}">Demo</a>
      {% endif %}
    </td>
  </tr>
</table>
{% endfor %}

  <hr>


<br>
<br>

<script type='text/javascript' id='mapmyvisitors' src='https://mapmyvisitors.com/map.js?cl=080808&w=a&t=tt&d=Kr3JHIfobUwIgjI4JxqkPRYD_sy2RNiE17Mo4HRNhF0&co=ffffff&cmo=3acc3a&cmn=ff5353&ct=808080'></script>
