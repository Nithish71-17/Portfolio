# Ex01 Portfolio
## Date:30-07-2026
## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM 
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
html code:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manikandan | Full Stack Developer</title>
    <link rel="stylesheet" href="style.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
</head>
<body>
<header>
    <a class="logo" href="#">Manikandan</a>
    <nav>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#work">Work</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>
    <section class="hero">
        <div class="hero-text">
            <span>Official Portfolio</span>
            <h1>Full Stack Developer</h1>
            <p>I am Manikandan, a third-year Computer Science and Engineering student with a strong interest in software development. I have successfully completed a Python Full Stack Development in internship and am passionate about improving my programming skills while building innovative, real-world software applications.</p>
            <p>I build responsive websites, scalable backend systems, and polished digital experiences using React, Python, and modern web technologies.
            </p>
            <div class="hero-actions">
                <a href="#work" class="btn btn-primary">View Work</a>
                <a href="#contact" class="btn btn-secondary">Contact Me</a>
            </div>
        </div>
        <div class="hero-image">
            <img src="portfolio.jpg" alt="Profile picture of Manikandan">
        </div>
    </section>

    <section id="about" class="about">
        <div class="section-header">
            <span>About Me</span>
            <h2>Professional developer focused on real-world applications</h2>
        </div>
        <p>As a BE Computer Science student and Full Stack Developer, I design clean websites, build reliable APIs, and create intuitive digital experiences that help clients grow their online presence.</p>
    </section>

    <section id="services" class="services">
        <div class="section-header">
            <span>Services</span>
            <h2>How I can help your next project</h2>
        </div>
        <div class="service-grid">
            <div class="card">
                <h3>Web Development</h3>
                <p>Responsive landing pages, business sites, and web apps with polished UI/UX.</p>
            </div>
            <div class="card">
                <h3>Backend Systems</h3>
                <p>Python-powered APIs, automation scripts, and data-driven services.</p>
            </div>
            <div class="card">
                <h3>UI/UX Design</h3>
                <p>Modern interfaces designed for clarity, accessibility, and conversion.</p>
            </div>
            <div class="card">
                <h3>Project Support</h3>
                <p>Clear communication, fast iterations, and dependable delivery.</p>
            </div>
        </div>
    </section>

    <section id="work" class="work">
        <div class="section-header">
            <span>Recent Work</span>
            <h2>Selected projects and portfolio highlights</h2>
        </div>
        <div class="work-grid">
            <div class="card">
                <h3>Portfolio Website</h3>
                <p>Professional portfolio built with clean layout and responsive design.</p>
            </div>
            <div class="card">
                <h3>Business Landing Page</h3>
                <p>High-converting landing page for product launches and services.</p>
            </div>
            <div class="card">
                <h3>Automation Tools</h3>
                <p>Python scripts and backend utilities designed to improve workflows.</p>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="section-header">
            <span>Contact</span>
            <h2>Let's build something official together</h2>
        </div>
        <p>Ready to launch your next web project? Get in touch by email or connect through social links.</p>
        <div class="contact-actions">
            <a href="mailto:manikandanmurugaiyan5@gmail.com" class="btn btn-primary">Email Me</a>
            <div class="social-links">
                <a href="https://github.com/02Mani" target="_blank"><i class='bx bxl-github'></i></a>
                <a href="https://www.linkedin.com/in/manikandan-murugaiyan-b7a461384" target="_blank"><i class='bx bxl-linkedin'></i></a>
                <a href="https://www.instagram.com/_.sparky_75?igsh=MWg3cGptdXBybDQ3dw==" target="_blank"><i class='bx bxl-instagram'></i></a>
            </div>
        </div>
    </section>
</main>

<footer>
    <p>© 2026 Manikandan. Official Portfolio Website.</p>
</footer>
</body>
</html>
~~~
css code:
~~~
* {
    margin: 0px;
    padding: 0px;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: linear-gradient(180deg, #080a10 0%, #12161f 100%);
    color: #eef2ff;
    min-height: 100vh;
}

body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: radial-gradient(circle at top left, rgba(159,197,255,0.14), transparent 20%),
                radial-gradient(circle at bottom right, rgba(159,197,255,0.08), transparent 20%);
    pointer-events: none;
    z-index: -1;
}

header {
    width: 100%;
    padding: 24px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 10;
    background: rgba(8, 10, 16, 0.95);
    backdrop-filter: blur(12px);
}

