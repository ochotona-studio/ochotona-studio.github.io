---
layout: page
title: Deletion
icon: fas fa-user-slash
order: 6
permalink: /account-deletion/
policy_languages: true
---

{% assign support_email = site.social.email | default: "by.ochotona@gmail.com" %}
{% assign locales = "ko-KR,en,ja-JP" | split: "," %}
{% for locale in locales %}
{% assign code = locale | split: "-" | first %}
{% assign text = site.data.locales[locale].account_deletion %}

<section id="{{ code }}" lang="{{ code }}" data-policy-title="{{ text.title | escape }}">
  <p>{{ text.intro }}</p>
  <div class="alert alert-info">{{ text.local_data }}</div>
  <div class="row row-cols-1 row-cols-md-2 g-4">
    {% for app in site.data.apps %}
      {% if app.hidden or app.account_deletion_url == nil %}{% continue %}{% endif %}
      {% assign info = app.deletion[code] %}
      {% assign name = info.name | default: app.title %}
      <div class="col">
        <div class="card h-100">
          <div class="card-body d-flex flex-column">
            <h2 class="h4 mt-0">{{ name | escape }}</h2>
            <p>{{ info.description | escape }}</p>
            <div class="mt-auto">
              <a class="btn btn-primary" href="{{ app.account_deletion_url | relative_url }}?lang={{ code }}">{{ text.select | replace: "%app%", name | escape }}</a>
            </div>
          </div>
        </div>
      </div>
    {% endfor %}
  </div>
  <h2>{{ text.retention_title }}</h2>
  <p>{{ text.retention }}</p>
  <h2>{{ text.contact }}</h2>
  <p><a href="mailto:{{ support_email }}">{{ support_email }}</a></p>
</section>

{% endfor %}
