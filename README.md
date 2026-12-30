<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Joy High School — learning, growth and opportunity in South Sudan.">
<title>Joy High School | Learn. Grow. Succeed.</title>
<style>
:root{--navy:#102a43;--green:#087443;--green2:#0b8f55;--gold:#d4af37;--cream:#f7faf8;--ink:#243b53;--muted:#627d98;--white:#fff}
*{box-sizing:border-box;scroll-behavior:smooth}
body{margin:0;font-family:Arial,Helvetica,sans-serif;color:var(--ink);background:#fff;line-height:1.65}
a{color:inherit;text-decoration:none}
header{background:var(--navy);color:white;position:sticky;top:0;z-index:10;box-shadow:0 3px 15px #0002}
.topline{background:var(--green);text-align:center;padding:7px 15px;font-size:.88rem}
.navwrap{max-width:1150px;margin:auto;padding:13px 20px;display:flex;align-items:center;justify-content:space-between;gap:18px}
.brand{display:flex;align-items:center;gap:12px;font-weight:800;font-size:1.2rem}
.logo{width:48px;height:48px;border-radius:50%;background:var(--gold);color:var(--navy);display:grid;place-items:center;font-weight:900;border:3px solid white}
nav{display:flex;flex-wrap:wrap;gap:14px;font-size:.9rem}
nav a:hover{color:#f4d66d}
.menu{display:none;background:transparent;color:white;border:1px solid #ffffff77;padding:8px 11px;border-radius:7px}
.hero{background:linear-gradient(115deg,#102a43ed,#087443d9),url('school1.jpg') center/cover;color:white;padding:90px 20px}
.hero-inner{max-width:1100px;margin:auto}
.tag{display:inline-block;background:var(--gold);color:var(--navy);padding:5px 13px;border-radius:20px;font-weight:bold;font-size:.85rem}
h1{font-size:clamp(2.3rem,6vw,4.5rem);line-height:1.08;margin:20px 0 14px;max-width:760px}
.hero p{font-size:1.15rem;max-width:650px}
.btn{display:inline-block;background:var(--gold);color:var(--navy);padding:12px 20px;border-radius:7px;font-weight:800;margin:8px 8px 0 0;border:0;cursor:pointer}
.btn.alt{background:white;color:var(--green)}
section{padding:65px 20px}
.container{max-width:1100px;margin:auto}
.section-head{text-align:center;max-width:720px;margin:0 auto 35px}
.section-head h2{font-size:2rem;color:var(--navy);margin:0 0 8px}
.section-head p{color:var(--muted);margin:0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:20px}
.card,.info-box{background:white;border:1px solid #e2e8f0;border-radius:13px;padding:23px;box-shadow:0 7px 24px #102a430c}
.card h3,.info-box h3{color:var(--green);margin-top:0}
.icon{font-size:1.8rem}
.soft{background:var(--cream)}
.highlight{border-top:5px solid var(--gold)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:15px;margin-top:30px}
.stat{background:#ffffff18;border:1px solid #ffffff55;padding:18px;border-radius:10px;text-align:center}
.stat strong{display:block;font-size:1.7rem;color:#f4d66d}
.two{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center}
.photo{width:100%;max-height:390px;object-fit:cover;border-radius:14px;background:#e7eee9}
ul{padding-left:21px}
li{margin:7px 0}
.uniform-section{background:linear-gradient(135deg,#f1fbf5,#fff);border:1px solid #c9e7d5;border-top:6px solid var(--green)}
.uniform-subtitle{color:var(--muted);font-weight:700}
.uniform-details{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:12px}
.uniform-details>div{background:white;padding:16px;border-radius:10px;border-left:4px solid var(--gold)}
.uniform-details h4{color:var(--green);margin:0 0 5px}
.uniform-image img{width:100%;max-width:600px;max-height:420px;object-fit:contain;border-radius:12px;margin-top:18px;background:#eaf1ec}
.uniform-notice{background:#e6f4eb;padding:15px;border-radius:9px;margin-top:18px}
table{width:100%;border-collapse:collapse;background:white}
th,td{padding:12px;border:1px solid #d9e2ec;text-align:left}
th{background:var(--green);color:white}
.table-wrap{overflow-x:auto}
form{display:grid;gap:12px}
input,select,textarea{width:100%;padding:12px;border:1px solid #bcccdc;border-radius:7px;font:inherit}
textarea{min-height:110px}
.notice{background:#fff8df;border-left:5px solid var(--gold);padding:15px;border-radius:7px}
footer{background:var(--navy);color:#e6edf4;padding:38px 20px}
footer .container{display:flex;justify-content:space-between;gap:25px;flex-wrap:wrap}
.small{font-size:.88rem;color:var(--muted)}
footer .small{color:#cbd5e1}
#top{position:fixed;right:17px;bottom:17px;border:0;border-radius:50%;width:45px;height:45px;background:var(--gold);font-size:1.2rem;cursor:pointer;display:none}
@media(max-width:760px){.navwrap{flex-wrap:wrap}nav{display:none;width:100%;flex-direction:column;padding:10px 0}nav.open{display:flex}.menu{display:block}.two{grid-template-columns:1fr}.hero{padding:65px 20px}section{padding:48px 16px}}
</style>
</head>
<body>
<header>
 <div class="topline">Joy High School • South Sudan • Education with purpose</div>
 <div class="navwrap">
  <a class="brand" href="#home"><span class="logo">JHS</span><span>JOY HIGH SCHOOL<small style="display:block;font-size:.68rem;font-weight:400">Learn. Grow. Succeed. With Joy.</small></span></a>
  <button class="menu" onclick="document.querySelector('nav').classList.toggle('open')" aria-label="Open menu">☰ Menu</button>
  <nav>
   <a href="#home">Home</a><a href="#about">About</a><a href="#academics">Academics</a><a href="#uniform">Uniform</a><a href="#admissions">Admissions</a><a href="#policies">Policies</a><a href="#contact">Contact</a>
  </nav>
 </div>
</header>

<main>
<section class="hero" id="home">
 <div class="hero-inner">
  <span class="tag">WELCOME TO JOY HIGH SCHOOL</span>
  <h1>Building knowledge, character and opportunity.</h1>
  <p>We believe every learner deserves a supportive environment to learn, grow and prepare for a meaningful future.</p>
  <a class="btn" href="#admissions">Admission information</a><a class="btn alt" href="#about">Discover our school</a>
  <div class="stats"><div class="stat"><strong>Learn</strong>Build knowledge</div><div class="stat"><strong>Grow</strong>Develop character</div><div class="stat"><strong>Succeed</strong>Prepare for tomorrow</div></div>
 </div>
</section>

<section id="about">
 <div class="container">
  <div class="section-head"><h2>Welcome to Joy High School</h2><p>A school community committed to learning, respect and responsible citizenship.</p></div>
  <div class="two">
   <div><h3>Our purpose</h3><p>Joy High School aims to provide a welcoming and disciplined learning environment where students are encouraged to think, ask questions, work hard and respect one another.</p><p>We value partnership between learners, parents, teachers and the wider community.</p><div class="notice"><b>Our motto:</b> Learn. Grow. Succeed. With Joy.</div></div>
   <div><img class="photo" src="school1.jpg" alt="Joy High School campus photograph" onerror="this.style.display='none'"></div>
  </div>
 </div>
</section>

<section class="soft" id="academics">
 <div class="container">
  <div class="section-head"><h2>Academic programme</h2><p>Learning information for families and students.</p></div>
  <div class="grid">
   <article class="card"><div class="icon">📘</div><h3>Senior 1</h3><p>Building strong foundations, study habits and confidence across the subjects offered by the school.</p></article>
   <article class="card"><div class="icon">📗</div><h3>Senior 2</h3><p>Developing understanding, independent learning and practical problem-solving skills.</p></article>
   <article class="card"><div class="icon">📙</div><h3>Senior 3</h3><p>Strengthening subject knowledge and preparing for senior-level academic demands.</p></article>
   <article class="card"><div class="icon">🎓</div><h3>Senior 4</h3><p>Supporting learners as they prepare for final assessments and their next steps.</p></article>
  </div>
  <p class="small">The school should publish its confirmed subjects, curriculum, examination arrangements and academic calendar here.</p>
 </div>
</section>

<section id="uniform">
 <div class="container">
  <div class="section-head"><h2>Our school identity</h2><p>Official uniform colours: green and white.</p></div>
  <div class="info-box uniform-section">
   <h3>🎓 Official School Uniform — Green &amp; White</h3>
   <p class="uniform-subtitle">A neat and recognisable school uniform helps learners represent their school community.</p>
   <div class="uniform-details">
    <div><h4>Boys' uniform</h4><p>White shirt, green trousers, black shoes and school badge.</p></div>
    <div><h4>Girls' uniform</h4><p>White blouse, green skirt, black shoes and school badge.</p></div>
    <div><h4>Sports uniform</h4><p>Green school T-shirt with shorts.</p></div>
   </div>
   <div class="uniform-image"><img src="uniform.jpg" alt="Joy High School green and white uniform" onerror="this.style.display='none'"></div>
   <div class="uniform-notice"><b>Uniform expectation</b><p>Uniform should be clean, neat and worn appropriately on school days. Families who need support with uniform arrangements should contact the school office.</p></div>
  </div>
 </div>
</section>

<section class="soft" id="policies">
 <div class="container">
  <div class="section-head"><h2>Our commitments</h2><p>Clear standards help create a safe and respectful school community.</p></div>
  <div class="grid">
   <div class="card highlight"><h3>Student wellbeing</h3><p>Students should be treated with dignity. Bullying, harassment, discrimination and violence should be addressed through fair school procedures.</p></div>
   <div class="card highlight"><h3>Child protection</h3><p>Student safety is a priority. Concerns should be reported promptly to the designated school safeguarding contact.</p></div>
   <div class="card highlight"><h3>Academic integrity</h3><p>We encourage honest work, attendance, punctuality, curiosity and respect for teachers and fellow learners.</p></div>
   <div class="card highlight"><h3>Parent partnership</h3><p>Parents and guardians are encouraged to communicate with the school and participate in supporting student progress.</p></div>
  </div>
 </div>
</section>

<section id="admissions">
 <div class="container">
  <div class="section-head"><h2>Admissions</h2><p>Contact the school to confirm current places, requirements and dates.</p></div>
  <div class="two">
   <div><h3>How to enquire</h3><ol><li>Contact the school office for the current application process.</li><li>Ask which documents are required for the learner's class.</li><li>Confirm fees, payment arrangements and important dates directly with the school.</li><li>Arrange a visit or meeting if available.</li></ol><p class="notice">Admission is subject to the school's verified requirements and available places.</p></div>
   <div class="card"><h3>Request admission information</h3>
    <form id="admissionForm">
     <label>Parent/guardian name<input required name="parent" autocomplete="name"></label>
     <label>Student name<input required name="student"></label>
     <label>Class of interest<select name="class"><option>Senior 1</option><option>Senior 2</option><option>Senior 3</option><option>Senior 4</option></select></label>
     <label>Phone number<input name="phone" inputmode="tel"></label>
     <button class="btn" type="submit">Prepare WhatsApp enquiry</button>
    </form>
    <p class="small">This form prepares a message for you. It does not submit or store information on this website.</p>
   </div>
  </div>
 </div>
</section>

<section class="soft" id="information">
 <div class="container">
  <div class="section-head"><h2>School information</h2><p>Confirm these details with the school office before relying on them.</p></div>
  <div class="grid">
   <div class="card"><h3>School leadership</h3><p><b>Head Teacher:</b> Teacher Tok Zyrox</p><p><b>Deputy:</b> Majok Joseph</p></div>
   <div class="card"><h3>School location</h3><p>Rumbek, Lakes State, South Sudan.</p><p class="small">Add the verified street or landmark description here.</p></div>
   <div class="card"><h3>School office</h3><p><b>Phone:</b> 0920698079</p><p><b>Email:</b> joyhighschool@gmail.com</p></div>
  </div>
  <div class="notice" style="margin-top:20px"><b>Transparency:</b> Add official registration or accreditation information only after verifying the documents and the correct issuing authority. Do not publish unverified claims, results, awards or facilities.</div>
 </div>
</section>

<section id="contact">
 <div class="container">
  <div class="section-head"><h2>Contact Joy High School</h2><p>We welcome enquiries from parents, guardians and members of the community.</p></div>
  <div class="grid">
   <div class="card"><h3>📍 Location</h3><p>Rumbek, Lakes State, South Sudan</p></div>
   <div class="card"><h3>📞 Telephone</h3><p><a href="tel:+211920698079">0920698079</a></p></div>
   <div class="card"><h3>✉️ Email</h3><p><a href="mailto:joyhighschool@gmail.com">joyhighschool@gmail.com</a></p></div>
  </div>
  <p style="text-align:center;margin-top:25px"><a class="btn" href="https://wa.me/211920698079" target="_blank" rel="noopener">Contact through WhatsApp</a></p>
 </div>
</section>
</main>

<footer>
 <div class="container">
  <div><b>JOY HIGH SCHOOL</b><p>Learn. Grow. Succeed. With Joy.</p><p class="small">Rumbek, Lakes State, South Sudan</p></div>
  <div><b>Our values</b><p>Respect • Discipline • Knowledge • Opportunity</p><p class="small">© <span id="year"></span> Joy High School. All rights reserved.</p></div>
 </div>
</footer>
<button id="top" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="Back to top">↑</button>
<script>
document.getElementById('year').textContent=new Date().getFullYear();
const topButton=document.getElementById('top');
window.addEventListener('scroll',()=>{topButton.style.display=window.scrollY>400?'block':'none'});
document.getElementById('admissionForm').addEventListener('submit',function(e){
 e.preventDefault();
 const d=new FormData(this);
 const message=`Joy High School admission enquiry%0AParent/Guardian: ${encodeURIComponent(d.get('parent'))}%0AStudent: ${encodeURIComponent(d.get('student'))}%0AClass: ${encodeURIComponent(d.get('class'))}%0APhone: ${encodeURIComponent(d.get('phone'))}`;
 window.open('https://wa.me/211920698079?text='+message,'_blank','noopener');
});
</script>
</body>
</html>
