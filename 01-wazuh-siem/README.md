<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wazuh SIEM Home Lab</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@400;500;600&display=swap">
<style>
  /* Layout: a console-style single column. Header, tab bar, one panel at a time. */
  :root {
    --bg: #f3f6f8;
    --surface: #ffffff;
    --ink: #13202b;
    --muted: #566877;
    --line: #d5dee5;
    --accent: #0a6a88;
    --accent-soft: #dcf0f6;
    --ok: #17784a;
    --ok-soft: #dff3e8;
    --warn: #8f5200;
    --warn-soft: #fbeccf;
    --bad: #a8261d;
    --bad-soft: #fbe0dd;
    --code-bg: #101c26;
    --code-fg: #d3e3ee;
    --code-dim: #7f97a8;
    --font-body: "IBM Plex Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
    --font-mono: "IBM Plex Mono", ui-monospace, "Cascadia Mono", Consolas, monospace;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #0c141b; --surface: #131f29; --ink: #e5edf3; --muted: #92a4b3; --line: #243441;
      --accent: #52c4e2; --accent-soft: #12303b;
      --ok: #55d08c; --ok-soft: #123324; --warn: #f0b45a; --warn-soft: #3a2a0e;
      --bad: #ff8a80; --bad-soft: #3d1815;
      --code-bg: #0a1219; --code-fg: #d3e3ee; --code-dim: #6f8798;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #0c141b; --surface: #131f29; --ink: #e5edf3; --muted: #92a4b3; --line: #243441;
    --accent: #52c4e2; --accent-soft: #12303b;
    --ok: #55d08c; --ok-soft: #123324; --warn: #f0b45a; --warn-soft: #3a2a0e;
    --bad: #ff8a80; --bad-soft: #3d1815;
    --code-bg: #0a1219; --code-fg: #d3e3ee; --code-dim: #6f8798;
    color-scheme: dark;
  }

  * { box-sizing: border-box; }
  html { -webkit-text-size-adjust: 100%; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font: 400 16px/1.6 var(--font-body);
    padding-block: 0 4rem;
  }
  .wrap {
    max-width: 880px;
    margin-inline: auto;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
  }
  h1, h2, h3 { line-height: 1.2; text-wrap: balance; margin: 0; }
  h1 { font-size: clamp(1.9rem, 5vw, 2.6rem); font-weight: 600; letter-spacing: -0.01em; }
  h2 { font-size: 1.4rem; font-weight: 600; }
  h3 { font-size: 1.05rem; font-weight: 600; }
  p { margin: 0 0 1rem; max-width: 68ch; }
  a { color: var(--accent); }
  code, kbd { font-family: var(--font-mono); font-size: 0.88em; }
  :not(pre) > code { background: var(--accent-soft); color: var(--ink); padding: 0.1em 0.35em; border-radius: 3px; }
  :focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  .label { font: 500 0.72rem/1 var(--font-mono); text-transform: uppercase; letter-spacing: 0.1em; color: var(--muted); }

  /* Header */
  header { padding-block: 2.5rem 1.5rem; }
  .topline { display: flex; justify-content: space-between; align-items: center; gap: 1rem; margin-bottom: 1.25rem; }
  .status { display: inline-flex; align-items: center; gap: 0.5rem; font: 500 0.78rem/1 var(--font-mono); color: var(--ok); }
  .dot { width: 9px; height: 9px; border-radius: 50%; background: var(--ok); box-shadow: 0 0 0 3px var(--ok-soft); }
  .theme-btn {
    font: 500 0.78rem/1 var(--font-mono); color: var(--muted); background: transparent;
    border: 1px solid var(--line); border-radius: 4px; padding: 0.5rem 0.7rem; cursor: pointer;
  }
  .theme-btn:hover { color: var(--ink); border-color: var(--muted); }
  .lede { font-size: 1.1rem; color: var(--muted); margin: 0.9rem 0 0; max-width: 60ch; }

  /* Tabs */
  .tabbar { position: sticky; top: 0; z-index: 5; background: var(--bg); border-bottom: 1px solid var(--line); }
  .tabs { display: flex; gap: 0.25rem; overflow-x: auto; scrollbar-width: none; }
  .tabs::-webkit-scrollbar { display: none; }
  .tab {
    flex: 0 0 auto; background: none; border: 0; border-bottom: 3px solid transparent;
    padding: 0.85rem 0.9rem 0.7rem; font: 500 0.95rem var(--font-body); color: var(--muted); cursor: pointer;
  }
  .tab:hover { color: var(--ink); }
  .tab[aria-selected="true"] { color: var(--ink); border-bottom-color: var(--accent); }
  .panel { padding-block: 2rem 1rem; }
  .panel[hidden] { display: none; }
  .panel > h2 { margin-bottom: 0.4rem; }
  .panel > .sub { color: var(--muted); margin-bottom: 1.5rem; }

  /* Overview */
  .facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 0.75rem; margin: 1.5rem 0; }
  .fact { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; padding: 0.9rem 1rem; min-width: 0; }
  .fact .v { font: 500 1.35rem/1.2 var(--font-mono); margin-top: 0.45rem; overflow-wrap: anywhere; }
  .fact .n { color: var(--muted); font-size: 0.85rem; margin-top: 0.2rem; }
  .flow { display: grid; gap: 0.75rem; margin-top: 1.5rem; }
  .flow-item { display: grid; grid-template-columns: 6.5rem 1fr; gap: 1rem; align-items: baseline; padding-top: 0.75rem; border-top: 1px solid var(--line); }
  .flow-item .label { padding-top: 0.2rem; }
  .flow-item p { margin: 0; }
  @media (max-width: 520px) { .flow-item { grid-template-columns: 1fr; gap: 0.25rem; } }

  /* Architecture */
  .diagram { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; padding: 0.5rem; overflow-x: auto; }
  .diagram svg { display: block; width: 100%; min-width: 560px; height: auto; }
  .node rect { fill: var(--bg); stroke: var(--line); stroke-width: 1.5; transition: stroke 0.15s, fill 0.15s; }
  .node text { fill: var(--ink); font: 500 13px var(--font-body); pointer-events: none; }
  .node text.sm { fill: var(--muted); font: 400 11px var(--font-mono); }
  .node { cursor: pointer; }
  .node:hover rect { stroke: var(--muted); }
  .node.on rect { stroke: var(--accent); fill: var(--accent-soft); stroke-width: 2; }
  .edge line.vis { stroke: var(--muted); stroke-width: 1.75; stroke-dasharray: 5 4; transition: stroke 0.15s; }
  .edge line.hit { stroke: transparent; stroke-width: 18; }
  .edge text { fill: var(--muted); font: 400 11px var(--font-mono); pointer-events: none; }
  .edge { cursor: pointer; }
  .edge.on line.vis { stroke: var(--accent); stroke-width: 2.5; }
  .edge.on text { fill: var(--accent); }
  @media (prefers-reduced-motion: no-preference) { .edge.on line.vis { animation: flow 1s linear infinite; } }
  @keyframes flow { to { stroke-dashoffset: -9; } }
  .detail { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; padding: 1.1rem 1.25rem; margin-top: 0.75rem; }
  .detail h3 { margin-bottom: 0.4rem; }
  .detail p { margin-bottom: 0.75rem; }
  .detail dl { display: grid; grid-template-columns: max-content 1fr; gap: 0.35rem 1rem; margin: 0; }
  .detail dt { color: var(--muted); font: 500 0.78rem/1.9 var(--font-mono); text-transform: uppercase; letter-spacing: 0.06em; }
  .detail dd { margin: 0; font-family: var(--font-mono); font-size: 0.9rem; overflow-wrap: anywhere; }
  .hint { color: var(--muted); font-size: 0.88rem; margin: 0.6rem 0 0; }

  /* Steps */
  .progress { display: flex; align-items: center; gap: 1rem; margin-bottom: 1.25rem; }
  .bar { flex: 1; height: 8px; background: var(--line); border-radius: 4px; overflow: hidden; }
  .bar > i { display: block; height: 100%; background: var(--accent); width: 0; transition: width 0.3s; }
  .progress .count { font: 500 0.85rem var(--font-mono); white-space: nowrap; }
  .step { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; margin-bottom: 0.6rem; }
  .step-head { display: flex; align-items: flex-start; gap: 0.85rem; padding: 0.9rem 1rem; }
  .step-head input { width: 1.2rem; height: 1.2rem; margin-top: 0.2rem; accent-color: var(--accent); flex: 0 0 auto; cursor: pointer; }
  .step-head .t { flex: 1; min-width: 0; }
  .step-head .t strong { display: block; font-weight: 500; }
  .step-head .t span { color: var(--muted); font-size: 0.9rem; }
  .step.done .t strong { text-decoration: line-through; text-decoration-color: var(--muted); color: var(--muted); }
  .step.todo { border-style: dashed; }
  .toggle { background: none; border: 1px solid var(--line); border-radius: 4px; color: var(--muted); font: 500 0.78rem var(--font-mono); padding: 0.4rem 0.6rem; cursor: pointer; flex: 0 0 auto; }
  .toggle:hover { color: var(--ink); border-color: var(--muted); }
  .step-body { padding: 0 1rem 1rem 3.05rem; }
  .step-body[hidden] { display: none; }
  @media (max-width: 520px) { .step-body { padding-left: 1rem; } }

  /* Code */
  .code { position: relative; margin: 0.6rem 0 0; border-radius: 5px; background: var(--code-bg); }
  .code .cap { display: flex; justify-content: space-between; align-items: center; padding: 0.45rem 0.5rem 0.45rem 0.85rem; border-bottom: 1px solid rgba(255,255,255,0.08); }
  .code .cap span { font: 400 0.72rem var(--font-mono); color: var(--code-dim); }
  .code button { font: 500 0.72rem var(--font-mono); color: var(--code-fg); background: rgba(255,255,255,0.08); border: 0; border-radius: 3px; padding: 0.3rem 0.55rem; cursor: pointer; }
  .code button:hover { background: rgba(255,255,255,0.16); }
  .code pre { margin: 0; padding: 0.8rem 0.85rem; overflow-x: auto; color: var(--code-fg); font: 400 0.84rem/1.6 var(--font-mono); }

  /* Problems */
  .filters { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-bottom: 1rem; }
  .chip { background: var(--surface); border: 1px solid var(--line); color: var(--muted); border-radius: 999px; padding: 0.35rem 0.8rem; font: 500 0.82rem var(--font-body); cursor: pointer; }
  .chip[aria-pressed="true"] { background: var(--accent); border-color: var(--accent); color: #fff; }
  :root[data-theme="dark"] .chip[aria-pressed="true"], :root:not([data-theme="light"]) .chip[aria-pressed="true"] { color: #06222b; }
  @media (prefers-color-scheme: light) { :root:not([data-theme="dark"]) .chip[aria-pressed="true"] { color: #fff; } }
  details.problem { background: var(--surface); border: 1px solid var(--line); border-radius: 6px; margin-bottom: 0.6rem; }
  details.problem summary { cursor: pointer; padding: 0.9rem 1rem; list-style: none; display: flex; gap: 0.8rem; align-items: baseline; }
  details.problem summary::-webkit-details-marker { display: none; }
  details.problem summary::before { content: "+"; font: 500 1.1rem var(--font-mono); color: var(--muted); width: 1rem; flex: 0 0 auto; }
  details.problem[open] summary::before { content: "\2212"; }
  details.problem summary .ttl { flex: 1; min-width: 0; font-weight: 500; }
  .tag { font: 500 0.68rem/1 var(--font-mono); text-transform: uppercase; letter-spacing: 0.08em; padding: 0.3rem 0.5rem; border-radius: 3px; background: var(--accent-soft); color: var(--accent); flex: 0 0 auto; }
  .pbody { padding: 0 1rem 1rem 2.8rem; display: grid; gap: 0.85rem; }
  @media (max-width: 520px) { .pbody { padding-left: 1rem; } }
  .pbody .row .label { display: block; margin-bottom: 0.3rem; }
  .pbody .row p { margin: 0; }
  .pair { display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; }
  .pair > div { min-width: 0; }
  .pair .label.bad { color: var(--bad); }
  .pair .label.good { color: var(--ok); }
  @media (max-width: 680px) { .pair { grid-template-columns: 1fr; } }

  /* Screenshots */
  .shots { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1rem; }
  figure { margin: 0; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; overflow: hidden; min-width: 0; }
  figure .img { background: var(--bg); min-height: 150px; display: grid; place-items: center; }
  figure img { display: block; max-width: 100%; height: auto; }
  figure .missing { padding: 2rem 1rem; text-align: center; color: var(--muted); font: 400 0.85rem var(--font-mono); }
  figcaption { padding: 0.8rem 1rem 1rem; font-size: 0.92rem; }
  figcaption strong { display: block; font-weight: 500; margin-bottom: 0.2rem; }
  figcaption span { color: var(--muted); }

  /* Next */
  .next { display: grid; gap: 0.75rem; }
  .next-item { background: var(--surface); border: 1px dashed var(--line); border-radius: 6px; padding: 0.9rem 1rem; }
  .next-item h3 { margin-bottom: 0.25rem; }
  .next-item p { margin: 0; color: var(--muted); font-size: 0.95rem; }

  footer { margin-top: 3rem; padding-top: 1.25rem; border-top: 1px solid var(--line); color: var(--muted); font-size: 0.85rem; }
  footer p { margin: 0 0 0.35rem; }
</style>
</head>
<body>

<div class="wrap">
  <header>
    <div class="topline">
      <span class="status"><span class="dot"></span>Agent active · API online</span>
      <button class="theme-btn" id="themeBtn" type="button" aria-label="Switch colour theme">Theme: auto</button>
    </div>
    <h1>Wazuh SIEM Home Lab</h1>
    <p class="lede">A working SIEM on a 4 GB laptop. An old HP Pavilion runs the Wazuh server and a Raspberry Pi 4 reports to it as an agent.</p>
  </header>
</div>

<div class="tabbar">
  <div class="wrap">
    <div class="tabs" role="tablist" aria-label="Project sections">
      <button class="tab" role="tab" id="tab-overview" aria-controls="p-overview" data-tab="overview">Overview</button>
      <button class="tab" role="tab" id="tab-architecture" aria-controls="p-architecture" data-tab="architecture">Architecture</button>
      <button class="tab" role="tab" id="tab-steps" aria-controls="p-steps" data-tab="steps">Build steps</button>
      <button class="tab" role="tab" id="tab-problems" aria-controls="p-problems" data-tab="problems">Problems solved</button>
      <button class="tab" role="tab" id="tab-screenshots" aria-controls="p-screenshots" data-tab="screenshots">Screenshots</button>
      <button class="tab" role="tab" id="tab-next" aria-controls="p-next" data-tab="next">Next</button>
    </div>
  </div>
</div>

<main class="wrap">

  <!-- OVERVIEW -->
  <section class="panel" id="p-overview" role="tabpanel" aria-labelledby="tab-overview">
    <h2>Goal</h2>
    <p class="sub">Build a working SIEM on low-spec hardware, then use it to detect real attacks from my own lab.</p>
    <p>A SIEM collects logs from many machines in one place, checks them against detection rules and raises alerts. This project builds that on the hardware I already own. The server is a 2013-era laptop with 4 GB of RAM, which is below Wazuh's recommended minimum, so most of the work was making it run reliably.</p>

    <div class="facts">
      <div class="fact"><div class="label">Server</div><div class="v">4 GB</div><div class="n">HP Pavilion 15, i5-4200U</div></div>
      <div class="fact"><div class="label">Agents</div><div class="v">1 active</div><div class="n">Raspberry Pi 4</div></div>
      <div class="fact"><div class="label">Indexer heap</div><div class="v">1 GB</div><div class="n">capped from the default</div></div>
      <div class="fact"><div class="label">Wazuh</div><div class="v">4.14.12</div><div class="n">server and agent match</div></div>
    </div>

    <h3>How the pieces fit</h3>
    <div class="flow">
      <div class="flow-item"><span class="label">Collect</span><p>The Wazuh agent on the Pi reads its system and authentication logs and watches files for changes.</p></div>
      <div class="flow-item"><span class="label">Send</span><p>The agent forwards events to the manager on the HP over TCP port 1514.</p></div>
      <div class="flow-item"><span class="label">Analyse</span><p>The manager decodes each event and matches it against its rules. Matches become alerts with a severity level.</p></div>
      <div class="flow-item"><span class="label">Search</span><p>The indexer stores alerts and the dashboard lets me search and filter them in a browser.</p></div>
    </div>
  </section>

  <!-- ARCHITECTURE -->
  <section class="panel" id="p-architecture" role="tabpanel" aria-labelledby="tab-architecture" hidden>
    <h2>Architecture</h2>
    <p class="sub">Select a device or a connection to see what it does.</p>

    <div class="diagram">
      <svg id="archSvg" viewBox="0 0 720 330" role="img" aria-label="Network diagram: the Raspberry Pi sends agent events to the HP Wazuh server. The work PC opens the dashboard on the HP. The HP connects to the Wi-Fi router.">
        <g class="edge" data-id="e-agent" tabindex="0" role="button" aria-label="Agent connection">
          <line class="vis" x1="210" y1="75" x2="285" y2="150"/>
          <line class="hit" x1="210" y1="75" x2="285" y2="150"/>
          <text x="86" y="138">events · TCP 1514</text>
        </g>
        <g class="edge" data-id="e-dash" tabindex="0" role="button" aria-label="Dashboard connection">
          <line class="vis" x1="510" y1="75" x2="435" y2="150"/>
          <line class="hit" x1="510" y1="75" x2="435" y2="150"/>
          <text x="470" y="138">dashboard · HTTPS 443</text>
        </g>
        <g class="edge" data-id="e-wifi" tabindex="0" role="button" aria-label="Wi-Fi link">
          <line class="vis" x1="360" y1="200" x2="360" y2="255"/>
          <line class="hit" x1="360" y1="200" x2="360" y2="255"/>
          <text x="372" y="233">Wi-Fi · wlo1</text>
        </g>

        <g class="node" data-id="n-pi" tabindex="0" role="button" aria-label="Raspberry Pi 4">
          <rect x="30" y="20" width="180" height="70" rx="6"/>
          <text x="46" y="48">Raspberry Pi 4</text>
          <text class="sm" x="46" y="70">Wazuh agent</text>
        </g>
        <g class="node" data-id="n-pc" tabindex="0" role="button" aria-label="Work PC">
          <rect x="510" y="20" width="180" height="70" rx="6"/>
          <text x="526" y="48">Work PC</text>
          <text class="sm" x="526" y="70">browser</text>
        </g>
        <g class="node" data-id="n-hp" tabindex="0" role="button" aria-label="HP Pavilion Wazuh server">
          <rect x="270" y="130" width="180" height="70" rx="6"/>
          <text x="286" y="158">HP Pavilion 15</text>
          <text class="sm" x="286" y="180">Wazuh server</text>
        </g>
        <g class="node" data-id="n-rt" tabindex="0" role="button" aria-label="Wi-Fi router">
          <rect x="270" y="255" width="180" height="60" rx="6"/>
          <text x="286" y="281">Wi-Fi router</text>
          <text class="sm" x="286" y="300">192.168.1.1</text>
        </g>
      </svg>
    </div>
    <div class="detail" id="archDetail" aria-live="polite"></div>
    <p class="hint">Port 55000 (the manager API) is only used between the dashboard and the manager on the HP itself.</p>
  </section>

  <!-- STEPS -->
  <section class="panel" id="p-steps" role="tabpanel" aria-labelledby="tab-steps" hidden>
    <h2>Build steps</h2>
    <p class="sub">Tick a step when you finish it. Progress is saved in this browser.</p>
    <div class="progress">
      <div class="bar" role="progressbar" aria-label="Steps completed" aria-valuemin="0" aria-valuemax="100" id="barOuter"><i id="barFill"></i></div>
      <span class="count" id="barCount"></span>
    </div>
    <div id="stepList"></div>
  </section>

  <!-- PROBLEMS -->
  <section class="panel" id="p-problems" role="tabpanel" aria-labelledby="tab-problems" hidden>
    <h2>Problems solved</h2>
    <p class="sub">Four things went wrong. Each entry shows what I saw, why it happened and what fixed it.</p>
    <div class="filters" id="filters" role="group" aria-label="Filter problems"></div>
    <div id="problemList"></div>
  </section>

  <!-- SCREENSHOTS -->
  <section class="panel" id="p-screenshots" role="tabpanel" aria-labelledby="tab-screenshots" hidden>
    <h2>Screenshots</h2>
    <p class="sub">Evidence from the running lab.</p>
    <div class="shots">
      <figure>
        <div class="img">
          <img src="images/agent-active.png" alt="Wazuh dashboard agent summary showing one active agent running Raspbian and no disconnected agents" loading="lazy">
        </div>
        <figcaption><strong>Pi agent active</strong><span>One agent, status Active, OS raspbian, group default.</span></figcaption>
      </figure>
      <figure>
        <div class="img">
          <img src="images/api-online.png" alt="Wazuh dashboard API connections table with the default API entry showing Online" loading="lazy">
        </div>
        <figcaption><strong>Manager API online</strong><span>Host 127.0.0.1, port 55000, user wazuh-wui, version 4.14.12.</span></figcaption>
      </figure>
    </div>
    <p class="hint">Save the two images as <code>images/agent-active.png</code> and <code>images/api-online.png</code> next to this file.</p>
  </section>

  <!-- NEXT -->
  <section class="panel" id="p-next" role="tabpanel" aria-labelledby="tab-next" hidden>
    <h2>What I am doing next</h2>
    <p class="sub">The SIEM collects logs. The next projects test whether it catches anything.</p>
    <div class="next">
      <div class="next-item"><h3>SSH brute force detection</h3><p>Run repeated failed logins from a Kali VM against the Pi, then find the alerts in Threat Hunting and map them to MITRE ATT&amp;CK.</p></div>
      <div class="next-item"><h3>Windows and Ubuntu target VMs</h3><p>Put targets on an isolated VirtualBox internal network and install agents that report to the HP.</p></div>
      <div class="next-item"><h3>Custom detection rules</h3><p>Write at least five rules, for example a new admin user or suspicious PowerShell use.</p></div>
      <div class="next-item"><h3>Suricata and Pi-hole on the Pi</h3><p>Add network and DNS visibility and forward the logs to Wazuh.</p></div>
    </div>
  </section>

  <footer>
    <p>Hardware: HP Pavilion 15 (i5-4200U, 4 GB RAM) and Raspberry Pi 4. Software: Ubuntu Server 24.04, Raspberry Pi OS, Wazuh 4.14.12.</p>
    <p>Credentials, Wi-Fi details and install archives are not part of this repository.</p>
  </footer>
</main>

<script>
(function () {
  "use strict";

  /* ---------- helpers ---------- */
  function el(tag, attrs, children) {
    var e = document.createElement(tag);
    if (attrs) Object.keys(attrs).forEach(function (k) {
      if (k === "text") e.textContent = attrs[k];
      else if (k === "class") e.className = attrs[k];
      else e.setAttribute(k, attrs[k]);
    });
    (children || []).forEach(function (c) { if (c) e.appendChild(c); });
    return e;
  }
  function store(key, val) {
    try { if (val === undefined) return localStorage.getItem(key); localStorage.setItem(key, val); } catch (e) {}
    return null;
  }
  function codeBlock(caption, text) {
    var pre = el("pre", null, [el("code", { text: text })]);
    var btn = el("button", { type: "button", text: "Copy" });
    btn.addEventListener("click", function () {
      function done() { btn.textContent = "Copied"; setTimeout(function () { btn.textContent = "Copy"; }, 1400); }
      function fallback() {
        var r = document.createRange(); r.selectNodeContents(pre);
        var s = window.getSelection(); s.removeAllRanges(); s.addRange(r);
        btn.textContent = "Selected";
        setTimeout(function () { btn.textContent = "Copy"; }, 1400);
      }
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done, fallback);
      } else fallback();
    });
    return el("div", { class: "code" }, [
      el("div", { class: "cap" }, [el("span", { text: caption }), btn]),
      pre
    ]);
  }

  /* ---------- theme ---------- */
  var themeBtn = document.getElementById("themeBtn");
  var themes = ["auto", "light", "dark"];
  var themeIdx = Math.max(0, themes.indexOf(store("lab-theme") || "auto"));
  function applyTheme() {
    var t = themes[themeIdx];
    if (t === "auto") document.documentElement.removeAttribute("data-theme");
    else document.documentElement.setAttribute("data-theme", t);
    themeBtn.textContent = "Theme: " + t;
  }
  themeBtn.addEventListener("click", function () {
    themeIdx = (themeIdx + 1) % themes.length;
    store("lab-theme", themes[themeIdx]);
    applyTheme();
  });
  applyTheme();

  /* ---------- tabs (hash routed) ---------- */
  var tabs = Array.prototype.slice.call(document.querySelectorAll(".tab"));
  var names = tabs.map(function (t) { return t.dataset.tab; });
  function show(name, focus) {
    if (names.indexOf(name) < 0) name = "overview";
    tabs.forEach(function (t) {
      var on = t.dataset.tab === name;
      t.setAttribute("aria-selected", on ? "true" : "false");
      t.tabIndex = on ? 0 : -1;
      document.getElementById("p-" + t.dataset.tab).hidden = !on;
      if (on && focus) t.focus();
    });
  }
  tabs.forEach(function (t, i) {
    t.addEventListener("click", function () { location.hash = t.dataset.tab; });
    t.addEventListener("keydown", function (e) {
      var d = e.key === "ArrowRight" ? 1 : e.key === "ArrowLeft" ? -1 : 0;
      if (!d) return;
      e.preventDefault();
      location.hash = names[(i + d + names.length) % names.length];
    });
  });
  window.addEventListener("hashchange", function () { show(location.hash.slice(1), true); });
  show(location.hash.slice(1), false);

  /* ---------- architecture ---------- */
  var info = {
    "n-hp": {
      title: "HP Pavilion 15: Wazuh server",
      text: "Runs the whole Wazuh stack on a laptop with 4 GB of RAM. The indexer heap is capped at 1 GB and the lid-close action is set to ignore so it keeps running shut.",
      facts: [["OS", "Ubuntu Server 24.04"], ["CPU / RAM", "i5-4200U / 4 GB"], ["Address", "192.168.1.100 (static, Wi-Fi)"], ["Services", "wazuh-manager, wazuh-indexer, wazuh-dashboard"]]
    },
    "n-pi": {
      title: "Raspberry Pi 4: agent",
      text: "A monitored endpoint. The agent collects logs, checks file integrity and sends events to the manager. This is also the first machine I attack in the detection write-up.",
      facts: [["OS", "Raspberry Pi OS 64-bit, booted from a USB drive"], ["Agent", "wazuh-agent 4.14.12"], ["Reports to", "192.168.1.100"], ["Status", "Active"]]
    },
    "n-pc": {
      title: "Work PC: control desk",
      text: "Used only to open the dashboard and to SSH into the other machines. No lab tools or targets run on it.",
      facts: [["Reaches", "https://192.168.1.100"], ["Login", "admin"], ["Also used for", "GitHub write-ups"]]
    },
    "n-rt": {
      title: "Wi-Fi router",
      text: "Provides the gateway and DNS. The HP connects over Wi-Fi, so the unmanaged switch is not part of this setup.",
      facts: [["Address", "192.168.1.1"], ["Role", "Default gateway and DNS"], ["Subnet", "192.168.1.0/24"]]
    },
    "e-agent": {
      title: "Agent to manager",
      text: "The agent first enrols with the manager, then keeps a connection open and sends events through it.",
      facts: [["Enrolment", "TCP 1515"], ["Events", "TCP 1514"], ["Direction", "Pi to HP"], ["Version rule", "Agent must not be newer than the server"]]
    },
    "e-dash": {
      title: "Dashboard access",
      text: "The dashboard is served by the HP over HTTPS with a self-signed certificate, so the browser shows a warning that is expected in a lab.",
      facts: [["Port", "TCP 443"], ["Direction", "Work PC to HP"], ["Internal API", "Dashboard to manager on 127.0.0.1:55000"]]
    },
    "e-wifi": {
      title: "Wi-Fi link",
      text: "The Ethernet port has no cable, so the server uses the wlo1 Wi-Fi interface with a static address set in Netplan. A cable would be more stable for a server.",
      facts: [["Interface", "wlo1"], ["Config", "Netplan, static address"], ["Gateway", "192.168.1.1"]]
    }
  };
  var detail = document.getElementById("archDetail");
  var items = Array.prototype.slice.call(document.querySelectorAll("#archSvg [data-id]"));
  function select(id) {
    items.forEach(function (g) { g.classList.toggle("on", g.dataset.id === id); });
    var d = info[id];
    detail.textContent = "";
    detail.appendChild(el("h3", { text: d.title }));
    detail.appendChild(el("p", { text: d.text }));
    var dl = el("dl");
    d.facts.forEach(function (f) { dl.appendChild(el("dt", { text: f[0] })); dl.appendChild(el("dd", { text: f[1] })); });
    detail.appendChild(dl);
  }
  items.forEach(function (g) {
    g.addEventListener("click", function () { select(g.dataset.id); });
    g.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") { e.preventDefault(); select(g.dataset.id); }
    });
  });
  select("n-hp");

  /* ---------- steps ---------- */
  var steps = [
    {
      id: "s1", done: true, title: "Install Ubuntu Server and set a static IP",
      note: "Netplan on the Wi-Fi interface. Replace the placeholders with your own values.",
      code: ["/etc/netplan/00-installer-config.yaml (placeholders)",
"network:\n  version: 2\n  wifis:\n    wlo1:\n      dhcp4: no\n      addresses:\n        - 192.168.1.100/24\n      routes:\n        - to: default\n          via: 192.168.1.1\n      nameservers:\n        addresses: [192.168.1.1, 1.1.1.1]\n      access-points:\n        \"YOUR_WIFI_NAME\":\n          password: \"YOUR_WIFI_PASSWORD\""],
      extra: ["Apply safely (rolls back after 120 s if you lose the connection)", "sudo chmod 600 /etc/netplan/00-installer-config.yaml\nsudo netplan try"]
    },
    {
      id: "s2", done: true, title: "Install Wazuh all-in-one with the hardware check skipped",
      note: "The installer wants 4 GB of RAM and refuses to run on slightly less. The -i flag ignores the check.",
      code: ["Run on the HP, inside tmux", "sudo apt install tmux -y\ntmux\ncurl -sO https://packages.wazuh.com/4.14/wazuh-install.sh\nsudo bash ./wazuh-install.sh -a -i"]
    },
    {
      id: "s3", done: true, title: "Cap the indexer heap at 1 GB",
      note: "Min and max are the same value so the heap never resizes under memory pressure.",
      code: ["/etc/wazuh-indexer/jvm.options", "-Xms1024m\n-Xmx1024m"],
      extra: ["Apply", "sudo systemctl restart wazuh-indexer"]
    },
    {
      id: "s4", done: true, title: "Install the agent on the Pi and confirm it shows Active",
      note: "Replace HP_IP with the server address. The dashboard Agents page should list the Pi as Active within a minute.",
      code: ["Run on the Pi", "curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg\necho \"deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main\" | sudo tee /etc/apt/sources.list.d/wazuh.list\nsudo apt-get update\nsudo WAZUH_MANAGER=\"HP_IP\" apt-get install wazuh-agent\nsudo systemctl daemon-reload\nsudo systemctl enable --now wazuh-agent"]
    },
    {
      id: "s5", done: false, title: "Run an SSH brute-force test against the Pi",
      note: "From a Kali VM, fail several logins on purpose, then find the alerts in Threat Hunting.",
      code: ["Run from Kali, against the Pi only", "for i in 1 2 3 4 5 6; do ssh wronguser@PI_IP; done"]
    },
    {
      id: "s6", done: false, title: "Write up the detection with screenshots",
      note: "Terminal and alert side by side, the rule that fired and the MITRE ATT&CK technique it maps to."
    }
  ];
  var saved = {};
  try { saved = JSON.parse(store("lab-steps") || "{}") || {}; } catch (e) { saved = {}; }
  var list = document.getElementById("stepList");
  var barFill = document.getElementById("barFill");
  var barCount = document.getElementById("barCount");
  var barOuter = document.getElementById("barOuter");

  function updateProgress() {
    var n = steps.filter(function (s) { return s.done; }).length;
    var pct = Math.round(n / steps.length * 100);
    barFill.style.width = pct + "%";
    barOuter.setAttribute("aria-valuenow", pct);
    barCount.textContent = n + " of " + steps.length + " done";
  }
  steps.forEach(function (s) {
    if (Object.prototype.hasOwnProperty.call(saved, s.id)) s.done = !!saved[s.id];
    var cb = el("input", { type: "checkbox", id: "chk-" + s.id, "aria-label": "Mark done: " + s.title });
    cb.checked = s.done;
    var head = el("div", { class: "step-head" }, [cb, el("div", { class: "t" }, [el("strong", { text: s.title }), el("span", { text: s.note })])]);
    var card = el("div", { class: "step " + (s.done ? "done" : "todo") }, [head]);
    if (s.code) {
      var body = el("div", { class: "step-body" }, [codeBlock(s.code[0], s.code[1])]);
      if (s.extra) body.appendChild(codeBlock(s.extra[0], s.extra[1]));
      body.hidden = true;
      var tg = el("button", { type: "button", class: "toggle", "aria-expanded": "false", text: "Commands" });
      tg.addEventListener("click", function () {
        body.hidden = !body.hidden;
        tg.setAttribute("aria-expanded", body.hidden ? "false" : "true");
      });
      head.appendChild(tg);
      card.appendChild(body);
    }
    cb.addEventListener("change", function () {
      s.done = cb.checked;
      card.className = "step " + (s.done ? "done" : "todo");
      saved[s.id] = s.done;
      store("lab-steps", JSON.stringify(saved));
      updateProgress();
    });
    list.appendChild(card);
  });
  updateProgress();

  /* ---------- problems ---------- */
  var problems = [
    {
      cat: "Install", title: "The installer refused to run",
      saw: "ERROR: Your system does not meet the recommended minimum hardware requirements of 4Gb of RAM and 2 CPU cores.",
      why: "Part of the 4 GB is reserved by the integrated graphics and kernel, so the laptop reports slightly less than 4 GB. The check is a safety margin, not a hard limit.",
      fix: "Re-run the installer with -i to skip the check, then cap the indexer heap so the machine stays stable.",
      code: ["Install", "sudo bash ./wazuh-install.sh -a -i"]
    },
    {
      cat: "Install", title: "mkswap said /swapfile is mounted",
      saw: "error: /swapfile is mounted; will not make swapspace",
      why: "Ubuntu Server had already created and activated a swap file during installation, so creating a second one failed.",
      fix: "Check the existing swap and keep it, or turn it off, resize it and turn it back on. The /etc/fstab line already exists, so do not add another.",
      code: ["Check and resize", "swapon --show\nsudo swapoff /swapfile\nsudo fallocate -l 4G /swapfile\nsudo chmod 600 /swapfile\nsudo mkswap /swapfile\nsudo swapon /swapfile"]
    },
    {
      cat: "Dashboard", title: "Could not select any API entry",
      saw: "The dashboard loaded, but the API connection table showed the default entry as Offline.",
      why: "The dashboard was configured correctly (127.0.0.1, port 55000). The manager API behind it was not answering, which is a risk on a machine with this little memory.",
      fix: "Check the manager and the port, then restart the services in order: indexer, manager, dashboard. After the restart the entry showed Online and the Pi showed Active.",
      code: ["Diagnose and restart", "sudo systemctl status wazuh-manager --no-pager\nsudo ss -tlnp | grep 55000\nsudo systemctl restart wazuh-indexer\nsleep 60\nsudo systemctl restart wazuh-manager\nsleep 30\nsudo systemctl restart wazuh-dashboard"]
    },
    {
      cat: "Network", title: "No internet after setting the static IP",
      saw: "wlo1: <NO-CARRIER,...> state DOWN, with no IP address and no connection.",
      why: "The Netplan file had indentation mistakes. The settings were not nested under wlo1, address was misspelled (it must be addresses), and the list items had no space after the dash. Netplan ignored the Wi-Fi block, so the card never joined the network.",
      fix: "Rewrite the file with correct nesting, run netplan try, and read the netplan-wpa-wlo1 log until it shows CTRL-EVENT-CONNECTED.",
      pair: [
        ["Before (broken)", "wlo1:\ndhcp4: no\naddress:\n    -192.168.1.100/24\nroutes:\n    -to: default\n    via: 192.168.1.1"],
        ["After (fixed)", "wlo1:\n  dhcp4: no\n  addresses:\n    - 192.168.1.100/24\n  routes:\n    - to: default\n      via: 192.168.1.1"]
      ],
      code: ["Verify", "sudo netplan try\nsudo journalctl -u netplan-wpa-wlo1 -n 20 --no-pager\nip a show wlo1\nping -c 3 1.1.1.1"]
    }
  ];
  var cats = ["All"].concat(problems.reduce(function (a, p) { if (a.indexOf(p.cat) < 0) a.push(p.cat); return a; }, []));
  var active = "All";
  var filters = document.getElementById("filters");
  var plist = document.getElementById("problemList");

  function row(label, text) {
    return el("div", { class: "row" }, [el("span", { class: "label", text: label }), el("p", { text: text })]);
  }
  function renderProblems() {
    plist.textContent = "";
    problems.filter(function (p) { return active === "All" || p.cat === active; }).forEach(function (p) {
      var body = el("div", { class: "pbody" }, [row("What I saw", p.saw), row("Why it happened", p.why), row("The fix", p.fix)]);
      if (p.pair) {
        var a = el("div", null, [el("span", { class: "label bad", text: p.pair[0][0] }), codeBlock("yaml", p.pair[0][1])]);
        var b = el("div", null, [el("span", { class: "label good", text: p.pair[1][0] }), codeBlock("yaml", p.pair[1][1])]);
        body.appendChild(el("div", { class: "pair" }, [a, b]));
      }
      if (p.code) body.appendChild(codeBlock(p.code[0], p.code[1]));
      var d = el("details", { class: "problem" }, [
        el("summary", null, [el("span", { class: "ttl", text: p.title }), el("span", { class: "tag", text: p.cat })]),
        body
      ]);
      plist.appendChild(d);
    });
  }
  cats.forEach(function (c) {
    var b = el("button", { type: "button", class: "chip", "aria-pressed": c === active ? "true" : "false", text: c });
    b.addEventListener("click", function () {
      active = c;
      Array.prototype.forEach.call(filters.children, function (x) { x.setAttribute("aria-pressed", x === b ? "true" : "false"); });
      renderProblems();
    });
    filters.appendChild(b);
  });
  renderProblems();

  /* ---------- screenshots: show a note if an image file is missing ---------- */
  Array.prototype.forEach.call(document.querySelectorAll("figure img"), function (img) {
    img.addEventListener("error", function () {
      var holder = img.parentNode;
      img.remove();
      holder.appendChild(el("div", { class: "missing", text: "Image not found: " + img.getAttribute("src") }));
    });
  });
})();
</script>
</body>
</html>
