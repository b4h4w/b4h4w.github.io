---
layout: default
title: b4h4w | OSINT & Cyber Threat Intelligence
description: Personal site of Rustom – OSINT, CTI, digital investigations and operational security.
---

<section class="hero">
  <div class="whoami">$ whoami</div>
  <h1>b4h4w</h1>
  <p class="tagline">Infosec Novice · Cyber Threat Intelligence · Hardware Hobbyists</p>
  
  <p>
    Lifelong learner in cybersecurity with a primary focus on Cyber Threat Intelligence (CTI). I previously worked as a financial crime analyst for one of Europe’s largest fintechs, 
    where I developed specialized expertise in open-source intelligence (OSINT), Anti-Money Laundering/Counter-Terrorist Financing (AML/CTF), Know Your Customer/Business (KYC/KYB), 
    and Enhanced Due Diligence (EDD). Combined with broader IT experience, this background provides me with a distinctive perspective on the cybercrime landscape.
  </p>
  <p>
    Driven by a passion for knowledge-sharing, I maintain a blog exploring open-source investigations, 
    operational security strategies, information security and general ITs.
  </p>
</section>

<section>
  <h2>Blog</h2>
  <p style="color var (--text-muted); margin-bottom: 1.5rem;">
    Join me on an insightful journey into open-source intelligence, operational security, computer security, and general IT.
  </p>
  <div class="cards">

    <div class="card">
      <h3>Chrome Extension Scareware Abusing Affiliate Program: Mapping the infrastructure and its mechanism with OSINT and AI</h3>
      <p>On August 12, Palo Alto Networks’ Unit 42 published a report on malicious browser extensions that lure users into downloading a browser through an affiliate program.</p>
      <a href="https://medium.com/@b4h4w/chrome-extension-scareware-abusing-affiliate-programs-mapping-the-infrastructure-and-its-mechanism-1d87df8a5760" target="_blank" rel="noopener">Read More →</a>
    </div>

    <div class="card">
      <h3>Build your local cybersecurity homelab for free with Wazuh. (Part 1)</h3>
      <p>This guide will set you up to be ready for exploring most of the attack scenarios in the Wazuh proof of concept guide and learn what defense through integration you can use against them.</p>
      <a href="https://medium.com/the-first-digit/build-your-local-cybersecurity-homelab-for-free-with-wazuh-part-1-7f6f31e41f6a" target="_blank" rel="noopener">Read More →</a>
    </div>

    <div class="card">
      <h3>The power of observation and search engines</h3>
      <p>Geolocating Images (TryHackMe CTF Challenge) without using reverse image search engines</p>
      <a href="https://medium.com/the-first-digit/the-power-of-observation-and-search-engine-d1425e1fbd4b" target="_blank" rel="noopener">Read More →</a>
    </div>

  </div>
  <a href="https://medium.com/@b4h4w" class="btn" target="_blank" rel="noopener">Find out more</a>
</section>

<section>
  <h2>Subscribe to my Medium newsletter</h2>
  <p style="color: var(--text-muted); margin-bottom: 1rem;">
    Get notified via email whenever I publish a new story on Medium.
  </p>
  <a href="https://medium.com/@b4h4w/subscribe" class="btn" target="_blank" rel="noopener">Subscribe →</a>
</section>

<section>
  <h2>Homelab</h2>
  <p style="color: var(--text-muted); margin-bottom: 1.5rem;">
    {% include homelab.md %}
  </p>  
  <div class="homelab-image">
    <img
       src="{{ '/assets/images/Current_homelab_with_SOAR.drawio.png' | relative_url }}"
       alt="Homelab diagram: Windows Server 2022, Windows 10 Client, OPNsense Firewall, Kali Linux, Windows 11, ChromeOS, MacOS, Tails, GNS3 VM, OpenWRT"
       loading="lazy"
    >
  </div>
</section>

<section>
  <h2>My Approach to AI</h2>
  <p style="color: var(--text-muted); margin-bottom: 1.5rem;">
    I treat AI as a practical research and problem-solving partner, not a black box. When I’m exploring or trying to solve something, I start with a clear search on Obsidian local instance, 
     move on to online AI models (Grok, ChatGPT, etc.) whenever the documentation feels incomplete or does not exist (yet). Then I actually apply what I’ve learned, test it in a controlled 
     virtual machine, and adjust based on whether it works. The cycle is simple and intentional: check if already documented → researh with different AIs when needed → verify → test → apply →
     refine and document again. It keeps the whole process grounded, transparent, and always getting a little better.
  </p>  
  <div class="homelab-image">
    <img
       src="{{ '/assets/images/My_Approach_to_AI_with_Ollama.drawio_refine.png' | relative_url }}"
       alt="My Current approach to AI"
       loading="lazy"
    >
  </div>
</section>

<section>
  <h2>Links & Socials</h2>
<!-- Removing Box design <idiv class="contact-box"> -->
    <div class="social-icons">
      <a href="https://x.com/_b4h4w" target="_blank" rel="noopener" title="X / Twitter" aria-label="X / Twitter">
        <img src="{{ '/assets/images/icons/X.png' | relative_url }}" alt="X / Twitter">
      </a>
      <a href="https://medium.com/@b4h4w" target="_blank" rel="noopener" title="Medium" aria-label="Medium">
        <img src="{{ '/assets/images/icons/medium.png' | relative_url }}" alt="Medium">
      </a>
      <a href="https://github.com/b4h4w" target="_blank" rel="noopener" title="GitHub" aria-label="GitHub">
        <img src="{{ '/assets/images/icons/github.svg' | relative_url }}" alt="GitHub">
      </a>
      <a href="https://www.credential.net/profile/rustomiiicatinoy/wallet" target="_blank" rel="noopener" title="Accredible" aria-label="Accredible">
        <img src="{{ '/assets/images/icons/Accredible.png' | relative_url }}" alt="Accredible">
      </a>
      <a href="https://start.me/p/7PmogA/osint" target="_blank" rel="noopener" title="StartMe" aria-label="StartMe">
        <img src="{{ '/assets/images/icons/StartMe.png' | relative_url }}" alt="StartMe">
      </a>
    </div>
<!--  </div> -->
</section>

<section>
  <h2>Public Key</h2>
  <div class="key-box">
    <p style="margin-bottom: 1rem; color: var(--text-muted);">
      Use my public key to encrypt your message. Let's exchange public keys for secure communication.
    </p>
    <details class="pgp-details">
      <summary>Show / Hide PGP Public Key</summary>
      <pre>-----BEGIN PGP PUBLIC KEY BLOCK-----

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
=5izM
-----END PGP PUBLIC KEY BLOCK-----</pre>
    </details>
  </div>
</section>
