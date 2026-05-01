# Wedding-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sukumar & Naga Komali Wedding</title>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Great+Vibes&family=Montserrat:wght@300;600&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <canvas id="particle-canvas"></canvas>
    <div id="flower-rain"></div>
    <div class="radha-krishna-overlay"></div>

    <main class="content">
        <header class="hero">
            <div class="hero-box">
                <p class="ornament gold-text">|| SHUBHAMASTU ||</p>
                <h1 class="script-font gold-text">Sukumar & Naga Komali</h1>
                <div class="date-badge">13 MAY 2026</div>
                <p class="muhurtham">Night at 10:06 PM | Dhanishta Nakshatra</p>
            </div>
        </header>

        <section class="card-glass reveal">
            <div class="host-section">
                <h2 class="gold-text">Sri Marella BhaskaraChari & Srimathi Vijayalakshmi</h2>
                <p class="loc-small">Seshasayana Nagar, Vinayak Road, Kaluvayi, Nellore District</p>
            </div>
            
            <p class="invite-msg">Cordially invite you to the wedding of their son</p>
            
            <div class="couple-grid">
                <div class="person">
                    <h3 class="gold-text ornament">Chi. Sukumar, CA</h3>
                    <p class="lineage">Grandson of Late Sri Marella Gurunadham & Saraswathamma</p>
                </div>
                <div class="and gold-text script-font">With</div>
                <div class="person">
                    <h3 class="gold-text ornament">Chi. La. Sow. Naga Komali, B.Sc.</h3>
                    <p class="lineage">Daughter of Sri Velpuri Srinivasa Rao & Vijayalakshmi (Podili)</p>
                </div>
            </div>
        </section>

        <section class="timeline">
            <h2 class="section-title gold-text ornament">Sacred Ceremonies</h2>
            <div class="timeline-grid">
                <div class="event-card glass reveal">
                    <div class="step">STEP 01</div>
                    <h3>Upanayanam</h3>
                    <p class="gold-text">10-05-2026 | Sunday</p>
                    <p>6:00 AM – 8:00 AM</p>
                    <p class="place">Residence: Kaluvayi Town</p>
                </div>
                <div class="event-card glass reveal highlight">
                    <div class="step">STEP 02</div>
                    <h3>Wedding Ceremony</h3>
                    <p class="gold-text">13-05-2026 | Wednesday</p>
                    <p>Night at 10:06 PM</p>
                    <p class="place">Sri Sai Balaji Mandapam, Podili City</p>
                </div>
                <div class="event-card glass reveal">
                    <div class="step">STEP 03</div>
                    <h3>Grand Reception</h3>
                    <p class="gold-text">15-05-2026 | Friday</p>
                    <p>6:30 PM Onwards</p>
                    <p class="place">Uma Maheswara Mandapam, Kaluvayi Town</p>
                </div>
            </div>
        </section>

        <section class="maps">
            <h2 class="section-title gold-text ornament">Live Venue Navigation</h2>
            <div class="map-grid">
                <div class="map-item glass reveal">
                    <h4>Sri Sai Balaji Kalyana Mandapam</h4>
                    <p class="city-info">Radham Road, Podili City, Markapuram Dist.</p>
                    <div class="map-box">
                        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3856.3268800537036!2d79.60537967590827!3d15.5996020!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bb539423c10332f%3A0x675c9429497e68e0!2sSri%20Sai%20Balaji%20Kalyana%20Mandapam!5e0!3m2!1sen!2sin!4v1714190000000!5m2!1sen!2sin" width="100%" height="250" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
                    </div>
                    <a href="https://maps.app.goo.gl/YourExactPodiliLink" class="nav-btn">Navigate to Podili City Venue</a>
                </div>

                <div class="map-item glass reveal">
                    <h4>Uma Maheswara Kalyana Mandapam</h4>
                    <p class="city-info">Kaluvayi Town, Nellore District</p>
                    <div class="map-box">
                        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3864.8876543210!2d79.4000000!3d14.6000000!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTTCsDM2JzAwLjAiTiA3OcKwMjQnMDAuMCJF!5e0!3m2!1sen!2sin!4v1714190000000!5m2!1sen!2sin" width="100%" height="250" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
                    </div>
                    <a href="https://maps.app.goo.gl/YourExactKaluvayiLink" class="nav-btn">Navigate to Kaluvayi Town Venue</a>
                </div>
            </div>
        </section>

        <footer class="footer reveal">
            <p>Hosts: Alluru Ranjith Kumar & Marella Family</p>
            <h3 class="gold-text script-font">Bless the Couple with your presence!</h3>
        </footer>
    </main>

    <script src="script.js"></script>
