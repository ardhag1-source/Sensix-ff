# Sensix-ff
Pelicinhp pantes buat ff
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sinsix FF - Pelicin HP Free Fire</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #ff6b00;
            --secondary: #1a1a2e;
            --accent: #00d4ff;
            --dark: #0f3460;
            --light: #e6e6e6;
        }

        body {
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            color: var(--light);
            min-height: 100vh;
            padding-bottom: 50px;
        }

        header {
            background-color: rgba(15, 20, 46, 0.9);
            padding: 20px;
            text-align: center;
            border-bottom: 3px solid var(--primary);
            position: sticky;
            top: 0;
            z-index: 100;
            backdrop-filter: blur(10px);
        }

        .logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin-bottom: 10px;
        }

        .logo i {
            font-size: 2.5rem;
            color: var(--primary);
        }

        .logo h1 {
            font-size: 2.2rem;
            background: linear-gradient(to right, var(--primary), var(--accent));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 10px rgba(255, 107, 0, 0.3);
        }

        .tagline {
            font-size: 1.1rem;
            color: var(--accent);
            margin-bottom: 10px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .intro {
            text-align: center;
            padding: 30px 20px;
            margin-bottom: 40px;
            background: rgba(15, 52, 96, 0.5);
            border-radius: 15px;
            border-left: 5px solid var(--primary);
            border-right: 5px solid var(--accent);
        }

        .intro h2 {
            font-size: 2rem;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .intro p {
            font-size: 1.1rem;
            line-height: 1.6;
            max-width: 800px;
            margin: 0 auto;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }

        .feature-card {
            background: rgba(26, 26, 46, 0.8);
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
        }

        .feature-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
            box-shadow: 0 15px 30px rgba(255, 107, 0, 0.2);
        }

        .feature-icon {
            font-size: 3.5rem;
            color: var(--accent);
            margin-bottom: 20px;
            display: inline-block;
            background: rgba(0, 212, 255, 0.1);
            width: 100px;
            height: 100px;
            line-height: 100px;
            border-radius: 50%;
        }

        .feature-card h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .feature-card p {
            font-size: 1rem;
            line-height: 1.5;
            margin-bottom: 20px;
            color: #ccc;
        }

        .feature-list {
            text-align: left;
            margin-top: 15px;
        }

        .feature-list li {
            margin-bottom: 10px;
            padding-left: 25px;
            position: relative;
        }

        .feature-list li:before {
            content: "✓";
            color: var(--accent);
            position: absolute;
            left: 0;
            font-weight: bold;
        }

        .btn {
            display: inline-block;
            background: linear-gradient(to right, var(--primary), #ff8c42);
            color: white;
            padding: 12px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            margin-top: 10px;
            box-shadow: 0 5px 15px rgba(255, 107, 0, 0.4);
        }

        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(255, 107, 0, 0.6);
        }

        .btn i {
            margin-right: 8px;
        }

        .activation-section {
            background: rgba(15, 52, 96, 0.7);
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            margin-top: 40px;
            border: 2px dashed var(--accent);
        }

        .activation-section h2 {
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--accent);
        }

        .code-display {
            background: rgba(0, 0, 0, 0.5);
            border-radius: 10px;
            padding: 20px;
            margin: 25px 0;
            font-family: monospace;
            font-size: 1.3rem;
            letter-spacing: 2px;
            border: 1px solid var(--primary);
            color: var(--accent);
            overflow-x: auto;
        }

        .steps {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }

        .step {
            background: rgba(26, 26, 46, 0.9);
            border-radius: 10px;
            padding: 20px;
            width: 220px;
            text-align: center;
        }

        .step-number {
            display: inline-block;
            width: 40px;
            height: 40px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            line-height: 40px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        footer {
            text-align: center;
            margin-top: 50px;
            padding: 20px;
            color: #aaa;
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .warning {
            background: rgba(255, 0, 0, 0.1);
            border-left: 4px solid red;
            padding: 15px;
            margin: 20px 0;
            border-radius: 5px;
            text-align: left;
        }

        .warning h4 {
            color: #ff5555;
            margin-bottom: 8px;
        }

        @media (max-width: 768px) {
            .features {
                grid-template-columns: 1fr;
            }
            
            .logo h1 {
                font-size: 1.8rem;
            }
            
            .intro h2 {
                font-size: 1.6rem;
            }
            
            .step {
                width: 100%;
                max-width: 300px;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <i class="fas fa-fire"></i>
            <h1>SINSIX FF</h1>
        </div>
        <p class="tagline">Pelicin HP Free Fire - Headshot Mudah & Stabil</p>
    </header>

    <div class="container">
        <section class="intro">
            <h2>Tingkatkan Performa Free Fire di HP Anda!</h2>
            <p>Sinsix FF adalah solusi untuk meningkatkan performa permainan Free Fire di perangkat mobile Anda. Dapatkan sensasi gameplay yang lebih lancar, responsif, dan akurat untuk headshot maksimal!</p>
        </section>

        <section class="features">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-tachometer-alt"></i>
                </div>
                <h3>PELICIN HP</h3>
                <p>Optimasi sistem untuk meningkatkan FPS dan mengurangi lag secara signifikan.</p>
                <div class="feature-list">
                    <li>Meningkatkan FPS hingga 60%</li>
                    <li>Mengurangi lag dan delay</li>
                    <li>Stabilkan koneksi jaringan</li>
                    <li>Optimasi penggunaan RAM</li>
                </div>
                <button class="btn activate-btn" data-feature="pelicin"><i class="fas fa-play"></i> Aktifkan</button>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-crosshairs"></i>
                </div>
                <h3>HEADSHOT AKURAT</h3>
                <p>Teknologi aiming canggih untuk meningkatkan akurasi tembakan headshot.</p>
                <div class="feature-list">
                    <li>Aiming otomatis lebih presisi</li>
                    <li>Recoil control maksimal</li>
                    <li>Target lock pada musuh</li>
                    <li>Sensitivity setting optimal</li>
                </div>
                <button class="btn activate-btn" data-feature="headshot"><i class="fas fa-play"></i> Aktifkan</button>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-magic"></i>
                </div>
                <h3>HP JADI LINCIN</h3>
                <p>Transformasi total performa HP untuk gameplay ultra smooth seperti PC.</p>
                <div class="feature-list">
                    <li>Grafik maksimal tanpa lag</li>
                    <li>Response time super cepat</li>
                    <li>Touchscreen optimization</li>
                    <li>Battery performance boost</li>
                </div>
                <button class="btn activate-btn" data-feature="lincin"><i class="fas fa-play"></i> Aktifkan</button>
            </div>
        </section>

        <div class="warning">
            <h4><i class="fas fa-exclamation-triangle"></i> Peringatan Penting</h4>
            <p>Gunakan fitur ini dengan bijak. Kami tidak bertanggung jawab atas akun yang terkena banned. Disarankan untuk menggunakan akun alternatif saat mencoba fitur-fitur ini. Semua fitur ini gratis dan tidak memerlukan root.</p>
        </div>

        <section class="activation-section">
            <h2><i class="fas fa-code"></i> Aktivasi Fitur</h2>
            <p>Setelah menekan tombol aktifkan di atas, salin kode di bawah ini dan ikuti langkah-langkah aktivasi:</p>
            
            <div class="code-display" id="codeDisplay">
                Kode akan muncul di sini setelah memilih fitur
            </div>
            
            <p>Salin kode di atas dan ikuti langkah-langkah berikut:</p>
            
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h4>Buka Free Fire</h4>
                    <p>Masuk ke lobby Free Fire</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h4>Buka Chat</h4>
                    <p>Tekan tombol chat di lobby</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h4>Tempel Kode</h4>
                    <p>Tempel kode di kolom chat</p>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <h4>Aktifkan</h4>
                    <p>Kirim chat dan restart game</p>
                </div>
            </div>
        </section>
    </div>

    <footer>
        <p>Sinsix FF &copy; 2023 - Tools Optimasi Free Fire Gratis</p>
        <p>Website ini hanya untuk hiburan dan edukasi. Tidak ada kaitan dengan Garena Free Fire.</p>
    </footer>

    <script>
        // Kode aktivasi untuk setiap fitur
        const featureCodes = {
            pelicin: "SINSIX-PLC-2023-X9A7B2C8",
            headshot: "SINSIX-HS-2023-D4E5F6G7",
            lincin: "SINSIX-LCN-2023-H8I9J0K1"
        };
        
        // Nama fitur lengkap
        const featureNames = {
            pelicin: "PELICIN HP",
            headshot: "HEADSHOT AKURAT",
            lincin: "HP JADI LINCIN"
        };
        
        // Menangani klik tombol aktivasi
        document.querySelectorAll('.activate-btn').forEach(button => {
            button.addEventListener('click', function() {
                const feature = this.getAttribute('data-feature');
                const code = featureCodes[feature];
                const name = featureNames[feature];
                
                // Update tampilan kode
                document.getElementById('codeDisplay').textContent = code;
                
                // Animasi untuk tombol yang diklik
                this.innerHTML = '<i class="fas fa-check"></i> Diaktifkan';
                this.style.background = 'linear-gradient(to right, #00b09b, #96c93d)';
                
                // Reset tombol lain
                document.querySelectorAll('.activate-btn').forEach(btn => {
                    if (btn !== this) {
                        btn.innerHTML = '<i class="fas fa-play"></i> Aktifkan';
                        btn.style.background = 'linear-gradient(to right, var(--primary), #ff8c42)';
                    }
                });
                
                // Notifikasi
                showNotification(`Fitur ${name} berhasil diaktifkan! Salin kode dan ikuti langkah aktivasi.`);
            });
        });
        
        // Fungsi notifikasi
        function showNotification(message) {
            // Buat elemen notifikasi
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background: rgba(26, 26, 46, 0.95);
                color: var(--accent);
                padding: 15px 20px;
                border-radius: 10px;
                border-left: 5px solid var(--primary);
                box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
                z-index: 1000;
                font-weight: bold;
                max-width: 350px;
                transform: translateX(400px);
                transition: transform 0.5s ease;
            `;
            notification.innerHTML = `<i class="fas fa-check-circle"></i> ${message}`;
            
            document.body.appendChild(notification);
            
            // Animasi masuk
            setTimeout(() => {
                notification.style.transform = 'translateX(0)';
            }, 100);
            
            // Animasi keluar setelah 5 detik
            setTimeout(() => {
                notification.style.transform = 'translateX(400px)';
                setTimeout(() => {
                    document.body.removeChild(notification);
                }, 500);
            }, 5000);
        }
        
        // Generate kode acak saat halaman dimuat
        function generateRandomCode(prefix) {
            const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
            let code = prefix + '-';
            for (let i = 0; i < 10; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }
        
        // Inisialisasi kode acak saat halaman dimuat
        window.onload = function() {
            // Update kode dengan nilai acak
            featureCodes.pelicin = generateRandomCode('SINSIX-PLC');
            featureCodes.headshot = generateRandomCode('SINSIX-HS');
            featureCodes.lincin = generateRandomCode('SINSIX-LCN');
            
            // Tampilkan kode default
            document.getElementById('codeDisplay').textContent = "Pilih fitur untuk mendapatkan kode aktivasi";
        };
    </script>
</body>
</html>
