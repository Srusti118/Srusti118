<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0284c7&height=170&section=header&text=Srusti%20Patel&fontSize=42&fontColor=f8fafc&fontAlignY=38&desc=Full-Stack%20Engineer%20%E2%80%A2%20Offline-First%20PWAs%20%E2%80%A2%20Real-Time%20%26%20E2EE%20Systems&descAlignY=62&descSize=15" width="100%" alt="Srusti Patel Banner" />

  <p>
    <a href="https://www.linkedin.com/in/srusti-patel-b8302b333" target="_blank" rel="noopener noreferrer">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://github.com/srusti118" target="_blank" rel="noopener noreferrer">
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
    </a>
    <a href="mailto:patelsrusti455@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://wa.me/917984376191" target="_blank" rel="noopener noreferrer">
      <img src="https://img.shields.io/badge/Phone_%2B91_7984376191-16A34A?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Phone" />
    </a>
  </p>

</div>

<hr />

<h3><code>whoami</code></h3>

<p>
  Computer Engineering undergrad at <strong>LJIET, Ahmedabad</strong> (<code>Sem 4 SPI: 10.00</code> &middot; <code>Sem 3 SPI: 9.75</code>) focused on building <strong>resilient, security-first web systems</strong>&mdash;from offline-first PWAs and client-side encrypted real-time apps to scalable TypeScript backends.
</p>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Focus</th>
      <th align="left">Current Role</th>
      <th align="left">Community</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Full-Stack TypeScript, PWAs, Real-Time &amp; E2EE</td>
      <td>Software Developer Intern @ <strong>Tezi App</strong> <em>(Feb&ndash;Aug 2026)</em></td>
      <td>Co-Founder @ <strong>BinaryBrains</strong> <em>(1,200+ members)</em></td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Featured Engineering Work</h3>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">Core Architecture</th>
      <th align="left">Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>LeadX</strong><br /><sub>B2B Lead Generation &amp; Enrichment</sub></td>
      <td>Automated search dorking pipelines, domain parsing, syntax/MX/domain email verification with confidence scoring, and rate-limited CSV/webhook exports.</td>
      <td><code>React</code> <code>TypeScript</code> <code>TanStack Query</code> <code>Zod</code> <code>Node.js</code> <code>Express</code> <code>PostgreSQL</code></td>
    </tr>
    <tr>
      <td><strong>Dear Diary</strong><br /><sub>Offline-First Journaling PWA</sub></td>
      <td>IndexedDB sync-queue compaction mapping temp client IDs to MongoDB ObjectIDs, hybrid Service Worker caching, CSRF + Better Auth, and VAPID Web Push via Docker Compose.</td>
      <td><code>React 19</code> <code>IndexedDB</code> <code>Service Workers</code> <code>Better Auth</code> <code>MongoDB</code> <code>Docker</code></td>
    </tr>
    <tr>
      <td><strong>Yappy</strong><br /><sub>Encrypted Real-Time Messaging &amp; Calling</sub></td>
      <td>Zero-plaintext E2EE using Web Crypto API (ECDH P-256 + AES-GCM 256-bit, JWK in IndexedDB) alongside WebRTC P2P voice/video/screen share over Socket.IO.</td>
      <td><code>React</code> <code>WebRTC</code> <code>Socket.IO</code> <code>Web Crypto</code> <code>MongoDB</code> <code>Cloudinary</code></td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Expand architectural highlights for each project</strong></summary>

  <h4>1. LeadX &mdash; B2B Lead Generation &amp; Enrichment Platform</h4>
  <ul>
    <li><strong>Discovery Workspace:</strong> Built a React + TypeScript interface with targeted search-dorking query builders and TanStack Query cached pagination across industry, location, company size, and role facets.</li>
    <li><strong>Verification &amp; Deduplication:</strong> Implemented syntax, MX record, and domain validity checks in Node.js/Express before assigning confidence scores to prevent bounced outreach.</li>
    <li><strong>Campaign Exports:</strong> Added Zod-validated list builders with React Hook Form and rate-limited background export jobs for clean CSV and webhook payloads.</li>
  </ul>

  <h4>2. Dear Diary &mdash; Offline-First Journaling PWA</h4>
  <ul>
    <li><strong>Offline Sync Engine:</strong> Engineered an IndexedDB sync queue in React 19 that compacts redundant offline edits and reconciles temporary client IDs with server-issued MongoDB ObjectIDs on reconnect.</li>
    <li><strong>Resilient Caching:</strong> Configured Service Worker strategies combining Network-First navigation, Cache-First static assets, stale cache cleanup, and offline lazy-chunk recovery.</li>
    <li><strong>Security &amp; Infra:</strong> Secured with Better Auth (Google OAuth, HTTP-only refresh cookies, double-submit CSRF), OpenAPI docs at <code>/api-docs</code>, Node Cron + VAPID Web Push, and multi-stage Nginx + Docker Compose.</li>
  </ul>

  <h4>3. Yappy &mdash; Encrypted Real-Time Messaging &amp; Calling App</h4>
  <ul>
    <li><strong>Client-Side E2EE:</strong> Implemented ECDH (P-256) key exchange and AES-GCM (256-bit) encryption via Web Crypto API with serialized JWK keys in IndexedDB so plaintext never leaves user devices.</li>
    <li><strong>P2P Media &amp; Chat:</strong> Built WebRTC voice, video, and screen-sharing with Socket.IO signaling, typing indicators, reactions, unread counters, and Cloudinary uploads via Multer.</li>
    <li><strong>Hardened Auth:</strong> Configured Better Auth (Email, Google, GitHub) with 30-day sessions, Partitioned cookies for embedded WebViews, Helmet, and rate limiting.</li>
  </ul>