</body>
</html>
*css start here*:root {
    --bg-divine: #fdf5e6; /* Divine Sandalwood Cream */
    --gold: #d4af37;
    --gold-bright: #f9e29a;
}

body {
    margin: 0; padding: 0; background-color: var(--bg-divine);
    color: #4b3621; font-family: 'Montserrat', sans-serif;
    overflow-x: hidden;
}

#particle-canvas { position: fixed; top: 0; left: 0; z-index: -2; }

.radha-krishna-overlay {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background: url('https://i.imgur.com/your-radha-krishna-pic.png') center/contain no-repeat;
    opacity: 0.08; z-index: -1;
}

.gold-text {
    background: linear-gradient(to right, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.glass {
    background: rgba(255, 255, 255, 0.4);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(212, 175, 55, 0.3);
    border-radius: 20px;
    padding: 30px;
}

.hero { height: 100vh; display: flex; align-items: center; justify-content: center; text-align: center; }
.date-badge { display: inline-block; padding: 10px 40px; border: 2px solid var(--gold); border-radius: 50px; font-weight: bold; margin: 20px 0; }

.timeline-grid, .map-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-top: 40px; }

.event-card.highlight { border: 2px solid var(--gold); background: rgba(212, 175, 55, 0.08); }
.step { font-size: 0.8rem; font-weight: bold; color: var(--gold); letter-spacing: 2px; }

.map-box iframe { border-radius: 15px; border: 2px solid var(--gold); margin: 15px 0; }

.nav-btn {
    display: inline-block; padding: 12px 25px; background: var(--gold);
    color: #fff; text-decoration: none; border-radius: 30px; font-weight: bold;
}

.petal { position: fixed; background: #ffc0cb; border-radius: 150% 0 150% 0; pointer-events: none; z-index: 100; }
.script-font { font-family: 'Great Vibes', cursive; font-size: 4rem; }
.ornament { font-family: 'Cinzel Decorative', cursive; }
*// 1. 3D GOLD PARTICLES
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('particle-canvas'), alpha: true });
renderer.setSize(window.innerWidth, window.innerHeight);

const particlesGeo = new THREE.BufferGeometry();
const count = 1500;
const posArray = new Float32Array(count * 3);
for(let i=0; i<count * 3; i++) {
    posArray[i] = (Math.random() - 0.5) * 10;
}
particlesGeo.setAttribute('position', new THREE.BufferAttribute(posArray, 3));
const material = new THREE.PointsMaterial({ size: 0.005, color: '#d4af37' });
const mesh = new THREE.Points(particlesGeo, material);
scene.add(mesh);
camera.position.z = 2.5;

function animateParticles() {
    requestAnimationFrame(animateParticles);
    mesh.rotation.y += 0.001;
    renderer.render(scene, camera);
}
animateParticles();

// 2. FLOWER FALLING
function createPetal() {
    const petal = document.createElement('div');
    petal.classList.add('petal');
    document.getElementById('flower-rain').appendChild(petal);
    petal.style.left = Math.random() * window.innerWidth + 'px';
    petal.style.width = Math.random() * 15 + 10 + 'px';
    petal.style.height = petal.style.width;

    gsap.to(petal, {
        y: window.innerHeight + 50,
        x: '+=100',
        rotation: 360,
        duration: Math.random() * 5 + 5,
        onComplete: () => petal.remove()
    });
}
setInterval(createPetal, 400);

// 3. SCROLL REVEALS
gsap.registerPlugin(ScrollTrigger);
document.querySelectorAll('.reveal').forEach(el => {
    gsap.from(el, { scrollTrigger: el, opacity: 0, y: 70, duration: 1.5 });
});
html start here *