.logo {
    color: #9fc5ff;
    font-size: 1.45rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
}

nav {
    display: flex;
    gap: 28px;
    flex-wrap: wrap;
}

nav a {
    color: #f8fafc;
    text-decoration: none;
    font-weight: 600;
    transition: color 0.25s ease;
}

nav a:hover {
    color: #9fc5ff;
}

main {
    padding: 80px 8% 40px;
}

.hero {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    align-items: center;
    gap: 40px;
    min-height: calc(100vh - 128px);
}

.hero-text span {
    display: inline-block;
    margin-bottom: 18px;
    color: #8fb7ff;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    font-size: 0.85rem;
}

.hero-text h1 {
    font-size: clamp(3rem, 4vw, 4.8rem);
    line-height: 1.05;
    max-width: 760px;
}

.hero-text p {
    margin: 28px 0 36px;
    max-width: 680px;
    color: #d8dbef;
    line-height: 1.85;
    font-size: 1rem;
}

.hero-actions {
    display: flex;
    gap: 18px;
    flex-wrap: wrap;
}

.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 14px 32px;
    border-radius: 999px;
    font-weight: 700;
    transition: transform 0.25s ease, opacity 0.25s ease;
    text-decoration: none;
}

.btn:hover {
    transform: translateY(-3px);
}

.btn-primary {
    background: #9fc5ff;
    color: #0b1320;
}

.btn-secondary {
    background: rgba(255, 255, 255, 0.08);
    color: #eef2ff;
    border: 1px solid rgba(255, 255, 255, 0.14);
}

.hero-image {
    display: flex;
    justify-content: center;
}

.hero-image img {
    width: min(100%, 420px);
    border-radius: 32px;
    border: 6px solid rgba(159, 197, 255, 0.2);
    box-shadow: 0 30px 60px rgba(0, 0, 0, 0.35);
    object-fit: cover;
}

.section-header {
    margin-bottom: 28px;
}

.section-header span {
    display: inline-block;
    color: #8fb7ff;
    text-transform: uppercase;
    letter-spacing: 0.2em;
    font-size: 0.8rem;
    margin-bottom: 10px;
}

.section-header h2 {
    font-size: clamp(2rem, 2.5vw, 3rem);
    line-height: 1.15;
    max-width: 840px;
}

.about,
.services,
.work,
.contact {
    padding: 60px 0;
}

.about p,
.contact p {
    max-width: 760px;
    color: #d9dbef;
    line-height: 1.85;
    margin-top: 18px;
}

.service-grid,
.work-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 24px;
}

.card {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(159, 197, 255, 0.12);
    padding: 30px;
    border-radius: 24px;
    transition: transform 0.3s ease, background 0.3s ease;
}

.card:hover {
    transform: translateY(-10px);
    background: rgba(255, 255, 255, 0.08);
}

.card h3 {
    color: #ffffff;
    margin-bottom: 14px;
    font-size: 1.25rem;
}

.card p {
    color: #c8cbe0;
    line-height: 1.8;
}

.contact-actions {
    display: flex;
    align-items: center;
    gap: 24px;
    flex-wrap: wrap;
    margin-top: 28px;
}

.social-links {
    display: flex;
    gap: 18px;
}

.social-links a {
    display: inline-flex;
    width: 50px;
    height: 50px;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.07);
    border-radius: 16px;
    color: #eef2ff;
    transition: transform 0.25s ease, background 0.25s ease;
}

.social-links a:hover {
    transform: translateY(-3px);
    background: rgba(159, 197, 255, 0.18);
    color: #9fc5ff;
}

footer {
    text-align: center;
    padding: 24px 8%;
    color: #8a92b2;
}

@media (max-width: 1024px) {
    .hero {
        grid-template-columns: 1fr;
        min-height: auto;
    }

    header {
        padding: 18px 6%;
    }

    main {
        padding: 60px 6% 40px;
    }
}

@media (max-width: 720px) {
    nav {
        gap: 16px;
    }

    .hero-text h1 {
        font-size: 2.6rem;
    }

    .hero-text p,
    .about p,
    .contact p {
        font-size: 0.98rem;
    }

    .btn {
        width: 100%;
    }

    .hero-actions,
    .contact-actions {
        flex-direction: column;
        align-items: stretch;
    }
}
~~~

## OUTPUT
<img width="1920" height="3410" alt="image" src="https://github.com/user-attachments/assets/087e056b-4ab8-4738-a3ca-de198041a001" />

## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
