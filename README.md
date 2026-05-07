<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMKN 2 Tembilahan - Sekolah Menengah Kejuruan Negeri 2 Tembilahan</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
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
            font-weight: bold;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #ffd700;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%231e3c72" width="1200" height="600"/><text x="600" y="300" font-family="Arial" font-size="40" fill="white" text-anchor="middle" dy=".3em">SMKN 2 TEMBILAHAN</text></svg>');
            background-size: cover;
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
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            background: #ffd700;
            color: #1e3c72;
            padding: 1rem 2rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(255,215,0,0.4);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* Section */
        section {
            padding: 5rem 0;
        }

        .section-title {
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
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        .card i {
            font-size: 3rem;
            color: #1e3c72;
            margin-bottom: 1rem;
        }

        .card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #1e3c72;
        }

        /* Jurusan */
        .jurusan-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .jurusan-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2.5rem;
            border-radius: 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .jurusan-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: rgba(255,255,255,0.1);
            transform: rotate(30deg);
            transition: transform 0.3s;
        }

        .jurusan-card:hover::before {
            transform: rotate(30deg) translate(20px, 20px);
        }

        .jurusan-card h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            position: relative;
            z-index: 2;
        }

        .jurusan-card ul {
            text-align: left;
            position: relative;
            z-index: 2;
            margin-top: 1rem;
        }

        .jurusan-card li {
            margin-bottom: 0.5rem;
            padding-left: 1.5rem;
            position: relative;
        }

        .jurusan-card li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: #ffd700;
            font-weight: bold;
        }

        /* Kontak */
        .kontak {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
        }

        .kontak-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .kontak-item {
            text-align: center;
            padding: 2rem;
        }

        .kontak-item i {
            font-size: 3rem;
            color: #ffd700;
            margin-bottom: 1rem;
        }

        .kontak-item a {
            color: #ffd700;
            text-decoration: none;
            font-size: 1.2rem;
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: white;
            text-align: center;
            padding: 2rem 0;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">
                <i class="fas fa-graduation-cap"></i> SMKN 2 Tembilahan
            </div>
            <ul class="nav-links">
                <li><a href="#home">Beranda</a></li>
                <li><a href="#visi-misi">Visi & Misi</a></li>
                <li><a href="#jurusan">Jurusan</a></li>
                <li><a href="#kontak">Kontak</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>SMKN 2 Tembilahan</h1>
            <p>Sekolah Menengah Kejuruan Negeri Terbaik di Tembilahan</p>
            <a href="#jurusan" class="cta-button">Lihat Jurusan Kami</a>
        </div>
    </section>

    <!-- Visi Misi -->
    <section id="visi-misi" class="visi-misi">
        <div class="container">
            <h2 class="section-title">Visi & Misi</h2>
            <div class="visi-misi-grid">
                <div class="card">
                    <i class="fas fa-eye"></i>
                    <h3>Visi</h3>
                    <p>"Menjadi sekolah kejuruan unggul yang berwawasan global, berlandaskan iman dan takwa serta berprestasi di tingkat nasional pada tahun 2030."</p>
                </div>
                <div class="card">
                    <i class="fas fa-bullseye"></i>
                    <h3>Misi</h3>
                    <ul>
                        <li>Menyelenggarakan pendidikan yang berorientasi pada kebutuhan industri</li>
                        <li>Mengembangkan karakter siswa berlandaskan iman dan takwa</li>
                        <li>Meningkatkan kompetensi guru dan tenaga kependidikan</li>
                        <li>Membangun kerja sama dengan dunia usaha dan industri</li>
                        <li>Mengoptimalkan penggunaan sarana dan prasarana</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Jurusan -->
    <section id="jurusan">
        <div class="container">
            <h2 class="section-title">Jurusan Unggulan</h2>
            <div class="jurusan-grid">
                <div class="jurusan-card">
                    <h3>Teknik Komputer dan Jaringan</h3>
                    <ul>
                        <li>Praktikum 70% - Teori 30%</li>
                        <li>Berlisensi Cisco Networking Academy</li>
                        <li>Magang di perusahaan ternama</li>
                        <li>Sertifikasi kompetensi internasional</li>
                        <li>Prospek kerja: Network Engineer, IT Support</li>
                    </ul>
                </div>
                <div class="jurusan-card">
                    <h3>Rekayasa Perangkat Lunak</h3>
                    <ul>
                        <li>Pelatihan pemrograman modern</li>
                        <li>Proyek aplikasi real</li>
                        <li>Kerjasama dengan perusahaan IT</li>
                        <li>Kompetisi programming nasional</li>
                        <li>Prospek kerja: Software Developer, Web Programmer</li>
                    </ul>
                </div>
                <div class="jurusan-card">
                    <h3>Multimedia</h3>
                    <ul>
                        <li>Studio desain profesional</li>
                        <li>Software Adobe Original</li>
                        <li>Produksi video dan animasi</li>
                        <li>Portofolio individu siswa</li>
                        <li>Prospek kerja: Graphic Designer, Video Editor</li>
                    </ul>
                </div>
                <div class="jurusan-card">
                    <h3>Akuntansi dan Keuangan</h3>
                    <ul>
                        <li>Software akuntansi MYOB & Accurate</li>
                        <li>Praktik di Kantor Akuntan Publik</li>
                        <li>Sertifikasi Brevet Pajak</li>
                        <li>Lomba akuntansi tingkat nasional</li>
                        <li>Prospek kerja: Akuntan, Staff Keuangan</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Kontak -->
    <section id="kontak" class="kontak">
        <div class="container">
            <h2 class="section-title" style="color: white;">Informasi Kontak</h2>
            <div class="kontak-grid">
                <div class="kontak-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <h3>Alamat</h3>
                    <p>Jl. Jend. Sudirman No. 123<br>Tembilahan, Kab. Indragiri Hilir<br>Riau 29281</p>
                </div>
                <div class="kontak-item">
                    <i class="fas fa-phone"></i>
                    <h3>Telepon</h3>
                    <p><a href="tel:+62766812345">(0766) 812345</a><br>
                    <a href="tel:+628123456789">0812-3456-7890</a></p>
                </div>
                <div class="kontak-item">
                    <i class="fas fa-envelope"></i>
                    <h3>Email</h3>
                    <p><a href="mailto:info@smkn2tembilahan.sch.id">info@smkn2tembilahan.sch.id</a></p>
                </div>
                <div class="kontak-item">
                    <i class="fas fa-globe"></i>
                    <h3>Media Sosial</h3>
                    <p>
                        <a href="#"><i class="fab fa-facebook" style="font-size: 2rem; margin: 0 1rem;"></i></a>
                        <a href="#"><i class="fab fa-instagram" style="font-size: 2rem; margin: 0 1rem;"></i></a>
                        <a href="#"><i class="fab fa-youtube" style="font-size: 2rem; margin: 0 1rem;"></i></a>
                        <a href="#"><i class="fab fa-whatsapp" style="font-size: 2rem; margin: 0 1rem;"></i></a>
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 SMKN 2 Tembilahan. Hak Cipta Dilindungi. <i class="fas fa-heart" style="color: #ff4757;"></i></p>
        </div>
    </footer>

    <script>
        // Smooth scrolling untuk navigasi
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
            });
        });

        // Navbar scroll effect
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(30, 60, 114, 0.95)';
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.background = 'linear-gradient(135deg, #1e3c72 0%, #2a5298 100%)';
                header.style.backdropFilter = 'none';
            }
        });
    </script>
</body>
</html>
