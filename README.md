<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>The Mars Overseas — Hajj | Umrah | Visas | Work</title>
  <meta name="description" content="The Mars Overseas - Hajj, Umrah, Visit Visa and Work Permit services. Contact via WhatsApp: +92 333 3937711" />
  <style>
    *{box-sizing:border-box;margin:0;padding:0}
    body{font-family:Arial, Helvetica, sans-serif;background:#f6f9fb;color:#0b1220;line-height:1.5}
    .wrap{max-width:1100px;margin:18px auto;padding:18px}
    header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo-img{height:72px}
    .title{font-weight:800;font-size:18px}
    .subtitle{color:#64748b;font-size:13px}
    nav{display:flex;gap:10px;align-items:center}
    nav a{padding:8px 12px;border-radius:8px;color:#0b1220;text-decoration:none;font-weight:600}
    .lang-btn{padding:6px 10px;border-radius:8px;border:1px solid #e6eef6;cursor:pointer;background:white}
    .hero{display:grid;grid-template-columns:1fr 340px;gap:20px;margin-top:18px;align-items:start}
    .card{background:white;padding:18px;border-radius:12px;box-shadow:0 8px 24px rgba(2,6,23,0.06);border:1px solid #eef6f7}
    .lead{color:#475569;margin-bottom:10px}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;background:#0ea5a4;color:#fff;font-weight:800;text-decoration:none}
    .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-top:18px}
    .service{background:white;padding:14px;border-radius:10px;border:1px solid #eaf6f6}
    .pkg-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px;margin-top:14px}
    .pkg{background:#fff;padding:14px;border-radius:10px;border:1px solid #e8f6f6}
    .contact-grid{display:grid;grid-template-columns:1fr 320px;gap:12px;margin-top:14px}
    input,select,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef6;margin-bottom:8px}
    .contact-grid button{width:100%;padding:12px;border-radius:10px;border:none;background:#0ea5a4;color:white;font-weight:800}
    footer{text-align:center;color:#64748b;margin-top:20px;padding:12px}
    .wa-float{position:fixed;right:18px;bottom:18px;width:64px;height:64px;border-radius:50%;background:#25D366;display:flex;align-items:center;justify-content:center;box-shadow:0 10px 30px rgba(0,0,0,0.15);z-index:60}
    .wa-float img{width:36px;height:36px}
    @media (max-width:980px){.hero{grid-template-columns:1fr}.contact-grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="wrap">
    <!-- Header -->
    <header>
      <div class="brand">
        <!-- Put your approved logo image in same folder and name it logo.png -->
        <img src="logo.png" alt="The Mars Overseas Logo" class="logo-img" onerror="this.style.display='none'">
        <div>
          <div class="title">The Mars Overseas</div>
          <div class="subtitle">Employment Promoters — Licence No. OP&amp;HRD/4615/KAR</div>
        </div>
      </div>

      <nav aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#packages">Packages</a>
        <a href="#contact">Contact</a>
        <button id="langBtn" class="lang-btn">اردو</button>
      </nav>
    </header>

    <!-- HERO -->
    <section id="home" class="hero">
      <div class="card">
        <h1 style="margin-bottom:6px">Welcome to The Mars Overseas</h1>
        <p class="lead">Your trusted partner for Hajj, Umrah, Visit Visas and Work Permit services. Transparent fees and full documentation support.</p>

        <div style="margin-top:12px">
          <a class="btn" href="#contact" onclick="scrollToSection('contact')">Get a Quote / Contact</a>
        </div>

        <div style="margin-top:16px" class="card">
          <strong>Owner / Proprietor:</strong> Malik Saifullah<br>
          <strong>Licence:</strong> OP&amp;HRD/4615/KAR<br>
          <strong>WhatsApp:</strong> +92 333 3937711 (click the green button)<br>
          <strong>Phone:</strong> +92 306 3937711<br>
          <strong>Email:</strong> <a href="mailto:themarsoverseas@gmail.com">themarsoverseas@gmail.com</a>, <a href="mailto:maliksaifullah@yahoo.com">maliksaifullah@yahoo.com</a>
        </div>
      </div>

      <aside class="card">
        <h3>Quick Booking</h3>
        <form id="quickForm" onsubmit="submitQuick(event)">
          <input type="text" id="q_name" placeholder="Full name" required>
          <input type="tel" id="q_phone" placeholder="Phone (WhatsApp)" required>
          <select id="q_service">
            <option>Hajj Package</option>
            <option>Umrah Package</option>
            <option>Visit Visa</option>
            <option>Work Permit</option>
          </select>
          <input id="q_budget" type="text" placeholder="Budget (optional)">
          <button type="submit">Request Callback (opens WhatsApp)</button>
        </form>

        <div style="margin-top:12px;font-size:14px;color:#475569">
          <strong>Office:</strong><br>
          Office #16, Firdos Mahal (Near Bombay Hotel), 46 Lilly Road, Fatima Jinnah Road, Cantt Karachi.
        </div>
      </aside>
    </section>

    <!-- Services -->
    <section id="services" style="margin-top:18px">
      <h2>Our Services</h2>
      <div class="services">
        <div class="service">
          <h3>Hajj Packages</h3>
          <p class="lead">Complete packages with flights, accommodation, transport and guided rituals.</p>
          <div><strong>Starting price:</strong> PKR 200,000 (customize)</div>
        </div>
        <div class="service">
          <h3>Umrah Packages</h3>
          <p class="lead">Short & long-duration Umrah packages — economy to premium hotels near Haram.</p>
          <div><strong>Starting price:</strong> PKR 200,000 (customize)</div>
        </div>
        <div class="service">
          <h3>Visit Visa Assistance</h3>
          <p class="lead">Family and business visit visas — documentation & embassy submission.</p>
          <div><strong>Starting price:</strong> PKR 200,000 (customize)</div>
        </div>
        <div class="service">
          <h3>Work Visa & Placements</h3>
          <p class="lead">Job sourcing, contract review and pre-departure training.</p>
          <div><strong>Starting price:</strong> PKR 200,000 (customize)</div>
        </div>
      </div>
    </section>

    <!-- Packages (sample cards) -->
    <section id="packages" style="margin-top:18px">
      <h2>Popular Packages</h2>
      <div class="pkg-grid">
        <div class="pkg">
          <h4>Hajj — Economy Group</h4>
          <p>Shared accommodation, group transport, guided rituals.</p>
          <div style="font-weight:800">PKR 1,250,000</div>
          <a class="btn" href="#" onclick="bookWhatsApp('Hajj — Economy Group')">Book Now (WhatsApp)</a>
        </div>

        <div class="pkg">
          <h4>Umrah — 7 Days (Standard)</h4>
          <p>Return flights, 3-star hotel, Ziyarats optional.</p>
          <div style="font-weight:800">PKR 95,000</div>
          <a class="btn" href="#" onclick="bookWhatsApp('Umrah — 7 Days (Standard)')">Book Now (WhatsApp)</a>
        </div>

        <div class="pkg">
          <h4>Visit Visa — Family</h4>
          <p>Document prep, embassy submission, follow-ups.</p>
          <div style="font-weight:800">PKR 28,000 (service fee)</div>
          <a class="btn" href="#" onclick="bookWhatsApp('Visit Visa — Family')">Book Now (WhatsApp)</a>
        </div>

        <div class="pkg">
          <h4>Work Permit — Basic Placement</h4>
          <p>Job sourcing, contract verification, pre-departure training.</p>
          <div style="font-weight:800">Contact for quote</div>
          <a class="btn" href="#" onclick="bookWhatsApp('Work Permit — Basic Placement')">Contact (WhatsApp)</a>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section style="margin-top:18px">
      <h2>What our clients say</h2>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px">
        <div class="card">
          <strong>Ahmed R.</strong>
          <p style="color:#475569;margin-top:8px">"Mars Overseas made our Hajj smooth — excellent hotels and guides."</p>
        </div>
        <div class="card">
          <strong>Fatima S.</strong>
          <p style="color:#475569;margin-top:8px">"Fast visa processing and great support. Recommended."</p>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" style="margin-top:18px">
      <h2>Contact & Inquiry</h2>
      <div class="contact-grid">
        <div class="card">
          <form id="contactForm" onsubmit="submitContact(event)">
            <input id="cname" type="text" placeholder="Full name" required>
            <input id="cemail" type="email" placeholder="Email (optional)">
            <input id="cphone" type="tel" placeholder="Phone (WhatsApp preferred)" required>
            <select id="cservice">
              <option>Hajj</option><option>Umrah</option><option>Visit Visa</option><option>Work Permit</option>
            </select>
            <textarea id="cmsg" rows="4" placeholder="Message / Questions"></textarea>
            <button type="submit">Send Inquiry (opens WhatsApp)</button>
          </form>
        </div>

        <aside class="card">
          <h3>Office</h3>
          <p style="margin:6px 0"><strong>Address:</strong><br>
            Office #16, Firdos Mahal (Near Bombay Hotel), 46 Lilly Road, Fatima Jinnah Road, Cantt Karachi.</p>
          <p style="margin:6px 0"><strong>Proprietor:</strong> Malik Saifullah</p>
          <p style="margin:6px 0"><strong>Phones:</strong><br>
            +92-333-3937711 (WhatsApp) <br> +92-306-3937711</p>
          <p style="margin:6px 0"><strong>Emails:</strong><br>
            <a href="mailto:themarsoverseas@gmail.com">themarsoverseas@gmail.com</a><br>
            <a href="mailto:maliksaifullah@yahoo.com">maliksaifullah@yahoo.com</a></p>
        </aside>
      </div>
    </section>

    <footer>
      &copy; <span id="yr"></span> The Mars Overseas • All Rights Reserved • Licence OP&amp;HRD/4615/KAR
    </footer>
  </div>

  <!-- WhatsApp Floating Button -->
  <a class="wa-float" id="waFloat" href="https://wa.me/923333937711" target="_blank" aria-label="WhatsApp">
    <img src="https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/whatsapp.svg" alt="WhatsApp">
  </a>

  <script>
    // Fill year
    document.getElementById('yr').textContent = new Date().getFullYear();

    // WhatsApp number (international, no +)
    const WA_NUMBER = '923333937711';

    function bookWhatsApp(pkgName){
      const text = encodeURIComponent('Hello, I want to book: ' + pkgName + '\\nPlease contact me.\\nName: \\nPhone: ');
      const url = 'https://wa.me/' + WA_NUMBER + '?text=' + text;
      window.open(url, '_blank');
    }

    // Quick booking form -> open WhatsApp chat with details
    function submitQuick(e){
      e.preventDefault();
      const name = document.getElementById('q_name').value || '';
      const phone = document.getElementById('q_phone').value || '';
      const service = document.getElementById('q_service').value || '';
      const budget = document.getElementById('q_budget').value || '';
      const msg = 'Quick Booking Request\\nName: ' + name + '\\nPhone: ' + phone + '\\nService: ' + service + '\\nBudget: ' + budget;
      const url = 'https://wa.me/' + WA_NUMBER + '?text=' + encodeURIComponent(msg);
      window.open(url, '_blank');
      document.getElementById('quickForm').reset();
    }

    // Contact form -> open WhatsApp chat
    function submitContact(e){
      e.preventDefault();
      const name = document.getElementById('cname').value || '';
      const email = document.getElementById('cemail').value || '';
      const phone = document.getElementById('cphone').value || '';
      const service = document.getElementById('cservice').value || '';
      const msg = document.getElementById('cmsg').value || '';
      const text = 'Inquiry\\nName: ' + name + '\\nEmail: ' + email + '\\nPhone: ' + phone + '\\nService: ' + service + '\\nMessage: ' + msg;
      window.open('https://wa.me/' + WA_NUMBER + '?text=' + encodeURIComponent(text), '_blank');
      document.getElementById('contactForm').reset();
    }

    // Language toggle (simple): English <-> اردو
    const translations = {
      en: {
        home:'Home',services:'Services',packages:'Packages',contact:'Contact',
        hero_title:'Trusted travel & visa services — plan your journey with The Mars Overseas',
        hero_lead:'Hajj & Umrah specialists, visit visas, and vetted work-permit placements. Transparent pricing, group bookings, and full support from application to arrival.',
        quick_btn:'Request Callback (opens WhatsApp)',
        contact_title:'Contact & Inquiry'
      },
      ur: {
        home:'ہوم',services:'سروسز',packages:'پیکجز',contact:'رابطہ',
        hero_title:'Mars Overseas کے ساتھ اپنا سفر پلان کریں — قابلِ اعتماد ویزا و سفری خدمات',
        hero_lead:'حج و عمرہ کے ماہرین، وزٹ ویزا اور ورک پرمٹ میں مدد۔ شفاف قیمتیں، گروپ بُکنگ اور مکمل رہنمائی۔',
        quick_btn:'فوری بُکنگ (WhatsApp کھلے گا)',
        contact_title:'رابطہ و انکوائری'
      }
    };

    let current = 'en';
    const langBtn = document.getElementById('langBtn');
    function setLang(l){
      current = l;
      const map = translations[l];
      // small set of elements to translate
      document.querySelector('[href="#packages"]').textContent = map.packages;
      document.querySelector('[href="#services"]').textContent = map.services;
      document.querySelector('[href="#contact"]').textContent = map.contact;
      document.querySelector('#home .hero-card')?.remove(); // safe no-op
      // hero texts
      document.querySelector('#home h1').textContent = (l==='en') ? 'Welcome to The Mars Overseas' : 'Mars Overseas میں خوش آمدید';
      document.querySelector('#home .lead').textContent = map.hero_lead;
      langBtn.textContent = (l==='en') ? 'اردو' : 'English';
    }
    langBtn.addEventListener('click', ()=> setLang(current==='en'?'ur':'en'));
    setLang('en');

    function scrollToSection(id){
      const el = document.getElementById(id);
      if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
    }
  </script>
</body>
</html>
