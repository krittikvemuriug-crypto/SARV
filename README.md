# SARV
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>SarV | Gentle, simple skincare</title>
<meta name="claude:search" content="Marketing and shop page for SarV, a new small-batch skincare brand. Visitors browse four starter products with ingredients, read the brand story and FAQ, and join a launch waitlist. Calm sage-green and off-white look with serif headings; similar to a Shopify skincare storefront or launch page.">
<meta name="description" content="SarV makes gentle, simple skincare with short ingredient lists. Join the launch waitlist.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lora:wght@500;600&display=swap">
<style>
:root{
  --bg:#FAF7F2; --surface:#FFFFFF; --text:#2B2B2B; --muted:#5C5C57;
  --sage:#8FA98B; --sage-ink:#2B2B2B; --clay:#E3B8A0; --blue:#A9CBD6; --line:#E6E0D6;
  --radius:16px; --serif:"Lora",Georgia,"Times New Roman",serif;
  --sans:system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#1D211D; --surface:#272C27; --text:#EEEAE3; --muted:#B5B3AC; --sage:#8FA98B; --sage-ink:#1D211D;
    --clay:#C99C85; --blue:#7FA3B0; --line:#3A403A; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#1D211D; --surface:#272C27; --text:#EEEAE3; --muted:#B5B3AC; --sage:#8FA98B; --sage-ink:#1D211D;
  --clay:#C99C85; --blue:#7FA3B0; --line:#3A403A; color-scheme:dark;
}
*,*::before,*::after{box-sizing:inherit}
html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 72px);scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font:1rem/1.6 var(--sans)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
img,svg{max-width:100%}
h1,h2,h3{font-family:var(--serif);line-height:1.2;margin:0 0 .6em;font-weight:600}
h1{font-size:clamp(2.1rem,6vw,3.4rem);letter-spacing:-.01em}
h2{font-size:clamp(1.6rem,4vw,2.2rem)}
h3{font-size:1.15rem}
p{margin:0 0 1em;max-width:62ch}
a{color:inherit}
:focus-visible{outline:3px solid var(--blue);outline-offset:3px;border-radius:6px}
.wrap{width:min(1100px,100% - 2.5rem);margin-inline:auto}
section{padding:4.5rem 0}
.lead{font-size:1.15rem;color:var(--muted)}

/* header */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:11;background:var(--bg);border-bottom:1px solid var(--line)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:1rem;min-height:64px}
.brand{display:flex;align-items:center;gap:.5rem;font-family:var(--serif);font-weight:600;font-size:1.25rem;text-decoration:none}
.brand svg{width:26px;height:26px;fill:var(--sage)}
nav ul{display:flex;gap:1.4rem;list-style:none;margin:0;padding:0}
nav a{text-decoration:none;font-size:.95rem;padding:.4rem 0}
nav a:hover{text-decoration:underline;text-underline-offset:4px}
@media (max-width:700px){nav li:not(:last-child){display:none}}

/* buttons */
.btn{display:inline-block;background:var(--sage);color:var(--sage-ink);border:0;border-radius:999px;padding:.8rem 1.5rem;font:600 1rem var(--sans);text-decoration:none;cursor:pointer}
.btn:hover{filter:brightness(1.07)}
.btn.alt{background:transparent;border:1.5px solid var(--sage);color:var(--text)}

/* hero */
.hero{padding:4rem 0 3rem}
.hero .wrap{display:grid;gap:3rem;align-items:center}
@media (min-width:860px){.hero .wrap{grid-template-columns:1.1fr .9fr}}
.hero .actions{display:flex;gap:.8rem;flex-wrap:wrap;margin-top:1.5rem}
.label{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:1.6rem;max-width:380px;margin-inline:auto;position:relative}
.label::before{content:"";position:absolute;inset:0 0 auto;height:10px;background:var(--sage);border-radius:var(--radius) var(--radius) 0 0}
.label h2{font-size:1.3rem;margin-top:.5rem}
.label ol{margin:0;padding:0;list-style:none;border-top:1px solid var(--line)}
.label li{display:flex;justify-content:space-between;gap:1rem;padding:.55rem 0;border-bottom:1px solid var(--line);font-size:.95rem}
.label li span:last-child{color:var(--muted)}
.label small{display:block;margin-top:.9rem;color:var(--muted)}

