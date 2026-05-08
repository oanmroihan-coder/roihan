
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMKN 2 Tembilahan - Sekolah Menengah Kejuruan Negeri 2 Tembilahan</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }

        .logo i {
            margin-right: 10px;
            font-size: 2rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #ffd700;
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background: white;
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%231e3c72" width="1200" height="600"/><circle fill="%232a5298" cx="200" cy="150" r="80"/><circle fill="%23ffd700" cx="1000" cy="400" r="60"/><path fill="%2333ccff" d="M300 500Q400 450 500 500Q600 450 700 500Q800 450 900 500"/></svg>');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 80px;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .cta-button {
            display: inline-block;
            background: #ffd700;
            color: #1e3c72;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.3s;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(255,215,0,0.4);
        }

        /* Sections */
        section {
            padding: 80px 0;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #1e3c72;
        }

        /* Visi Misi */
        .visi-misi {
            background: #f8f9fa;
        }

        .visi-misi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .card {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
            height: 100%;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        .card i {
            font-size: 3rem;
            color: #ffd700;
            margin-bottom: 1.5rem;
        }

        .card h3 {
            font-size: 1.5rem;
            color: #1e3c72;
            margin-bottom: 1rem;
        }

        /* Jurusan */
        .jurusan-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .jurusan-card {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .jurusan-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .jurusan-card:hover::before {
            left: 100%;
        }

        .jurusan-card:hover {
            transform: scale(1.05);
        }

        .jurusan-card i {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .jurusan-card h3 {
            font-size: 1.4rem;
            margin-bottom: 1rem;
        }

        /* Footer */
        footer {
            background: #1e3c72;
            color: white;
            text-align: center;
            padding: 3rem 0 1rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h4 {
            margin-bottom: 1rem;
            color: #ffd700;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hamburger {
                display: flex;
            }

            .nav-links {
                position: fixed;
                left: -100%;
                top: 70px;
                flex-direction: column;
                background-color: #1e3c72;
                width: 100%;
                text-align: center;
                transition: 0.3s;
                padding: 2rem 0;
            }

            .nav-links.active {
                left: 0;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .visi-misi-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">
                <i class="fas fa-graduation-cap"></i>
                SMKN 2 Tembilahan
            </div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Beranda</a></li>
                <li><a href="#visi-misi">Visi & Misi</a></li>
                <li><a href="#jurusan">Jurusan</a></li>
                <li><a href="#kontak">Kontak</a></li>
            </ul>
            <div class="hamburger" id="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Selamat Datang di SMKN 2 Tembilahan</h1>
            <p>Membangun Masa Depan Melalui Keterampilan Vokasi Unggul</p>
            <a href="#jurusan" class="cta-button">Lihat Jurusan Kami</a>
        </div>
    </section>

    <!-- Visi Misi -->
    <section id="visi-misi" class="visi-misi">
        <div class="container">
            <h2><i class="fas fa-eye"></i> Visi & Misi</h2>
            <div class="visi-misi-grid">
                <div class="card">
                    <i class="fas fa-binoculars"></i>
                    <h3>Visi</h3>
                    <p>"Menjadi Pusat Keunggulan Pendidikan Vokasi yang Unggul, Berwawasan Global, dan Berlandaskan Iman serta Takwa kepada Tuhan Yang Maha Esa pada Tahun 2030."</p>
                </div>
                <div class="card">
                    <i class="fas fa-bullseye"></i>
                    <h3>Misi</h3>
                    <p>1. Menyelenggarakan pendidikan vokasi yang berkualitas dan berstandar internasional.<br>
                       2. Mengembangkan kompetensi siswa melalui kurikulum yang relevan dengan kebutuhan industri.<br>
                       3. Menanamkan nilai-nilai agama, moral, dan etika kerja yang tinggi.<br>
                       4. Membangun kerja sama strategis dengan dunia usaha dan industri.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Jurusan -->
    <section id="jurusan" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;">
        <div class="container">
            <h2 style="color: white;"><i class="fas fa-briefcase"></i> Program Keahlian</h2>
            <div class="jurusan-grid">
                <div class="jurusan-card">
                    <i class="fas fa-network-wired"></i>
                    <h3>Teknik Komputer Jaringan<br>& Telekomunikasi</h3>
                    <p>Ahli dalam jaringan komputer, sistem telekomunikasi, dan keamanan siber.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-leaf"></i>
                    <h3>Teknik Energi Biomassa</h3>
                    <p>Pengolahan energi terbarukan dari biomassa untuk masa depan berkelanjutan.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-cogs"></i>
                    <h3>Teknik Pemesinan</h3>
                    <p>Spesialis mesin perkakas dan manufaktur presisi industri.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-car"></i>
                    <h3>Teknik Otomotif</h3>
                    <p>Teknisi kendaraan bermotor modern dan sistem kendali elektronik.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-map-marked-alt"></i>
                    <h3>Teknik Geomatika</h3>
                    <p>Ahli pengukuran tanah, pemetaan digital, dan GIS.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-drafting-compass"></i>
                    <h3>Teknik Desain &<br>Permodelan Informasi Bangunan</h3>
                    <p>Desain arsitektur 3D dan Building Information Modeling (BIM).</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-video"></i>
                    <h3>Teknik Audio Video</h3>
                    <p>Produksi multimedia, broadcasting, dan sistem audiovisual.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-bolt"></i>
                    <h3>Teknik Instalasi<br>Tenaga Listrik</h3>
                    <p>Pemasangan dan perawatan sistem kelistrikan industri.</p>
                </div>
                <div class="jurusan-card">
                    <i class="fas fa-motorcycle"></i>
                    <h3>Teknik Kendaraan Ringan</h3>
                    <p>Servis dan perawatan sepeda motor serta kendaraan ringan.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="kontak">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>SMKN 2 Tembilahan</h4>
                    <p>Sekolah Menengah Kejuruan Negeri 2 Tembilahan berdedikasi mencetak tenaga kerja siap pakai yang berkualitas.</p>
                </div>
                <div class="footer-section">
                    <h4>Hubungi Kami</h4>
                    <p><i class="fas fa-phone"></i> (0768) 123456<br>
                    <i class="fas fa-envelope"></i> info@smkn2tembilahan.sch.id<br>
                    <i class="fas fa-map-marker-alt"></i> Jl. Pendidikan No. 2, Tembilahan</p>
                </div>
                <div class="footer-section">
                    <h4>Ikuti Kami</h4>
                    <div style="font-size: 1.5rem; margin-top: 1rem;">
                        <a href="#" style="color: white; margin: 0 10px;"><i class="fab fa-facebook"></i></a>
                        <a href="#" style="color: white; margin: 0 10px;"><i class="fab fa-instagram"></i></a>
                        <a href="#" style="color: white; margin: 0 10px;"><i class="fab fa-youtube"></i></a>
                        <a href="#" style="color: white; margin: 0 10px;"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
            </div>
            <p>&copy; 2024 SMKN 2 Tembilahan. All Rights Reserved.</p>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('navLinks');

        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
                navLinks.classList.remove('active');
            });
        });

        // Navbar background on scroll
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(30, 60, 114, 0.95)';
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.background = 'linear-gradient(135deg, #1e3c72 0%, #2a5298 100%)';
                header.style.backdropFilter = 'none';
            }
        });

        // Animate cards on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.card, .jurusan-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(card);
        });
    </script>
</body>
</html>
