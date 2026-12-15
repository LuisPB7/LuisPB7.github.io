---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
redirect_from:
  - /resume
selected_publications:
  - url: /publications/scale/
  - url: /publications/tip-of-the-tongue-llm-reranking/
    venue: SIGIR
  - url: /publications/kale/
    venue: ICTIR
  - url: /publications/neural-reranking-ensembles/
    venue: ECIR
description: "Luís Pedro Borges: research experience, education and technical skills. Ph.D. in progress; seeking research, ML and data roles in Canada and Europe. Canadian IEC Working Holiday approved; permit activation on arrival."
---

**Information Retrieval · Machine Learning · NLP · Neural Search**

Ph.D. **in progress** at Instituto Superior Técnico and Carnegie Mellon University. Based in Lisbon, Portugal.

<div class="opportunity-note" markdown="1">
**Open to jobs and internships in Canada and Europe:** Research Scientist, Data Scientist, Data Engineer, ML Engineer and Search Engineer roles.

**Canadian work authorization:** IEC Working Holiday approved for up to 2 years; work permit activation on arrival. **No employer sponsorship required during the permit period.**
</div>

**Contact:** [{{ site.author.email }}](mailto:{{ site.author.email }}) · [Google Scholar]({{ site.author.googlescholar }}) · [GitHub](https://github.com/{{ site.author.github }})

[Download my two-page résumé (PDF)]({{ '/files/cv.pdf' | relative_url }}).

## Research & Teaching Experience

- **Early Stage Researcher, INESC-ID, Lisbon** · March 2025–present. Distillation methods for small language models in Information Retrieval.
- **Teaching Assistant, Carnegie Mellon University** · January–May 2022. Search Engines course, under Professor Jamie Callan.
- **Junior Researcher, INESC-ID, Lisbon** · March–September 2019 and July–December 2018. String matching for NLP.
- **Visiting Junior Researcher, National Institute of Informatics, Tokyo** · January–April 2019. FEVER fact verification task.
- **Junior Researcher Intern, Priberam, Lisbon** · July–September 2018. OntoNotes 5.0 Named Entity Recognition task.

## Education

**Ph.D. in Language and Information Technologies — in progress**<br>
Instituto Superior Técnico and Carnegie Mellon University · September 2019–present<br>
Dual-degree programme. Advisors: Bruno Martins (IST) and Jamie Callan (CMU). Research in learned sparse retrieval and neural search.

**M.Sc. in Information Systems and Computer Engineering**<br>
Instituto Superior Técnico, University of Lisbon · 2016–2018<br>
Intelligent Systems and Software Engineering. Thesis: *Detecting Fake News Using Deep Neural Networks*, supervised by Bruno Martins and Pável Calado.

**B.Sc. in Information Systems and Computer Engineering**<br>
Instituto Superior Técnico, University of Lisbon · 2013–2016

## Technical Skills

- **Research:** neural passage retrieval, Tip-of-the-Tongue retrieval, knowledge distillation and TREC evaluation.
- **Machine learning:** PyTorch, TensorFlow, Keras, NumPy, SciPy and scikit-learn.
- **Programming:** Python, C, C++ and Java.

## Selected Publications

{% for item in page.selected_publications %}
{% assign paper = site.publications | where: 'permalink', item.url | first %}
- [**{{ paper.title }}**]({{ paper.url | relative_url }})<br>
  {{ paper.authors }} · {% if paper.status == 'accepted' %}Accepted for {{ paper.venue }}{% else %}{{ item.venue | default: paper.venue }} {{ paper.date | date: "%Y" }}{% endif %}
{% endfor %}

[See all publications, papers and available code]({{ '/publications/' | relative_url }}).