/* shop */
.shop{background:var(--surface);border-block:1px solid var(--line)}
.grid{display:grid;gap:1.5rem;grid-template-columns:repeat(auto-fit,minmax(240px,1fr))}
.card{background:var(--bg);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;display:flex;flex-direction:column}
.thumb{aspect-ratio:4/3;display:grid;place-items:center}
.thumb svg{width:84px;height:84px;fill:rgba(255,255,255,.85)}
.t1{background:var(--sage)}.t2{background:var(--blue)}.t3{background:var(--clay)}.t4{background:#B9B29F}
.card .body{padding:1.2rem;display:flex;flex-direction:column;gap:.5rem;flex:1}
.price{font-weight:600}
details{border-top:1px solid var(--line);padding:.7rem 0}
details summary{cursor:pointer;font-weight:600;list-style-position:inside}
details p{margin:.5rem 0 0;color:var(--muted)}
.card .btn{margin-top:auto;text-align:center}

/* promise + story */
.promise{display:grid;gap:1.5rem;grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
.promise div{border-left:4px solid var(--sage);padding-left:1rem}
.promise p{color:var(--muted);margin:0}
.story .wrap{display:grid;gap:2.5rem}
@media (min-width:860px){.story .wrap{grid-template-columns:1fr 1fr}}
.quote{background:var(--blue);color:#1F2B2F;border-radius:var(--radius);padding:2rem;font-family:var(--serif);font-size:1.4rem;line-height:1.4;align-self:start}

/* waitlist */
.waitlist{background:var(--clay);color:#2B2B2B}
.waitlist .wrap{display:grid;gap:2rem;align-items:center}
@media (min-width:860px){.waitlist .wrap{grid-template-columns:1fr 1fr}}
form{display:flex;flex-direction:column;gap:.8rem}
label{font-weight:600;font-size:.95rem}
input{width:100%;padding:.85rem 1rem;border:1.5px solid #7B6A5F;border-radius:12px;font:1rem var(--sans);background:#FFFDF9;color:#2B2B2B}
.waitlist .btn{background:#2B2B2B;color:#FAF7F2}
.msg{min-height:1.5em;font-weight:600;margin:0}

/* faq + contact */
.faq details{max-width:720px}
footer{border-top:1px solid var(--line);padding:2rem 0;color:var(--muted);font-size:.9rem}
footer .wrap{display:flex;flex-wrap:wrap;justify-content:space-between;gap:1rem}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="drop" viewBox="0 0 24 24"><path d="M12 2C9 7 5 10.5 5 15a7 7 0 0 0 14 0c0-4.500-4-8-7-13Z"/></symbol>
</svg>

<header>
  <div class="wrap bar">
    <a class="brand" href="#top" aria-label="SarV home"><svg aria-hidden="true"><use href="#drop"/></svg>SarV</a>
    <nav aria-label="Main"><ul>
      <li><a href="#shop">Shop</a></li>
      <li><a href="#story">Our story</a></li>
      <li><a href="#faq">FAQ</a></li>
      <li><a class="btn" href="#waitlist">Join waitlist</a></li>
    </ul></nav>
  </div>
</header>

<main id="top">
  <section class="hero">
    <div class="wrap">
      <div>
        <h1>Skincare with nothing to hide.</h1>
        <p class="lead">SarV makes a few gentle products with short ingredient lists, so your routine stays simple and you know what’s on your skin.</p>
        <div class="actions">
          <a class="btn" href="#waitlist">Get launch updates</a>
          <a class="btn alt" href="#shop">See the range</a>
        </div>
      </div>
      <aside class="label" aria-label="Example ingredient label">
        <h2>Barrier Serum</h2>
        <ol>
          <li><span>Water</span><span>base</span></li>
          <li><span>Glycerin</span><span>hydrates</span></li>
          <li><span>Niacinamide</span><span>supports skin barrier</span></li>
          <li><span>Panthenol</span><span>soothes</span></li>
          <li><span>Hyaluronic acid</span><span>hydrates</span></li>
        </ol>
        <small>Every product page lists the full ingredients like this.</small>
      </aside>
    </div>
  </section>

  <section class="shop" id="shop">
    <div class="wrap">
      <h2>The first four</h2>
      <p class="lead">A small range for sensitive and everyday skin. Prices are placeholders.</p>
      <div class="grid">
        <article class="card">
          <div class="thumb t1" role="img" aria-label="Illustration of a cleansing balm"><svg aria-hidden="true"><use href="#drop"/></svg></div>
          <div class="body">
            <h3>Gentle Cleansing Balm</h3>
            <p class="price">$14</p>
            <details><summary>Ingredients</summary><p>Jojoba oil, shea butter, oat extract, vitamin E.</p></details>
            <details><summary>How to use</summary><p>Massage onto dry skin, then rinse with lukewarm water. Use morning or night.</p></details>
            <!-- Swap href for a Stripe Payment Link or Snipcart/Shopify buy button -->
            <a class="btn" href="#waitlist">Reserve yours</a>
          </div>
        </article>
        <article class="card">
          <div class="thumb t2" role="img" aria-label="Illustration of a serum bottle"><svg aria-hidden="true"><use href="#drop"/></svg></div>
          <div class="body">
            <h3>Barrier Serum</h3>
            <p class="price">$18</p>
            <details><summary>Ingredients</summary><p>Water, glycerin, niacinamide, panthenol, hyaluronic acid.</p></details>
            <details><summary>How to use</summary><p>Press 3 to 4 drops onto clean skin before moisturiser. Patch test first.</p></details>
            <a class="btn" href="#waitlist">Reserve yours</a>
          </div>
        </article>
        <article class="card">
          <div class="thumb t3" role="img" aria-label="Illustration of a moisturiser jar"><svg aria-hidden="true"><use href="#drop"/></svg></div>
          <div class="body">
            <h3>Daily Moisture Cream</h3>
            <p class="price">$16</p>
            <details><summary>Ingredients</summary><p>Squalane, ceramides, shea butter, allantoin.</p></details>
            <details><summary>How to use</summary><p>Smooth a pea-sized amount over face and neck after serum.</p></details>
            <a class="btn" href="#waitlist">Reserve yours</a>
          </div>
        </article>
        <article class="card">
          <div class="thumb t4" role="img" aria-label="Illustration of a clay mask jar"><svg aria-hidden="true"><use href="#drop"/></svg></div>
          <div class="body">
            <h3>Soft Clay Mask</h3>
            <p class="price">$15</p>
            <details><summary>Ingredients</summary><p>Kaolin clay, oat powder, aloe, chamomile.</p></details>
            <details><summary>How to use</summary><p>Apply a thin layer once a week, leave 8 minutes, rinse well.</p></details>
            <a class="btn" href="#waitlist">Reserve yours</a>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section>
    <div class="wrap">
      <h2>Our promise</h2>
      <div class="promise">
        <div><h3>Short lists</h3><p>Each product has only the ingredients it needs.</p></div>
        <div><h3>Honest claims</h3><p>We say what a product does, and nothing it can’t prove.</p></div>
        <div><h3>Less waste</h3><p>Recyclable or refillable packaging, wherever we can.</p></div>
        <div><h3>Fair prices</h3><p>Simple routines that don’t need a big budget.</p></div>
      </div>
    </div>
  </section>

  <section class="story" id="story">
    <div class="wrap">
      <div>
        <h2>Our story</h2>
        <p>SarV started with a small team tired of confusing routines, long ingredient lists and big promises.</p>
        <p>We’re launching with a handful of products made in small batches. We’d rather do four things well than forty things loudly.</p>
        <p>Tell us what your skin needs. Early members help shape what we make next.</p>
      </div>
      <p class="quote">“If you can’t read the label, it shouldn’t be on your face.”</p>
    </div>
  </section>

  <section class="waitlist" id="waitlist">
    <div class="wrap">
      <div>
        <h2>Join the launch waitlist</h2>
        <p>Be first to know when we open, and get early-member pricing.</p>
      </div>
      <form id="wl" novalidate>
        <label for="name">First name</label>
        <input id="name" name="name" autocomplete="given-name" required>
        <label for="email">Email</label>
        <input id="email" name="email" type="email" autocomplete="email" required>
        <!-- To collect real signups, set: action="https://formspree.io/f/YOUR_ID" method="POST" -->
        <button class="btn" type="submit">Join the waitlist</button>
        <p class="msg" id="msg" role="status" aria-live="polite"></p>
      </form>
    </div>
  </section>

  <section class="faq" id="faq">
    <div class="wrap">
      <h2>Questions</h2>
      <details><summary>Is it suitable for sensitive skin?</summary><p>We design for sensitive skin, but everyone is different. Patch test any new product first.</p></details>
      <details><summary>When do you launch and where do you ship?</summary><p>Launch date and shipping regions will be announced to the waitlist first.</p></details>
      <details><summary>What is your returns policy?</summary><p>Full details will be published before launch. Unopened items will be returnable.</p></details>
      <details><summary>Is the packaging recyclable?</summary><p>We’re aiming for recyclable or refillable packaging across the range.</p></details>
    </div>
  </section>

  <section id="contact" style="padding-top:0">
    <div class="wrap">
      <h2>Contact</h2>
      <p>Questions or press enquiries: <a href="mailto:hello@sarv.example">hello@sarv.example</a></p>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">
    <span>© 2026 SarV. Placeholder brand.</span>
    <span><a href="#faq">Shipping and returns</a> · <a href="#contact">Contact</a></span>
  </div>
</footer>

<script>
(function(){
  var form=document.getElementById("wl"),msg=document.getElementById("msg");
  form.addEventListener("submit",function(e){
    e.preventDefault();
    var name=form.name.value.trim(),email=form.email.value.trim();
    if(!name){msg.textContent="Enter your first name.";form.name.focus();return;}
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){msg.textContent="Enter a valid email address.";form.email.focus();return;}
    msg.textContent="Thanks, "+name+". You’re on the list.";
    form.reset();
  });
})();
</script>
</body>
</html>
