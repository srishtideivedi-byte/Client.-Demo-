
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LUMORA | Modern Dining</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#f8f6f1;
 color:#25251f;
 font-family:'DM Sans',sans-serif;
 overflow-x:hidden;
}
nav{
 display:flex;justify-content:space-between;
 align-items:center;padding:22px 7%;
 position:absolute;top:0;width:100%;z-index:10;
}
.logo{font-size:25px;letter-spacing:4px;font-weight:700}
nav a{color:#292820;text-decoration:none;font-size:13px;margin-left:20px}
.hero{
 min-height:90vh;display:flex;align-items:center;
 padding:130px 8% 70px;position:relative;
 background:linear-gradient(100deg,#f8f6f1 35%,#e8e0d2);
 overflow:hidden;
}
.hero-content{position:relative;z-index:2;max-width:560px}
.tag{letter-spacing:4px;font-size:11px;color:#9a7045}
h1{
 font-family:'Playfair Display',serif;
 font-size:clamp(48px,9vw,90px);
 line-height:1.08;margin:25px 0;
 font-weight:500;
}
h1 span{color:#a47b50;font-style:italic}
.hero p{color:#716f67;line-height:1.8;max-width:420px}
.btn{
 display:inline-block;margin-top:30px;
 padding:16px 28px;background:#292820;color:white;
 text-decoration:none;font-size:12px;
 letter-spacing:2px;transition:.3s;
}
.btn:hover{background:#a47b50;transform:translateY(-4px)}
.hero-img{
 position:absolute;right:5%;top:17%;
 width:43%;height:70%;
 border-radius:48% 48% 10px 10px;
 background:url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1000') center/cover;
 box-shadow:0 25px 70px #51442c30;
 animation:float 5s ease-in-out infinite;
}
@keyframes float{
 0%,100%{transform:translateY(0)}
 50%{transform:translateY(-14px)}
}
section{padding:100px 8%}
.heading{text-align:center;margin-bottom:55px}
.heading small{letter-spacing:4px;color:#a47b50}
.heading h2{
 font:500 clamp(35px,6vw,55px) 'Playfair Display',serif;
 margin-top:15px;
}
.about{
 display:grid;grid-template-columns:1fr 1fr;
 gap:55px;align-items:center;
}
.about img{
 width:100%;height:420px;object-fit:cover;
 border-radius:5px;
}
.about p{color:#777;line-height:1.9;margin-top:20px}
.menu-grid{
 display:grid;grid-template-columns:repeat(3,1fr);
 gap:25px;
}
.food{
 background:white;padding:12px;
 transition:.4s;border-radius:5px;
}
.food:hover{transform:translateY(-10px);box-shadow:0 20px 35px #00000012}
.food img{width:100%;height:220px;object-fit:cover}
.food h3{font:23px 'Playfair Display',serif;margin:16px 5px 8px}
.food p{color:#888;font-size:13px;margin:0 5px 12px}
.price{color:#a47b50;font-weight:700;margin:5px}
.story{
 background:#292820;color:white;text-align:center;
}
.story p{max-width:650px;margin:25px auto;line-height:2;color:#d0c9bb}
.story h2{font:50px 'Playfair Display',serif}
.reserve{
 text-align:center;
 background:linear-gradient(120deg,#e9e1d5,#f8f6f1);
}
.reserve p{color:#777;margin-top:18px}
footer{
 padding:35px 8%;background:#22221d;
 color:#ddd;text-align:center;font-size:13px;
 line-height:2;
}
.reveal{
 opacity:0;transform:translateY(35px);
 transition:opacity .8s,transform .8s;
}
.reveal.show{opacity:1;transform:translateY(0)}
#particles{
 position:absolute;inset:0;width:100%;height:100%;
 pointer-events:none;z-index:1;
}
@media(max-width:750px){
 nav{padding:18px 5%}
 nav a{margin-left:9px;font-size:10px}
 .logo{font-size:19px}
 .hero{min-height:850px;align-items:flex-start}
 .hero-content{margin-top:35px}
 .hero-img{top:auto;bottom:30px;right:8%;width:84%;height:38%}
 .about{grid-template-columns:1fr}
 .about img{height:300px}
 .menu-grid{grid-template-columns:1fr}
 section{padding:75px 6%}
 .food img{height:240px}
}
</style>
</head>

<body>

<nav>
 <div class="logo">LUMORA.</div>
 <div>
  <a href="#home">HOME</a>
  <a href="#about">ABOUT</a>
  <a href="#menu">MENU</a>
  <a href="#contact">CONTACT</a>
 </div>
</nav>

<section class="hero" id="home">
 <canvas id="particles"></canvas>
 <div class="hero-content">
  <div class="tag">THE ART OF FINE DINING</div>
  <h1>Experience<br>the art of<br><span>taste.</span></h1>
  <p>
   Discover a world where exceptional flavours,
   beautiful atmosphere and unforgettable moments
   come together.
  </p>
  <a class="btn" href="#menu">EXPLORE MENU →</a>
 </div>
 <div class="hero-img"></div>
</section>

<section id="about" class="about reveal">
 <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=900" alt="Restaurant dining">
 <div>
  <div class="tag">OUR STORY</div>
  <h2 style="font:48px 'Playfair Display';margin-top:20px">
   More than food.<br>It's an experience.
  </h2>
  <p>
   At Lumora, every dish tells a story.
   We combine fresh ingredients, thoughtful
   preparation and beautiful presentation
   to create memorable dining experiences.
  </p>
  <a class="btn" href="#contact">DISCOVER MORE</a>
 </div>
</section>

<section id="menu">
 <div class="heading reveal">
  <small>OUR SPECIALITIES</small>
  <h2>Signature Menu</h2>
 </div>

 <div class="menu-grid">

  <div class="food reveal">
   <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=700" alt="Pasta">
   <h3>Italian Pasta</h3>
   <p>Fresh herbs and creamy sauce.</p>
   <div class="price">₹299</div>
  </div>

  <div class="food reveal">
   <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=700" alt="Salad">
   <h3>Garden Bowl</h3>
   <p>Fresh seasonal ingredients.</p>
   <div class="price">₹249</div>
  </div>

  <div class="food reveal">
   <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=700" alt="Pizza">
   <h3>Classic Pizza</h3>
   <p>Golden crust and rich toppings.</p>
   <div class="price">₹349</div>
  </div>

 </div>
</section>

<section class="story reveal">
 <div class="tag">MADE WITH PASSION</div>
 <h2>A Taste Worth Remembering.</h2>
 <p>
  Great food brings people together.
  Come for the flavours, stay for the moments.
  Your table is waiting.
 </p>
 <a class="btn" href="#contact">VISIT US</a>
</section>

<section class="reserve" id="contact">
 <div class="heading reveal">
  <small>MAKE A RESERVATION</small>
  <h2>Your table awaits.</h2>
  <p>Join us for an unforgettable dining experience.</p>
  <a class="btn" id="whatsapp" href="#">BOOK ON WHATSAPP →</a>
 </div>
</section>

<footer>
 <h2 style="font:30px 'Playfair Display'">LUMORA.</h2>
 <p>Modern Dining • Great Taste • Beautiful Moments</p>
 <p>Lucknow, India</p>
 <p>© 2026 LUMORA. Demo Website.</p>
</footer>

<script>
// Scroll reveal animation
const observer = new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   entry.target.classList.add('show');
  }
 });
},{threshold:0.12});

document.querySelectorAll('.reveal').forEach(el=>{
 observer.observe(el);
});

// WhatsApp booking demo
// Replace with actual business number
document.getElementById('whatsapp').href =
 'https://wa.me/91XXXXXXXXXX?text=Hello%2C%20I%20want%20to%20book%20a%20table.';

// Lightweight animated particles
const canvas=document.getElementById('particles');
const ctx=canvas.getContext('2d');
let dots=[];

function resize(){
 canvas.width=canvas.offsetWidth;
 canvas.height=canvas.offsetHeight;
 dots=Array.from({length:35},()=>({
  x:Math.random()*canvas.width,
  y:Math.random()*canvas.height,
  r:Math.random()*2+1,
  speed:Math.random()*.35+.1
 }));
}
function animate(){
 ctx.clearRect(0,0,canvas.width,canvas.height);
 dots.forEach(d=>{
  d.y-=d.speed;
  if(d.y<0)d.y=canvas.height;
  ctx.beginPath();
  ctx.arc(d.x,d.y,d.r,0,Math.PI*2);
  ctx.fillStyle='rgba(164,123,80,.35)';
  ctx.fill();
 });
 requestAnimationFrame(animate);
}
resize();
animate();
window.addEventListener('resize',resize);
</script>

</body>
</html>
