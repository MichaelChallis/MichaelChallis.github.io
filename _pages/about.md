---
layout: academic
permalink: /
title: Home
redirect_from:
  - /about/
  - /about.html
---

<div class="intro" markdown="1">
<figure class="profile">
  <span class="profile-photo">
    <img src="/images/{{ site.author.avatar }}" alt="{{ site.author.name }}" width="1121" height="1328">
  </span>
  <figcaption>
    <a class="profile-email" href="mailto:{{ site.author.email }}" title="Email {{ site.author.email }}">
      <span class="email-address">{{ site.author.email }}</span>
      <span class="email-label">Email</span>
    </a>
    <a href="/files/Michael_Challis_CV.pdf" target="_blank" rel="noopener noreferrer">CV (PDF)</a>
    <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>
  </figcaption>
</figure>

<script>
  // Keep measuring the address even when a large font requires the shorter label.
  if ('ResizeObserver' in window) {
    const email = document.querySelector('.profile-email');
    const address = email.querySelector('.email-address');
    const observer = new ResizeObserver(() => {
      email.classList.toggle('compact', address.offsetWidth > email.clientWidth);
    });
    observer.observe(email);
    observer.observe(address);
  }
</script>

# {{ site.author.bio }}

I am a fourth-year PhD candidate in Economics at the University of Warwick supervised by <a href="https://www.polemarchakis.org/" target="_blank" rel="noopener noreferrer">Herakles M. Polemarchakis</a>
and <a href="https://sites.google.com/view/daniel-sgroi/home" target="_blank" rel="noopener noreferrer">Daniel Sgroi</a>. I am mainly interested in learning how people make decisions; I study this with observational data, experiments, and theory.

I am a Research Fellow at the <a href="https://warwick.ac.uk/fac/soc/economics/research/centres/creta/" target="_blank" rel="noopener noreferrer">Centre for Research in Economic Theory and its Applications (CRETA)</a>, a Junior Fellow at the <a href="https://warwick.ac.uk/fac/soc/economics/research/centres/cage/about/people/" target="_blank" rel="noopener noreferrer">Centre for Advantage in the Global Economy (CAGE)</a>, and a member of the <a href="https://warwick.ac.uk/fac/soc/economics/research/research-groups/experimental-behavioural-economics/" target="_blank" rel="noopener noreferrer">Experimental and Behavioural Economics Research Group (EBER)</a>.

</div>

{% include research.html %}
