---
title: Members
nav:
  order: 2
  tooltip:
---

<!-- # {% include icon.html icon="fa-solid fa-users" %}People -->

# Members

We are allways looking for new students and researchers to join our group! Drop us a line to know more.

{% include section.html %}

{% include list.html data="members" component="portrait" filter="role == 'pi' and group != 'alumni'" sort_by="joined"%}
{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alumni'" sort_by="joined"%}
{% include list.html data="members" component="portrait" filter="role == 'msc' and group != 'alumni'" sort_by="joined"%}


<div class="photo-grid">
  {% include figure.html image="images/members/2024-05-05-lab2market.jpg" width="100%" %}
  {% include figure.html image="images/members/2026-12-14-christmas-lunch-2.jpg" width="100%" %}
</div>


{% include section.html %}
## Alumni (since 2021)
<div class="alumni-grid">
  {% assign alumni_members = site.members | where: "group", "alumni" | sort: "left" | reverse %}
  {% for member in alumni_members %}
    {% include portrait.html
      name=member.name
      image=member.image
      role=member.role
      description=member.description
      left=member.left
      aliases=member.aliases
      links=member.links
      style="tiny"
    %}
  {% endfor %}
</div>

