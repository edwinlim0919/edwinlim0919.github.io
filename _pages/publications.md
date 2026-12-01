---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<style>
.pub-intro { font-size: 0.8em; color: #6f777d; margin-bottom: 0.5em; }
.pub-group { margin: 1.8em 0 0.2em; padding-bottom: 0.45em; border-bottom: 1px solid #e5e5e5; font-size: 0.75em; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase; color: #6f777d; }
.pub-card { display: flex; gap: 1.3em; align-items: flex-start; padding: 1.2em 0; border-bottom: 1px solid #f2f3f3; }
.pub-card__img { flex: 0 0 240px; }
.pub-card__img img { display: block; width: 100%; border: 1px solid #e5e5e5; border-radius: 4px; }
.pub-card__body { flex: 1; min-width: 0; }
.pub-card__title { font-size: 1.05em; font-weight: 700; line-height: 1.3; margin-bottom: 0.35em; }
.pub-card__authors { font-size: 0.8em; line-height: 1.5; color: #494e52; }
.pub-card__venue { font-size: 0.8em; margin-top: 0.35em; }
.pub-card__award { display: inline-block; margin-left: 0.6em; padding: 0.05em 0.6em; border-radius: 999px; background: #fdf3d7; color: #7a5b00; font-weight: 700; font-style: normal; }
.pub-card__summary { font-size: 0.8em; line-height: 1.5; color: #494e52; margin-top: 0.55em; }
.pub-card__links { margin-top: 0.7em; }
.pub-card__links a { display: inline-block; margin-right: 0.45em; padding: 0.25em 0.75em; border: 1px solid #cfd4d8; border-radius: 4px; font-size: 0.72em; font-weight: 700; text-decoration: none; }
.pub-card__links a:hover { background: #f2f3f3; }
@media (max-width: 600px) { .pub-card { flex-direction: column; } .pub-card__img { flex-basis: auto; max-width: 340px; } }
</style>

<div class="pub-list">
{% if site.author.googlescholar %}<div class="pub-intro">Also on <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</div>{% endif %}
{% assign pubs = site.publications | sort: "date" | reverse %}
<div class="pub-group">Conference Papers</div>
{% for post in pubs %}{% if post.pubtype == "conference" %}{% include pub-card.html %}{% endif %}{% endfor %}
<div class="pub-group">Thesis</div>
{% for post in pubs %}{% if post.pubtype == "thesis" %}{% include pub-card.html %}{% endif %}{% endfor %}
</div>
