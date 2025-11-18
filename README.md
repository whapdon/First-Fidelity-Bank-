<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>First Fidelity Bank — Cayman Islands</title>
  <meta name="description" content="First Fidelity Bank — Trusted banking and financial services in the Cayman Islands." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --brand:#0b4a6f;
      --accent:#0fa3b1;
      --muted:#6b7280;
      --bg:#f7fbfc;
      --surface:#ffffff;
      --radius:12px;
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      color-scheme: light;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,var(--bg),#ffffff);
      color:#082032;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
      font-size:16px;
    }
    /* Layout */
    header{
      background:linear-gradient(90deg, rgba(11,74,111,0.98), rgba(15,163,177,0.98));
      color:#fff;
      padding:18px 20px;
      position:sticky;
      top:0;
      z-index:40;
      box-shadow:0 6px 20px rgba(11,74,111,0.12);
    }
    .container{max-width:1100px;margin:0 auto;padding:0 20px}
    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
    }
    .brand{display:flex;gap:12px;align-items:center}
    .logo{
      width:46px;height:46px;border-radius:10px;background:#fff;display:flex;align-items:center;justify-content:center;
      box-shadow:0 3px 10px rgba(2,6,23,0.12);
      flex-shrink:0;
    }
    .brand h1{font-size:18px;margin:0;font-weight:700;letter-spacing:0.2px}
    nav ul{display:flex;gap:18px;list-style:none;margin:0;padding:0;align-items:center}
    nav a{color:rgba(255,255,255,0.95);text-decoration:none;font-weight:600}
    .cta{background:rgba(255,255,255,0.12);padding:8px 12px;border-radius:8px;color:#fff;border:1px solid rgba(255,255,255,0.06)}
    /* Mobile nav */
    .menu-toggle{display:none;background:transparent;border:0;color:#fff;font-weight:700}
    /* Hero */
    .hero{padding:56px 0 36px;display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center}
    .hero .kicker{display:inline-block;background:rgba(255,255,255,0.12);padding:6px 10px;border-radius:999px;font-weight:700;margin-bottom:12px;}
    .hero h2{font-size:34px;margin:0 0 14px;line-height:1.06}
    .hero p{color:var(--muted);margin:0 0 22px}
    .actions{display:flex;gap:12px;flex-wrap:wrap}
    .btn{padding:12px 16px;border-radius:10px;border:0;font-weight:700;cursor:pointer}
    .btn-primary{background:#fff;color:var(--brand)}
    .btn-outline{background:transparent;color:#fff;border:1px solid rgba(255,255,255,0.18)}
    /* Card */
    .card{background:var(--surface);border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(2,6,23,0.06);}
    /* Quick actions */
    .quick-actions{display:flex;gap:12px;flex-direction:column}
    .quick-actions a{display:block;padding:12px;border-radius:10px;text-decoration:none;font-weight:700;color:var(--brand);background:linear-gradient(180deg,#f7fbfc,#ffffff);border:1px solid #e6eef2}
    /* Services */
    .services{padding:36px 0}
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .service{background:linear-gradient(180deg,#ffffff,#f9feff);padding:18px;border-radius:12px;border:1px solid #e6f6f8}
    .service h3{margin:0 0 8px;font-size:18px}
    .service p{margin:0;color:var(--muted)}
    /* CTA bar */
    .cta-bar{margin:28px 0;padding:18px;background:linear-gradient(90deg,#0fa3b1,#0b4a6f);color:#fff;border-radius:12px;display:flex;justify-content:space-between;align-items:center}
    /* Contact / forms */
    form{display:grid;gap:10px}
    input,textarea,select{padding:10px;border-radius:8px;border:1px solid #cdd9de;font-size:15px}
    button[type="submit"]{background:var(--brand);color:#fff;padding:10px;border-radius:8px;border:0;font-weight:700;cursor:pointer}
    /* Footer */
    footer{padding:32px 0;color:var(--muted)}
    .footer-grid{display:grid;grid-template-columns:1fr 220px 220px;gap:18px;align-items:start}
    .small{font-size:13px;color:var(--muted)}
    /* Responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr; text-align:left}
      .grid{grid-template-columns:repeat(2,1fr)}
      nav ul{display:none}
      .menu-toggle{display:inline-block}
    }
    @media (max-width:640px){
      .grid{grid-template-columns:1fr}
      .footer-grid{grid-template-columns:1fr}
      .brand h1{font-size:16px}
    }
    /* tiny utility */
    .muted{color:var(--muted)}
    .pill{display:inline-block;padding:6px 10px;border-radius:999px;background:#eef9fa;border:1px solid #d9f1f2;font-weight:700}
  </style>
</head>
<body>
  <header role="banner">
    <div class="container nav" >
      <div class="brand" aria-label="First Fidelity Bank">
        <div class="logo" aria-hidden="true">
          <!-- simple SVG mark -->
          <svg width="36" height="36" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect x="2" y="2" width="44" height="44" rx="8" fill="#ffffff"/>
            <path d="M12 28 L24 14 L36 28" stroke="#0b4a6f" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
            <rect x="12" y="30" width="24" height="4" rx="2" fill="#0b4a6f"/>
          </svg>
        </div>
        <div>
          <h1>First Fidelity Bank</h1>
          <div class="small">Cayman Islands · Established 2025</div>
        </div>
      </div>

      <nav aria-label="Main navigation">
        <button class="menu-toggle" aria-expanded="false" aria-controls="main-nav" onclick="toggleMenu(this)">Menu</button>
        <ul id="main-nav">
          <li><a href="#services">Services</a></li>
          <li><a href="#apply">Apply</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#contact">Contact</a></li>
          <li><a class="cta" href="#login">Online Banking</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="container hero" aria-label="Hero">
      <div>
        <span class="kicker">Trusted · Secure · Personal</span>
        <h2>First Fidelity Bank — Banking with Cayman clarity</h2>
        <p>We provide personal & business banking, wealth management, and international services from the Cayman Islands. Secure online banking, dedicated relationship managers, and tailored financial solutions.</p>

        <div class="actions">
          <button class="btn btn-primary" onclick="document.getElementById('apply').scrollIntoView({behavior:'smooth'})">Open an Account</button>
          <button class="btn btn-outline" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Contact Sales</button>
        </div>

        <div style="margin-top:18px; display:flex; gap:10px; align-items:center;">
          <div class="pill">Licensed in Cayman Islands</div>
          <div class="small" style="margin-left:8px;">Member of the First Fidelity Group</div>
        </div>
      </div>

      <aside class="card quick-actions" aria-label="Quick actions">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
          <strong>Quick access</strong>
          <span class="small">Secure</span>
        </div>
        <a href="#login" aria-label="Login to online banking">Online Banking Login</a>
        <a href="#apply" aria-label="Apply for account">Apply for Account</a>
        <a href="#services" aria-label="See our services">View Services & Rates</a>
        <div style="margin-top:8px;font-size:13px;color:var(--muted)">For demo purposes only — contact First Fidelity Bank for full account opening and KYC.</div>
      </aside>
    </section>

    <section id="services" class="container services" aria-labelledby="services-heading">
      <h2 id="services-heading" style="margin:0 0 18px">Our services</h2>
      <div class="grid">
        <article class="service" aria-labelledby="s1">
          <h3 id="s1">Personal Banking</h3>
          <p>Checking & savings accounts, international wire transfer, debit cards, mobile banking, and dedicated customer support.</p>
        </article>

        <article class="service" aria-labelledby="s2">
          <h3 id="s2">Business & Corporate</h3>
          <p>Corporate accounts, treasury services, foreign currency solutions and trade finance tailored for international business.</p>
        </article>

        <article class="service" aria-labelledby="s3">
          <h3 id="s3">Wealth Management</h3>
          <p>Investment advisory, private banking, fiduciary services and cross-border wealth planning with experienced advisors.</p>
        </article>
      </div>
    </section>

    <section class="container" style="margin-top:24px">
      <div class="cta-bar card" role="region" aria-label="Call to action">
        <div>
          <strong style="font-size:18px">Start banking with First Fidelity</strong>
          <div class="small">Secure, regulated services from the Cayman Islands — get a relationship manager assigned today.</div>
        </div>
        <div>
          <button class="btn btn-primary" onclick="document.getElementById('apply').scrollIntoView({behavior:'smooth'})">Apply now</button>
        </div>
      </div>
    </section>

    <section id="apply" class="container" style="padding:36px 0">
      <div style="display:grid;grid-template-columns:1fr 420px;gap:24px">
        <div class="card" aria-labelledby="apply-heading">
          <h2 id="apply-heading">Account application (demo)</h2>
          <p class="muted">This is a sample front-end form to collect basic info. Do not submit real sensitive documents here — this is a prototype.</p>

          <form id="applicationForm" onsubmit="handleApplication(event)" novalidate>
            <label>Full name
              <input type="text" name="fullname" required placeholder="Jane Doe" />
            </label>

            <label>Email
              <input type="email" name="email" required placeholder="you@example.com" />
            </label>

            <label>Country of residence
              <select name="country" required>
                <option value="">Choose country</option>
                <option value="Cayman Islands">Cayman Islands</option>
                <option value="United Kingdom">United Kingdom</option>
                <option value="United States">United States</option>
                <option value="Other">Other</option>
              </select>
            </label>

            <label>Product interest
              <select name="product" required>
                <option value="personal">Personal banking</option>
                <option value="business">Business / Corporate</option>
                <option value="wealth">Wealth management</option>
              </select>
            </label>

            <label>Message (optional)
              <textarea name="message" rows="4" placeholder="Tell us about your needs (optional)"></textarea>
            </label>

            <div style="display:flex;gap:10px;align-items:center">
              <input id="consent" type="checkbox" required/>
              <label for="consent" class="small">I consent to First Fidelity Bank contacting me. (Demo only)</label>
            </div>

            <button type="submit">Submit application</button>
            <div id="appFeedback" class="small muted" style="margin-top:8px"></div>
          </form>
        </div>

        <aside class="card">
          <h3>Required documents</h3>
          <ul>
            <li>Proof of identity (passport or government ID)</li>
            <li>Proof of address (utility bill)</li>
            <li>Source of funds / employment details</li>
          </ul>
          <p class="small muted">Actual account opening requires KYC, AML checks and verification in accordance with Cayman Islands regulations.</p>
        </aside>
      </div>
    </section>

    <section id="about" class="container" style="padding:24px 0">
      <div class="card">
        <h2>About First Fidelity Bank</h2>
        <p>First Fidelity Bank is a private bank headquartered in the Cayman Islands offering tailored banking and wealth solutions for individuals and institutions. Our focus is security, compliance, and personalized service.</p>

        <h3 style="margin-top:18px">Our commitment</h3>
        <p class="muted">We adhere to strict compliance and anti-money-laundering standards. All accounts are subject to verification, and we work with regulatory partners in the Cayman Islands.</p>
      </div>
    </section>

    <section id="contact" class="container" style="padding:36px 0 80px">
      <div style="display:grid;grid-template-columns:1fr 340px;gap:24px">
        <div class="card">
          <h2>Contact us</h2>
          <p class="muted">For enquiries about account opening, business services or partnerships:</p>

          <form id="contactForm" onsubmit="handleContact(event)" novalidate>
            <label>Your name
              <input required name="name" placeholder="Full name" />
            </label>
            <label>Email
              <input required name="email" type="email" placeholder="you@example.com" />
            </label>
            <label>Message
              <textarea required name="message" rows="4" placeholder="How can we help?"></textarea>
            </label>
            <button type="submit">Send message</button>
            <div id="contactFeedback" class="small muted" style="margin-top:8px"></div>
          </form>
        </div>

        <aside class="card">
          <h3>Head office</h3>
          <div class="small">
            12 Harbour View Street<br>
            Grand Cayman, Cayman Islands
            <div style="margin-top:8px">Phone: +1 (345) 555-0123<br>Email: info@firstfidelity.ky</div>
          </div>

          <div style="margin-top:14px">
            <strong>Business hours</strong>
            <div class="small">Mon–Fri: 9:00 — 17:00 (GMT-5)</div>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <footer role="contentinfo">
    <div class="container">
      <div class="footer-grid">
        <div>
          <h3 style="margin:0 0 8px">First Fidelity Bank</h3>
          <div class="small">Headquartered in the Cayman Islands. Licensed and regulated. Customer security and privacy are our priority.</div>
          <div style="margin-top:12px" class="small">© <span id="year"></span> First Fidelity Bank. All rights reserved.</div>
        </div>

        <div>
          <h4 style="margin:0 0 8px">Products</h4>
          <ul style="list-style:none;padding:0;margin:0" class="small">
            <li>Savings & Checking</li>
            <li>Corporate Banking</li>
            <li>Wealth Management</li>
            <li>International Payments</li>
          </ul>
        </div>

        <div>
          <h4 style="margin:0 0 8px">Legal</h4>
          <div class="small">
            <a href="#" style="text-decoration:none;color:var(--muted)">Privacy policy</a><br>
            <a href="#" style="text-decoration:none;color:var(--muted)">Terms & conditions</a>
          </div>
        </div>
      </div>

      <div style="margin-top:18px" class="small muted">
        <strong>Prototype / Demo notice:</strong> This website is a design & front-end prototype only. It is not an operational banking system. Do not use it to submit real personal financial data. Real banks must implement secure servers, tested back-end systems, robust identity verification and regulatory compliance.
      </div>
    </div>
  </footer>

  <script>
    // small interactive bits
    document.getElementById('year').textContent = new Date().getFullYear();

    function toggleMenu(button){
      const nav = document.getElementById('main-nav');
      const expanded = button.getAttribute('aria-expanded') === 'true';
      button.setAttribute('aria-expanded', String(!expanded));
      if(!expanded){
        nav.style.display = 'flex';
        nav.style.flexDirection = 'column';
        nav.style.position = 'absolute';
        nav.style.right = '20px';
        nav.style.top = '72px';
        nav.style.background = 'rgba(11,74,111,0.98)';
        nav.style.padding = '12px';
        nav.style.borderRadius = '12px';
      } else {
        nav.style.display = '';
        nav.style.position = '';
        nav.style.background = '';
        nav.style.padding = '';
      }
    }

    function handleApplication(e){
      e.preventDefault();
      const f = e.target;
      const feedback = document.getElementById('appFeedback');
      // simple client-side validation demonstration
      if(!f.fullname.value || !f.email.value || !f.country.value){
        feedback.textContent = "Please complete all required fields.";
        return;
      }
      feedback.textContent = "Thanks! Your application request has been received (demo). A representative will contact you.";
      f.reset();
    }

    function handleContact(e){
      e.preventDefault();
      const f = e.target;
      const feedback = document.getElementById('contactFeedback');
      if(!f.name.value || !f.email.value || !f.message.value){
        feedback.textContent = "Please fill all fields.";
        return;
      }
      feedback.textContent = "Message sent (demo). We will respond soon.";
      f.reset();
    }

    // Accessibility: allow keyboard to close mobile nav by pressing Escape
    document.addEventListener('keydown', function(ev){
      if(ev.key === 'Escape'){
        const btn = document.querySelector('.menu-toggle');
        if(btn && btn.getAttribute('aria-expanded') === 'true') toggleMenu(btn);
      }
    });
  </script>
</body>
</html>
