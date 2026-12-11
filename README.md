<svg width="850" height="190" viewBox="0 0 850 190" xmlns="http://w3.org">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0f172a">
        <animate attributeName="stop-color" values="#0f172a;#1e1b4b;#0f172a" dur="8s" repeatCount="indefinite" />
      </stop>
      <stop offset="50%" stop-color="#312e81">
        <animate attributeName="stop-color" values="#312e81;#4c1d95;#312e81" dur="8s" repeatCount="indefinite" />
      </stop>
      <stop offset="100%" stop-color="#0f172a">
        <animate attributeName="stop-color" values="#0f172a;#1e3a8a;#0f172a" dur="8s" repeatCount="indefinite" />
      </stop>
    </linearGradient>
  </defs>

  <!-- Animated Gradient Background -->
  <rect width="850" height="190" rx="14" fill="url(#bgGrad)" />

  <!-- Subtle Floating Orbs -->
  <circle cx="90" cy="45" r="45" fill="#6366f1" opacity="0.15">
    <animate attributeName="cy" values="45;60;45" dur="5s" repeatCount="indefinite" />
  </circle>
  <circle cx="760" cy="145" r="60" fill="#38bdf8" opacity="0.12">
    <animate attributeName="cy" values="145;125;145" dur="6s" repeatCount="indefinite" />
  </circle>

  <!-- Main Name & Title -->
  <text x="425" y="75" text-anchor="middle" font-family="Segoe UI, Helvetica, Arial, sans-serif" font-size="38" font-weight="700" fill="#ffffff" letter-spacing="1">
    Gargi Barman
  </text>
  <text x="425" y="108" text-anchor="middle" font-family="Segoe UI, Helvetica, Arial, sans-serif" font-size="17" font-weight="500" fill="#c7d2fe">
    M.Tech Computer Science &amp; Engineering @ VIT
  </text>

  <!-- Role 1 -->
  <text x="425" y="148" text-anchor="middle" font-family="Consolas, Monaco, monospace" font-size="15" font-weight="600" fill="#38bdf8" opacity="0">
    &gt; Full-Stack Web &amp; Mobile Developer_
    <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.05;0.28;0.33;1" dur="9s" repeatCount="indefinite" />
  </text>

  <!-- Role 2 -->
  <text x="425" y="148" text-anchor="middle" font-family="Consolas, Monaco, monospace" font-size="15" font-weight="600" fill="#38bdf8" opacity="0">
    &gt; Machine Learning &amp; NLP Researcher_
    <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.33;0.38;0.61;0.66;1" dur="9s" repeatCount="indefinite" />
  </text>

  <!-- Role 3 -->
  <text x="425" y="148" text-anchor="middle" font-family="Consolas, Monaco, monospace" font-size="15" font-weight="600" fill="#38bdf8" opacity="0">
    &gt; UI/UX Designer &amp; System Architect_
    <animate attributeName="opacity" values="0;0;1;1;0" keyTimes="0;0.66;0.71;0.95;1" dur="9s" repeatCount="indefinite" />
  </text>
</svg>
