<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Jajanan Khas Indonesia</title>
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
    <style>
        /* ── Reset & Base ── */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Poppins', system-ui, -apple-system, sans-serif;
            background: #f8f3ed;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px;
        }

        /* ── Card Container ── */
        .card {
            max-width: 720px;
            width: 100%;
            background: #ffffff;
            border-radius: 32px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.10), 0 8px 24px rgba(0, 0, 0, 0.06);
            padding: 40px 36px 32px;
            transition: transform 0.2s ease;
        }

        .card:hover {
            transform: translateY(-4px);
        }

        /* ── Header ── */
        .header {
            text-align: center;
            margin-bottom: 28px;
            position: relative;
        }

        .header::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, #e67e22, #f1c40f);
            border-radius: 4px;
            margin: 14px auto 0;
        }

        .header h1 {
            font-size: 28px;
            font-weight: 700;
            color: #2d1b0e;
            letter-spacing: 1px;
        }

        .header h1 i {
            color: #e67e22;
            margin-right: 8px;
        }

        .header .subtitle {
            font-size: 14px;
            color: #8b7a6b;
            margin-top: 4px;
            font-weight: 400;
            letter-spacing: 0.5px;
        }

        /* ── Snack Grid ── */
        .snack-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 12px;
            margin: 20px 0 28px;
        }

        .snack-item {
            background: #fdf8f3;
            padding: 12px 10px;
            border-radius: 16px;
            text-align: center;
            font-size: 15px;
            font-weight: 500;
            color: #3d2a1a;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
            border: 1px solid #f0e8e0;
            transition: all 0.2s ease;
            cursor: default;
            letter-spacing: 0.3px;
        }

        .snack-item:hover {
            background: #fef6ed;
            border-color: #e67e22;
            box-shadow: 0 4px 14px rgba(230, 126, 34, 0.12);
            transform: scale(1.02);
        }

        .snack-item .emoji {
            display: block;
            font-size: 20px;
            margin-bottom: 4px;
        }

        /* ── Divider ── */
        .divider {
            border: none;
            height: 2px;
            background: linear-gradient(90deg, transparent, #e8ddd0, transparent);
            margin: 10px 0 22px;
        }

        /* ── Contact Info ── */
        .contact {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 18px 28px;
            padding: 16px 12px 4px;
            border-radius: 20px;
            background: #fcf8f4;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 14px;
            color: #3d2a1a;
            background: #ffffff;
            padding: 8px 18px 8px 14px;
            border-radius: 40px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
            border: 1px solid #efe6dc;
            transition: all 0.2s ease;
        }

        .contact-item:hover {
            border-color: #d4b8a0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
        }

        .contact-item i {
            font-size: 18px;
            color: #e67e22;
            width: 22px;
            text-align: center;
        }

        .contact-item .label {
            font-weight: 300;
            color: #8b7a6b;
            margin-right: 2px;
        }

        .contact-item .value {
            font-weight: 600;
            color: #2d1b0e;
        }

        /* ── Footer ── */
        .footer {
            text-align: center;
            margin-top: 20px;
            font-size: 12px;
            color: #b8a89a;
            letter-spacing: 0.5px;
        }

        .footer i {
            color: #e67e22;
            font-size: 11px;
        }

        /* ── Responsive ── */
        @media (max-width: 540px) {
            .card {
                padding: 24px 18px 20px;
                border-radius: 24px;
            }

            .header h1 {
                font-size: 22px;
            }

            .snack-grid {
                grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
                gap: 10px;
            }

            .snack-item {
                font-size: 13px;
                padding: 10px 6px;
            }

            .contact {
                flex-direction: column;
                gap: 10px;
                padding: 12px 8px;
            }

            .contact-item {
                width: 100%;
                justify-content: center;
                padding: 8px 12px;
                font-size: 13px;
            }
        }

        @media (max-width: 400px) {
            .snack-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 8px;
            }

            .snack-item {
                font-size: 12px;
                padding: 8px 4px;
            }
        }
    </style>
</head>
<body>

    <div class="card">

        <!-- ===== HEADER ===== -->
        <div class="header">
            <h1>
                <i class="fas fa-utensils"></i> Jajanan Khas Indonesia
            </h1>
            <div class="subtitle">🇮🇩 19 cita rasa tradisional</div>
        </div>

        <!-- ===== SNACK GRID ===== -->
        <div class="snack-grid">

            <div class="snack-item"><span class="emoji">🍘</span>Cireng</div>
            <div class="snack-item"><span class="emoji">🫕</span>Tahu Gejrot</div>
            <div class="snack-item"><span class="emoji">🍡</span>Luis</div>
            <div class="snack-item"><span class="emoji">🥟</span>Cehil</div>
            <div class="snack-item"><span class="emoji">🍢</span>Batagar</div>
            <div class="snack-item"><span class="emoji">🥗</span>Bala-bala</div>
            <div class="snack-item"><span class="emoji">🌯</span>Risol</div>
            <div class="snack-item"><span class="emoji">🧁</span>Putu Ayu</div>
            <div class="snack-item"><span class="emoji">🍙</span>Lemper</div>
            <div class="snack-item"><span class="emoji">🧇</span>Kue Mangkok</div>
            <div class="snack-item"><span class="emoji">🍩</span>Onde-onde</div>
            <div class="snack-item"><span class="emoji">🥞</span>Dadar Gulung</div>
            <div class="snack-item"><span class="emoji">🍡</span>Cilok</div>
            <div class="snack-item"><span class="emoji">🥞</span>Martabak Manis</div>
            <div class="snack-item"><span class="emoji">🍟</span>Kerupuk</div>
            <div class="snack-item"><span class="emoji">🍯</span>Jalabia</div>
            <div class="snack-item"><span class="emoji">🧺</span>Jajanan Pasar</div>
            <div class="snack-item"><span class="emoji">🍬</span>Peyeum</div>
            <div class="snack-item"><span class="emoji">🥞</span>Serabi</div>

        </div>

        <hr class="divider" />

        <!-- ===== CONTACT ===== -->
        <div class="contact">

            <div class="contact-item">
                <i class="fas fa-user"></i>
                <span class="label">Nama</span>
                <span class="value">Chenlyn Dominiq Gultom</span>
            </div>

            <div class="contact-item">
                <i class="fas fa-envelope"></i>
                <span class="label">Email</span>
                <span class="value">dominiqgultom@gmail.com</span>
            </div>

            <div class="contact-item">
                <i class="fas fa-phone-alt"></i>
                <span class="label">Telepon</span>
                <span class="value">0831 9229 1980</span>
            </div>

        </div>

        <!-- ===== FOOTER ===== -->
        <div class="footer">
            <i class="fas fa-heart"></i> &nbsp;Kuliner Nusantara &nbsp; <i class="fas fa-heart"></i>
        </div>

    </div>

</body>
</html>
