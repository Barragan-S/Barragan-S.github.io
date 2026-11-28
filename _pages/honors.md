---
layout: page
title: Honors & Awards
permalink: /honors/
description: Academic distinctions, competitive scholarships, and recognitions.
nav: true
nav_order: 3
---

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr)); gap: 20px; margin: 30px 0;">
{% assign awards = "SECIHTI Postgraduate Scholarship Abroad|Government of Mexico|September 2025|Competitive scholarship supporting international graduate education.;France Excellence Eiffel Scholarship|Government of France|June 2025|Awarded, opted to pursue graduate studies at Stanford University.;Exportación de Talentos|Juventudes Guanajuato - Government of Guanajuato|2025|Educational funding supporting graduate studies abroad.;Graduate Scholarship|Stanford University||Merit-based graduate funding in Bioengineering.;Outstanding Academic Trajectory Award|Tecnológico de Monterrey|2024|Recognized among the top 1% of students in the School of Engineering and Sciences.;Graduation Representative|Tecnológico de Monterrey|2024|Selected to represent the School of Engineering and Sciences at graduation.;Roberto Rocca Scholarship|Roberto Rocca Education Program|2022–2023|Recognition of academic excellence in engineering.;Academic Talent Scholarship|Tecnológico de Monterrey|2020–2024|Highest institutional merit-scholarship tier." | split: ";" %}
{% for award in awards %}
{% assign item = award | split: "|" %}
<div style="background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-left: 4px solid #F28C28; border-radius: 10px; padding: 24px;">
<div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px;">
<i class="fas fa-award" style="font-size: 26px; color: #F28C28;"></i>
<span style="font-size: 0.85rem; font-weight: 600; color: var(--global-hover-color);">{{ item[2] }}</span>
</div>
<h3 style="font-size: 1.2rem; font-weight: 600;">{{ item[0] }}</h3>
<p style="color: var(--global-theme-color); font-weight: 500;">{{ item[1] }}</p>
<p style="font-size: 0.95rem; margin-bottom: 0;">{{ item[3] }}</p>
</div>
{% endfor %}
</div>
