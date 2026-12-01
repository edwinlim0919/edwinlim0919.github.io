---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<style>
.pub-intro { margin-bottom: 0.5em; }
.pub-group { margin: 1.5em 0 0; font-size: 1.563em; font-weight: 700; line-height: 1.2; }
.pub-card { padding: 1.2em 0; border-bottom: 1px solid #f2f3f3; }
.pub-card__title { font-weight: 700; line-height: 1.3; margin-bottom: 0.3em; }
.pub-card__venue { margin-top: 0.3em; }
.pub-card__award { display: inline-block; margin-left: 0.6em; padding: 0 0.6em; border-radius: 999px; background: #fdf3d7; color: #7a5b00; font-size: 0.8em; font-weight: 700; font-style: normal; }
.pub-card__summary { margin-top: 0.5em; }
.pub-card__links { margin-top: 0.6em; }
.pub-card__links a { display: inline-block; margin-right: 0.45em; padding: 0.2em 0.75em; border: 1px solid #cfd4d8; border-radius: 4px; font-size: 0.8em; font-weight: 700; text-decoration: none; }
.pub-card__links a:hover { background: #f2f3f3; }
</style>

<div class="pub-list">
{% if site.author.googlescholar %}<div class="pub-intro">Also on <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</div>{% endif %}
{% assign pubs = site.publications | sort: "date" | reverse %}
<div class="pub-group">Conference Papers</div>
{% for post in pubs %}{% if post.pubtype == "conference" %}{% include pub-card.html %}{% endif %}{% endfor %}
<div class="pub-group">Masters Thesis</div>
{% for post in pubs %}{% if post.pubtype == "thesis" %}{% include pub-card.html %}{% endif %}{% endfor %}
<div class="pub-group">Patents</div>
{% for post in pubs %}{% if post.pubtype == "patent" %}{% include pub-card.html %}{% endif %}{% endfor %}
</div>