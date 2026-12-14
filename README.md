<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vaishnavi Savant | Portfolio</title>
<meta name="description" content="Vaishnavi Savant — Social Media, Digital Journalism, Content Strategy and Brand Communication Portfolio.">

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet">

<style>
:root {
  --cream:#f7f6f0;
  --white:#ffffff;
  --green:#66734e;
  --dark:#25271f;
  --muted:#77796e;
  --yellow:#e8cf76;
  --line:#e5e2d8;
}
* {box-sizing:border-box;margin:0;padding:0}
html {scroll-behavior:smooth}
body {
  background:var(--cream);
  color:var(--dark);
  font-family:'DM Sans',sans-serif;
  line-height:1.7;
}
a {text-decoration:none;color:inherit}
.wrap {width:88%;max-width:1120px;margin:auto}
header {
  position:sticky;top:0;z-index:100;
  background:rgba(247,246,240,.95);
  backdrop-filter:blur(12px);
  border-bottom:1px solid var(--line);
}
nav {
  min-height:75px;display:flex;
  justify-content:space-between;align-items:center;
}
.logo {font-family:'Playfair Display';font-size:26px;font-weight:bold}
.logo span {color:var(--green)}
.navlinks {display:flex;gap:23px;font-size:13px}
.navlinks a:hover {color:var(--green)}
section {padding:85px 0;border-bottom:1px solid var(--line)}
.eyebrow {
  color:var(--green);font-size:11px;
  letter-spacing:3px;text-transform:uppercase;font-weight:bold;
}
h1,h2,h3 {font-family:'Playfair Display',serif;line-height:1.2}
h1 {font-size:clamp(48px,7vw,82px);margin:22px 0}
h1 em {color:var(--green);font-weight:500}
h2 {font-size:clamp(34px,5vw,48px);margin:12px 0 25px}
h3 {font-size:24px;margin:12px 0}
p {color:var(--muted);margin-bottom:15px}
.hero {
  min-height:650px;display:grid;
  grid-template-columns:1.4fr .8fr;
  align-items:center;gap:50px;padding:80px 0;
}
.hero-text {max-width:680px}
.hero-text p {font-size:17px}
.hero-art {
  min-height:390px;background:#e9e9df;
  border-radius:48% 48% 5px 5px;
  display:flex;flex-direction:column;
  align-items:center;justify-content:center;
  text-align:center;padding:30px;
}
.hero-art strong {
  font-family:'Playfair Display';
  font-size:100px;color:var(--green);
}
.hero-art span {color:var(--muted);font-size:13px}
.buttons {display:flex;gap:13px;flex-wrap:wrap;margin-top:28px}
.btn {
  display:inline-block;padding:12px 21px;
  border:1px solid var(--dark);font-size:13px;
  font-weight:bold;transition:.2s;
}
.btn.dark {background:var(--dark);color:white}
.btn:hover {transform:translateY(-3px)}
.heading {margin-bottom:35px}
.heading p {max-width:570px}
.about-grid {
  display:grid;grid-template-columns:1fr 1fr;gap:50px;
}
.tags {display:flex;gap:9px;flex-wrap:wrap;margin:15px 0 28px}
.tag {
  background:white;border:1px solid var(--line);
  border-radius:30px;padding:7px 13px;
  font-size:12px;color:var(--muted);
}
.grid {
  display:grid;grid-template-columns:repeat(2,1fr);gap:20px;
}
.card {
  background:white;padding:28px;
  border:1px solid var(--line);
  transition:.25s;
}
.card:hover {transform:translateY(-4px)}
.card p {font-size:14px}
.card ul {padding-left:19px;color:var(--muted);font-size:14px}
.card li {margin:6px 0}
.category {
  color:var(--green);font-size:11px;
  text-transform:uppercase;letter-spacing:2px;font-weight:bold;
}
.link {
  display:inline-block;margin-top:12px;
  color:var(--green);font-size:13px;font-weight:bold;
  border-bottom:1px solid var(--green);
}
.social-card {
  min-height:220px;display:flex;
  flex-direction:column;justify-content:space-between;
}
.social-card .number {
  font-family:'Playfair Display';font-size:42px;color:var(--yellow);
}
.timeline {
  border-left:1px solid #c8c9bc;
  padding-left:28px;margin-left:8px;
}
.timeline-item {position:relative;margin-bottom:32px}
.timeline-item:before {
  content:"";position:absolute;left:-34px;top:9px;
  width:11px;height:11px;background:var(--green);
  border-radius:50%;
}
.timeline-item h3 {font-size:23px}
.publication {
  display:flex;justify-content:space-between;
  align-items:center;gap:20px;
}
.contact-box {
  background:#e9e9df;padding:45px;
  display:flex;justify-content:space-between;
  align-items:center;gap:20px;
}
footer {
  padding:30px 0;display:flex;
  justify-content:space-between;color:var(--muted);
  font-size:12px;
}
@media(max-width:750px) {
  .hero,.about-grid,.grid {grid-template-columns:1fr}
  .hero {padding:65px 0;gap:30px}
  .hero-art {min-height:250px}
  .navlinks {gap:10px;font-size:11px}
  .navlinks a:nth-child(2),.navlinks a:nth-child(4) {display:none}
  .publication,.contact-box {display:block}
  .contact-box .buttons {margin-top:20px}
  section {padding:60px 0}
}
</style>
</head>