</details>

<hr />

<h3>Experience &amp; Leadership</h3>

<ul>
  <li>
    <strong>Software Developer Intern &mdash; Tezi App</strong> <em>(Feb 2026 &ndash; Aug 2026)</em>
    <ul>
      <li>Completed a 15-day engineering onboarding roadmap covering ORM modeling, Zod, Better Auth, Telemetry, Sentry, React Hook Form, and PWA fundamentals, shipping a full-stack Todo app.</li>
      <li>Shipped core production features for <strong>HelioCoach PWA</strong> (live on Product Hunt), owning UI workflows, API integration, PWA capabilities, and client state.</li>
      <li>Supported the early transition of HelioCoach to <strong>Flutter/Dart</strong> while maintaining primary ownership of the web and backend stack (DB migrations, Swagger docs, Dockerized staging, multi-branch PR workflows).</li>
    </ul>
  </li>
  <li>
    <strong>Co-Founder &mdash; BinaryBrains (LJIET Tech Community)</strong> <em>(2024 &ndash; Present)</em>
    <ul>
      <li>Leading a <strong>1,200+ member</strong> student developer community through regular tech briefings, meetups, hands-on AI workshops, and external tech partnerships.</li>
    </ul>
  </li>
  <li>
    <strong>Volunteer &mdash; Tech Communities, Ahmedabad</strong> <em>(2025 &ndash; Present)</em>
    <ul>
      <li>Supporting citywide developer events across speaker coordination, attendee logistics, and community engagement.</li>
    </ul>
  </li>
</ul>

<hr />

<h3>Tech Stack</h3>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Layer</th>
      <th align="left">Technologies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Languages</strong></td>
      <td>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
        <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Rust_(basics)-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
      </td>
    </tr>
    <tr>
      <td><strong>Frontend</strong></td>
      <td>
        <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
        <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
        <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
      </td>
    </tr>
    <tr>
      <td><strong>Backend &amp; Realtime</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
        <img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white" alt="Express.js" />
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
        <img src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC" />
        <code>oRPC</code> <code>REST</code> <code>SSE</code>
      </td>
    </tr>
    <tr>
      <td><strong>Data &amp; ORMs</strong></td>
      <td>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
        <code>Orchid ORM</code> <code>Mongoose</code> <code>IndexedDB</code>
      </td>
    </tr>
    <tr>
      <td><strong>Libraries &amp; Auth</strong></td>
      <td>
        <code>Better Auth</code> <code>Zod</code> <code>Zustand</code> <code>TanStack Query</code> <code>React Hook Form</code> <code>viem</code> <code>Ethers.js</code>
      </td>
    </tr>
    <tr>
      <td><strong>DevOps &amp; Tools</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
        <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
        <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
        <img src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white" alt="Sentry" />
        <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger" />
        <code>Cloudinary</code> <code>Git</code> <code>GitHub</code>
      </td>
    </tr>
  </tbody>
</table>

<hr />

<h3>GitHub Activity</h3>

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=srusti118&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Srusti's GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=srusti118&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />
</div>

<hr />

<h3>Connect</h3>

<ul>
  <li><strong>GitHub:</strong> <a href="https://github.com/srusti118" target="_blank" rel="noopener noreferrer">github.com/srusti118</a></li>
  <li><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/srusti-patel-b8302b333" target="_blank" rel="noopener noreferrer">linkedin.com/in/srusti-patel-b8302b333</a></li>
  <li><strong>Email:</strong> <a href="mailto:patelsrusti455@gmail.com">patelsrusti455@gmail.com</a></li>
  <li><strong>Phone / WhatsApp:</strong> <a href="https://wa.me/917984376191" target="_blank" rel="noopener noreferrer">+91 7984376191</a></li>
</ul>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:1e3a8a,100:0f172a&height=90&section=footer" width="100%" alt="Footer Banner" />
