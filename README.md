
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Discover free online tools for YouTube creators.">
<title>AutoCreator Tools - Free Creator Tools</title>
<style>
*{box-sizing:border-box}
:root{
--bg:#0b0b0f;
--panel:#17171e;
--text:#ffffff;
--muted:#a1a1aa;
--border:#292930;
--red:#ff3048;
}
body.light{
--bg:#f5f5f8;
--panel:#ffffff;
--text:#17171e;
--muted:#60606b;
--border:#dddddf;
}
body{
margin:0;
font-family:Arial,sans-serif;
background:var(--bg);
color:var(--text);
}
header{
position:sticky;
top:0;
z-index:10;
background:var(--panel);
border-bottom:1px solid var(--border);
}
nav{
max-width:1200px;
margin:auto;
padding:20px;
display:flex;
align-items:center;
justify-content:space-between;
gap:20px;
flex-wrap:wrap;
}
.logo{
font-size:24px;
font-weight:900;
}
.logo span{color:var(--red)}
.links{
display:flex;
gap:22px;
flex-wrap:wrap;
}
a{
color:var(--text);
text-decoration:none;
}
a:hover{color:var(--red)}
button{
cursor:pointer;
border:1px solid var(--border);
background:var(--panel);
color:var(--text);
padding:12px 18px;
border-radius:10px;
}
.hero{
padding:85px 20px;
text-align:center;
background:radial-gradient(
ellipse at top,
#ff30481a,
transparent 70%
);
}
.tag{
color:var(--red);
font-size:13px;
font-weight:bold;
letter-spacing:2px;
}
h1{
font-size:clamp(38px,7vw,76px);
letter-spacing:-2px;
margin:25px 0;
line-height:1.1;
}
h1 span{color:var(--red)}
p{
color:var(--muted);
line-height:1.7;
}
.search{
display:block;
width:min(100%,600px);
margin:30px auto;
padding:20px;
border:1px solid var(--border);
border-radius:14px;
background:var(--panel);
color:var(--text);
font-size:16px;
}
.primary{
display:inline-block;
background:var(--red);
color:white;
padding:15px 30px;
border-radius:10px;
font-weight:bold;
}
.primary:hover{color:white;opacity:.9}
.container{
max-width:1200px;
margin:auto;
padding:30px 20px;
}
.grid{
display:grid;
grid-template-columns:repeat(
auto-fit,minmax(240px,1fr)
);
gap:20px;
}
.card{
background:var(--panel);
border:1px solid var(--border);
padding:28px;
border-radius:18px;
transition:.2s;
}
.card:hover{
transform:translateY(-5px);
border-color:var(--red);
}
.icon{
font-size:36px;
margin-bottom:20px;
}
.status{
display:inline-block;
background:#ff304815;
color:var(--red);
font-size:12px;
padding:8px 12px;
border-radius:20px;
}
.features{
display:grid;
grid-template-columns:repeat(
auto-fit,minmax(180px,1fr)
);
gap:20px;
text-align:center;
padding:40px 0;
}
.about{
text-align:center;
padding:40px 20px;
}
footer{
border-top:1px solid var(--border);
text-align:center;
padding:35px 20px;
color:var(--muted);
}
footer a{margin:8px}
[hidden]{display:none!important}
@media(max-width:600px){
nav{justify-content:center}
.links{justify-content:center}
.hero{padding:55px 15px}
.card{padding:22px}
}
</style>
</head>
<body>

<header>
<nav>
<div class="logo">⚡ Auto<span>Creator</span> Tools</div>
<div class="links">
<a href="#home">Home</a>
<a href="#tools">All Tools</a>
<a href="#about">About</a>
</div>
<button id="theme" aria-label="Switch color theme">
☀ Light Mode
</button>
</nav>
</header>

<section class="hero" id="home">
<div class="tag">FREE ONLINE CREATOR TOOLS</div>
<h1>Create Smarter.<br>
<span>Grow Faster.</span></h1>
<p>Discover a new generation of free online
tools for YouTube creators.</p>

<input class="search" id="search"
type="search"
aria-label="Search tool categories"
placeholder="Search tool categories...">

<a class="primary" href="#tools">
Explore Tools
</a>
<p>No paid subscription required.</p>
</section>

<main class="container" id="tools">
<h2>Explore Our Tools</h2>
<p>Discover our upcoming tool categories.</p>

<div class="grid" id="categories">

<article class="card">
<div class="icon">▶️</div>
<h3>YouTube Tools</h3>
<p>Useful tools for YouTube content creators.</p>
<span class="status">Coming Soon</span>
</article>

<article class="card">
<div class="icon">🖼️</div>
<h3>Image Tools</h3>
<p>Resize, compress and convert images.</p>
<span class="status">Coming Soon</span>
</article>

<article class="card">
<div class="icon">🎬</div>
<h3>Video Tools</h3>
<p>Helpful utilities for video production.</p>
<span class="status">Coming Soon</span>
</article>

<article class="card">
<div class="icon">🎧</div>
<h3>Audio Tools</h3>
<p>Useful audio and voiceover utilities.</p>
<span class="status">Coming Soon</span>
</article>

<article class="card">
<div class="icon">📝</div>
<h3>Text Tools</h3>
<p>Format scripts, titles and descriptions.</p>
<span class="status">Coming Soon</span>
</article>

<article class="card">
<div class="icon">🧮</div>
<h3>Calculators</h3>
<p>Calculate earnings, watch time and more.</p>
<span class="status">Coming Soon</span>
</article>

</div>
<p id="empty" hidden>No matching categories found.</p>

<section class="features">
<div>
<div class="icon">🎁</div>
<h3>100% Free</h3>
<p>Free basic tools.</p>
</div>
<div>
<div class="icon">⚡</div>
<h3>Simple & Fast</h3>
<p>Designed for everyday creators.</p>
</div>
<div>
<div class="icon">📱</div>
<h3>Mobile Friendly</h3>
<p>Use on any screen size.</p>
</div>
<div>
<div class="icon">👤</div>
<h3>No Signup</h3>
<p>No account needed for basic tools.</p>
</div>
</section>

<section class="about" id="about">
<h2>About AutoCreator Tools</h2>
<p>We are building a free online platform
to make content creation easier for everyone.
Our tools are currently under development.</p>
</section>

</main>

<footer>
<h3>AutoCreator Tools</h3>
<p>Create Smarter. Grow Faster.</p>
<a href="#home">Home</a>
<a href="#tools">Tools</a>
<a href="#about">About</a>
<p>Independent platform. Not affiliated with YouTube.</p>
<p>© 2026 AutoCreator Tools.</p>
</footer>

<script>
const theme = document.getElementById('theme');

theme.addEventListener('click',()=>{
document.body.classList.toggle('light');
theme.textContent =
document.body.classList.contains('light')
? '🌙 Dark Mode' : '☀ Light Mode';
});

document.getElementById('search')
.addEventListener('input',function(){
const query=this.value.toLowerCase().trim();
let count=0;
document.querySelectorAll('#categories .card')
.forEach(card=>{
const match=card.textContent.toLowerCase()
.includes(query);
card.hidden=!match;
if(match) count++;
});
document.getElementById('empty').hidden=count>0;
});
</script>

</body>
</html>