<body>

<header>
<nav class="wrap">
<a href="#home" class="logo">VS<span>.</span></a>
<div class="navlinks">
<a href="#about">About</a>
<a href="#experience">Experience</a>
<a href="#work">My Work</a>
<a href="#publications">Publications</a>
<a href="#contact">Contact</a>
</div>
</nav>
</header>

<main>

<!-- HOME -->
<div class="wrap hero" id="home">
<div class="hero-text">
<div class="eyebrow">Social Media · Content · Journalism</div>
<h1>Ideas with<br><em>purpose & presence.</em></h1>
<p>
Hello! I'm Vaishnavi Savant, a Journalism and Mass Communication postgraduate student with an interest in social media management, digital storytelling, content strategy and brand communication.
</p>
<p>
I enjoy transforming ideas into meaningful content through creative thinking, visual storytelling and audience understanding.
</p>
<div class="buttons">
<a class="btn dark" href="#work">Explore My Work</a>
<a class="btn" href="https://www.linkedin.com/in/vaishnavi-savant-3806a0406/" target="_blank">LinkedIn ↗</a>
</div>
</div>

<div class="hero-art">
<strong>VS</strong>
<span>Creative thinking. Thoughtful stories.<br>Meaningful communication.</span>
</div>
</div>

<!-- ABOUT -->
<section id="about">
<div class="wrap">
<div class="heading">
<div class="eyebrow">01 / About Me</div>
<h2>A little about myself.</h2>
</div>

<div class="about-grid">
<div>
<p>
I am pursuing an M.A. in Journalism and Mass Communication at St. Joseph's University, Bengaluru. I hold a B.A. in English and Hindi Literature from Parvatibai Chowgule College of Arts and Science, Goa.
</p>
<p>
My experience includes social media management, content planning, short-form video editing, digital journalism and brand identity development.
</p>
<p>
I am interested in exploring how brands communicate, how audiences engage with content and how digital platforms can create meaningful experiences.
</p>
</div>

<div>
<div class="eyebrow">Areas of Interest</div>
<div class="tags">
<span class="tag">Social Media Management</span>
<span class="tag">Content Strategy</span>
<span class="tag">Corporate Communication</span>
<span class="tag">Public Relations</span>
<span class="tag">Digital Marketing</span>
<span class="tag">Brand Communication</span>
<span class="tag">Digital Journalism</span>
<span class="tag">Video Editing</span>
</div>

<div class="eyebrow">Software & Tools</div>
<div class="tags">
<span class="tag">Adobe Premiere Pro</span>
<span class="tag">Photoshop</span>
<span class="tag">InDesign</span>
<span class="tag">Canva</span>
<span class="tag">Affinity Designer</span>
<span class="tag">CapCut</span>
<span class="tag">MS Office</span>
</div>

<div class="eyebrow">Languages</div>
<p>English · Hindi · Marathi · Konkani</p>
</div>
</div>
</div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
<div class="wrap">
<div class="heading">
<div class="eyebrow">02 / Experience</div>
<h2>Professional Experience</h2>
</div>

<div class="grid">

<div class="card">
<div class="category">2023 – Present · Freelance</div>
<h3>The Property Merchants</h3>
<p><b>Social Media Manager</b></p>
<ul>
<li>Managed Instagram content and visual feeds.</li>
<li>Created property showcase posts and carousels.</li>
<li>Developed Reel concepts and engaging captions.</li>
<li>Handled community engagement and inquiries.</li>
</ul>
</div>

<div class="card">
<div class="category">2023 – 2024</div>
<h3>Borecha</h3>
<p><b>Social Media Handler & Content Planner</b></p>
<ul>
<li>Developed a structured content calendar.</li>
<li>Created brand-aligned captions and social copy.</li>
<li>Planned campaign themes and posting schedules.</li>
<li>Reviewed engagement and post performance.</li>
</ul>
</div>

<div class="card">
<div class="category">2023 · Freelance</div>
<h3>Masha Store</h3>
<p><b>Reel Editor & Visual Storyteller</b></p>
<ul>
<li>Edited promotional short-form videos.</li>
<li>Worked on audio syncing and pacing.</li>
<li>Used transitions and colour correction.</li>
</ul>
</div>

<div class="card">
<div class="category">Digital Journalism · 2023</div>
<h3>Udayavani Online News</h3>
<p><b>Digital Content Writer & Reporter</b></p>
<ul>
<li>Researched and fact-checked news articles.</li>
<li>Wrote deadline-sensitive digital stories.</li>
<li>Worked with senior editors on headlines and story angles.</li>
</ul>
</div>

</div>
</div>
</section>

<!-- SOCIAL MEDIA -->
<section id="work">
<div class="wrap">
<div class="heading">
<div class="eyebrow">03 / Creative Portfolio</div>
<h2>Social Media & Creative Work</h2>
<p>A selection of my Instagram content and creative work. Click on each project to view the original post.</p>
</div>

<div class="grid">

<div class="card social-card">
<div>
<div class="number">01</div>
<div class="category">Instagram Reel</div>
<h3>Video Content</h3>
<p>Short-form video content and creative storytelling.</p>
</div>
<a class="link" href="https://www.instagram.com/reel/Dbe1iNzzSCq/" target="_blank">View Instagram Reel ↗</a>
</div>

<div class="card social-card">
<div>
<div class="number">02</div>
<div class="category">Instagram Reel</div>
<h3>Video Content</h3>
<p>Another example of my short-form social media work.</p>
</div>
<a class="link" href="https://www.instagram.com/reel/DQ8-JCzDUuY/" target="_blank">View Instagram Reel ↗</a>
</div>

<div class="card social-card">
<div>
<div class="number">03</div>
<div class="category">Instagram Post</div>
<h3>Social Media Creative</h3>
<p>A sample of my static social media content.</p>
</div>
<a class="link" href="https://www.instagram.com/p/Dd6bszviVdV/" target="_blank">View Instagram Post ↗</a>
</div>

<div class="card social-card">
<div>
<div class="number">04</div>
<div class="category">Instagram Reel</div>
<h3>Video Content</h3>
<p>Short-form visual content and editing sample.</p>
</div>
<a class="link" href="https://www.instagram.com/reel/DdEJ4_YoFfa/" target="_blank">View Instagram Reel ↗</a>
</div>

</div>
</div>
</section>

<!-- BRANDING -->
<section id="branding">
<div class="wrap">
<div class="heading">
<div class="eyebrow">04 / Branding & Design</div>
<h2>JG Construction</h2>
</div>

<div class="card">
<div class="category">Brand Identity & Rebranding Project</div>
<h3>Building a consistent brand identity.</h3>
<p>
Developed a visual identity and branding materials for JG Construction, a construction firm based in Triplicane, Chennai.
</p>
<ul>
<li>Designed corporate cards.</li>
<li>Created banners and digital flyers.</li>
<li>Developed a consistent colour palette.</li>
<li>Maintained typographic hierarchy across communication materials.</li>
</ul>
<p style="margin-top:18px"><b>Tools:</b> Canva · Adobe InDesign · Photoshop</p>
</div>
</div>
</section>

<!-- PUBLICATIONS -->
<section id="publications">
<div class="wrap">
<div class="heading">
<div class="eyebrow">05 / Writing & Reporting</div>
<h2>Publications</h2>
</div>

<div class="card publication">
<div>
<div class="category">The Beacon · September 2025</div>
<h3>GST's Tax Reduction Sparks Concerns</h3>
<p>Article on concerns surrounding GST rate changes and their impact on small hotel owners in Goa.</p>
<p><b>By Vaishnavi Savant</b></p>
</div>
<a class="link" href="https://sjudata.s3.ap-south-1.amazonaws.com/Bulletin/Beacon%202025-2026/September%202025/THE%20BEACON%20%2013-09-2025.pdf" target="_blank">Read Issue ↗</a>
</div>

<div class="card publication" style="margin-top:18px">
<div>
<div class="category">The Beacon · January 2026</div>
<h3>Student Publication</h3>
<p>My contribution to the January 2026 edition of The Beacon.</p>
<p><b>By Vaishnavi Savant</b></p>
</div>
<a class="link" href="https://sjudata.s3.ap-south-1.amazonaws.com/Bulletin/Beacon%202025-2026/January%202026/THE%20BEACON%2014-01-2026.pdf" target="_blank">Read Issue ↗</a>
</div>
</div>
</section>

<!-- VOLUNTEERING -->
<section id="volunteering">
<div class="wrap">
<div class="heading">
<div class="eyebrow">06 / Events & Volunteering</div>
<h2>Beyond the Classroom</h2>
</div>

<div class="grid">
<div class="card">
<div class="category">2023 · Event Support</div>
<h3>International Film Festival of India (IFFI)</h3>
<p>
Supported media and attendee communications during the International Film Festival of India.
</p>
</div>

<div class="card">
<div class="category">2023 · Event Support</div>
<h3>TEDx Goa</h3>
<p>
Supported event-related communications and attendee coordination as part of the event support team.
</p>
</div>
</div>
</div>
</section>

<!-- EDUCATION -->
<section id="education">
<div class="wrap">
<div class="heading">
<div class="eyebrow">07 / Education</div>
<h2>Academic Background</h2>
</div>

<div class="timeline">
<div class="timeline-item">
<h3>St. Joseph's University</h3>
<p>M.A. Journalism and Mass Communication</p>
<p>Bengaluru, India · Pursuing</p>
</div>

<div class="timeline-item">
<h3>Parvatibai Chowgule College of Arts and Science</h3>
<p>B.A. English & Hindi Literature</p>
<p>Goa, India · Graduated</p>
</div>
</div>
</div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications">
<div class="wrap">
<div class="heading">
<div class="eyebrow">08 / Certifications</div>
<h2>Certifications & Learning</h2>
</div>

<div class="card">
<h3>AI Certification</h3>
<p>
Add your exact AI certification name, issuing organisation and completion date here once confirmed.
</p>
<p><i>Certification details to be updated.</i></p>
</div>
</div>
</section>

<!-- CONTACT -->
<section id="contact">
<div class="wrap">
<div class="contact-box">
<div>
<div class="eyebrow">09 / Get in Touch</div>
<h2>Let's connect.</h2>
<p>Open to opportunities, creative collaborations and conversations about communication.</p>
<p>Email: savantvaish@gmail.com</p>
<p>Bengaluru, India</p>
</div>

<div class="buttons">
<a class="btn dark" href="mailto:savantvaish@gmail.com">Email Me</a>
<a class="btn" href="https://www.linkedin.com/in/vaishnavi-savant-3806a0406/" target="_blank">LinkedIn ↗</a>
</div>
</div>
</div>
</section>

</main>

<footer class="wrap">
<span>© 2026 Vaishnavi Savant</span>
<span>Personal Portfolio</span>
</footer>

</body>
</html>
