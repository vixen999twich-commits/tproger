[index.html](https://github.com/user-attachments/files/28004566/index.html)
# tproger[19.05.2026 13:52] .: <!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>ООО ПК Инженерные Решения | Проектирование и консалтинг</title>
    <!-- Шрифты и стили -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #F5F7FC;
            color: #1A2C3E;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 32px;
        }

        /* header & nav */
        header {
            background: #FFFFFF;
            box-shadow: 0 1px 3px rgba(0,0,0,0.04), 0 2px 6px rgba(0,0,0,0.02);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav-wrapper {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 18px 0;
            flex-wrap: wrap;
            gap: 16px;
        }

        .logo-area h1 {
            font-size: 22px;
            font-weight: 700;
            letter-spacing: -0.3px;
            color: #0A2540;
        }

        .logo-area p {
            font-size: 12px;
            color: #5A6E85;
            letter-spacing: 0.3px;
            margin-top: 4px;
        }

        .nav-links {
            display: flex;
            gap: 32px;
            align-items: center;
            flex-wrap: wrap;
        }

        .nav-links a {
            text-decoration: none;
            font-weight: 500;
            color: #1F2F3E;
            transition: 0.2s;
            font-size: 15px;
        }

        .nav-links a:hover {
            color: #1E6F5C;
        }

        .btn-outline {
            background: transparent;
            border: 1.5px solid #1E6F5C;
            padding: 8px 20px;
            border-radius: 40px;
            color: #1E6F5C;
            font-weight: 600;
            transition: 0.2s;
        }

        .btn-outline:hover {
            background: #1E6F5C;
            color: white;
            border-color: #1E6F5C;
        }

        /* hero section */
        .hero {
            padding: 80px 0 70px;
            background: linear-gradient(135deg, #F0F4F9 0%, #FFFFFF 100%);
        }

        .hero-grid {
            display: flex;
            align-items: center;
            gap: 60px;
            flex-wrap: wrap;
        }

        .hero-content {
            flex: 1;
        }

        .hero-badge {
            background: #E0F2E9;
            color: #1E6F5C;
            display: inline-block;
            padding: 6px 16px;
            border-radius: 40px;
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 24px;
        }

        .hero-content h1 {
            font-size: 48px;
            font-weight: 800;
            line-height: 1.2;
            letter-spacing: -1px;
            color: #0A2540;
            margin-bottom: 20px;
        }

        .hero-content p {
            font-size: 18px;
            color: #4A627A;
            margin-bottom: 32px;
            max-width: 540px;
        }

        .btn-group {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .btn-primary {
            background: #1E6F5C;
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 15px;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 4px 12px rgba(30,111,92,0.25);
        }

        .btn-primary:hover {
[19.05.2026 13:52] .: background: #155A4A;
            transform: translateY(-2px);
        }

        .btn-secondary {
            background: transparent;
            border: 1px solid #CBD5E1;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
            color: #2C3E50;
        }

        .btn-secondary:hover {
            border-color: #1E6F5C;
            color: #1E6F5C;
        }

        .hero-image {
            flex: 1;
            background: #FFFFFF;
            border-radius: 32px;
            padding: 24px;
            box-shadow: 0 20px 35px -12px rgba(0,0,0,0.08);
            text-align: center;
            border: 1px solid #E9EDF2;
        }

        .hero-image i {
            font-size: 160px;
            color: #2A9D8F;
            opacity: 0.9;
        }

        /* features */
        .features {
            padding: 80px 0;
            background: #FFFFFF;
        }

        .section-title {
            text-align: center;
            font-size: 34px;
            font-weight: 700;
            margin-bottom: 16px;
            letter-spacing: -0.3px;
            color: #0A2540;
        }

        .section-sub {
            text-align: center;
            color: #5B6E8C;
            max-width: 680px;
            margin: 0 auto 56px;
            font-size: 17px;
        }

        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 32px;
        }

        .card {
            background: #FFFFFF;
            padding: 32px 24px;
            border-radius: 28px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.02);
            transition: all 0.25s;
            border: 1px solid #EFF2F8;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: #C8DFD9;
            box-shadow: 0 20px 30px -12px rgba(30,111,92,0.12);
        }

        .card-icon {
            font-size: 44px;
            color: #2A9D8F;
            margin-bottom: 20px;
        }

        .card h3 {
            font-size: 22px;
            margin-bottom: 12px;
            font-weight: 700;
            color: #0A2540;
        }

        .card p {
            color: #5B6E8C;
        }

        /* about section */
        .about {
            background: #F8FAFE;
            padding: 80px 0;
        }

        .about-flex {
            display: flex;
            gap: 60px;
            align-items: center;
            flex-wrap: wrap;
        }

        .about-text {
            flex: 1;
        }

        .about-text h2 {
            font-size: 34px;
            margin-bottom: 20px;
            font-weight: 700;
            color: #0A2540;
        }

        .about-text p {
            color: #3E5A76;
            margin-bottom: 24px;
            font-size: 16px;
        }

        .stats {
            display: flex;
            gap: 36px;
            margin-top: 32px;
        }

        .stat-item h4 {
            font-size: 32px;
            font-weight: 800;
            color: #1E6F5C;
        }

        .about-img {
            flex: 1;
            background: #E9F0EC;
            border-radius: 32px;
            padding: 48px 32px;
            text-align: center;
        }

        .about-img i {
            font-size: 130px;
            color: #2A9D8F;
        }

        /* contact / cta */
        .cta {
            padding: 80px 0;
            background: #0A2540;
            color: white;
            text-align: center;
        }

        .cta h2 {
            font-size: 38px;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .cta p {
            font-size: 17px;
            max-width: 560px;
            margin: 0 auto 32px;
            opacity: 0.85;
        }

        .cta .btn-primary {
            background: #F4A261;
            color: #0A2540;
            box-shadow: none;
        }

        .cta .btn-primary:hover {
            background: #Ef9546;
[19.05.2026 13:52] .: transform: translateY(-2px);
        }

        /* footer */
        footer {
            background: #FFFFFF;
            padding: 48px 0 24px;
            border-top: 1px solid #E9EDF2;
        }

        .footer-grid {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand p {
            margin-top: 12px;
            color: #5B6E8C;
            max-width: 280px;
            font-size: 14px;
        }

        .footer-links {
            display: flex;
            gap: 64px;
            flex-wrap: wrap;
        }

        .footer-col h4 {
            font-weight: 600;
            margin-bottom: 16px;
            color: #0A2540;
        }

        .footer-col a {
            display: block;
            color: #5B6E8C;
            text-decoration: none;
            margin-bottom: 12px;
            font-size: 14px;
            transition: 0.2s;
        }

        .footer-col a:hover {
            color: #1E6F5C;
        }

        .social i {
            font-size: 20px;
            margin-right: 18px;
            color: #5B6E8C;
            transition: 0.2s;
        }

        .social i:hover {
            color: #1E6F5C;
        }

        .copyright {
            text-align: center;
            padding-top: 24px;
            border-top: 1px solid #E9EDF2;
            color: #6A7F9B;
            font-size: 13px;
        }

        @media (max-width: 860px) {
            .hero-content h1 {
                font-size: 38px;
            }
            .nav-links {
                gap: 20px;
            }
            .container {
                padding: 0 24px;
            }
        }

        @media (max-width: 640px) {
            .nav-wrapper {
                flex-direction: column;
                align-items: flex-start;
            }
            .hero {
                padding: 50px 0;
            }
            .hero-content h1 {
                font-size: 32px;
            }
        }
    </style>
</head>
<body>

<header>
    <div class="container">
        <div class="nav-wrapper">
            <div class="logo-area">
                <h1>ООО ПК «Инженерные Решения»</h1>
                <p>Проектирование | Экспертиза | Внедрение</p>
            </div>
            <div class="nav-links">
                <a href="#">Главная</a>
                <a href="#features">Услуги</a>
                <a href="#about">О компании</a>
                <a href="#contact" class="btn-outline">Связь</a>
            </div>
        </div>
    </div>
</header>

<main>
    <!-- Hero -->
    <section class="hero">
        <div class="container">
            <div class="hero-grid">
                <div class="hero-content">
                    <span class="hero-badge">✓ 15 лет на рынке</span>
                    <h1>Инженерные решения <br> для промышленности и бизнеса</h1>
                    <p>Комплексное проектирование, технический аудит, авторский надзор. Надёжность, безопасность и эффективность ваших объектов.</p>
                    <div class="btn-group">
                        <button class="btn-primary" id="startProjectBtn">Запросить расчёт</button>
                        <button class="btn-secondary" id="demoBtn">Узнать экспертизу</button>
                    </div>
                </div>
                <div class="hero-image">
                    <i class="fas fa-drafting-compass"></i>
                    <div style="margin-top: 16px; font-weight: 500; color: #1E6F5C;">Точность. Опыт. Качество.</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features / Услуги -->
    <section id="features" class="features">
        <div class="container">
            <h2 class="section-title">Направления деятельности</h2>
            <p class="section-sub">Полный цикл инженерных услуг от концепции до пусконаладки</p>
            <div class="cards-grid">
                <div class="card">
[19.05.2026 13:52] .: <div class="card-icon"><i class="fas fa-calculator"></i></div>
                    <h3>Проектирование</h3>
                    <p>Разработка рабочей документации, 3D-моделирование, инженерные изыскания с учётом отраслевых стандартов.</p>
                </div>
                <div class="card">
                    <div class="card-icon"><i class="fas fa-chart-line"></i></div>
                    <h3>Технический аудит</h3>
                    <p>Обследование зданий, энергоэффективность, диагностика инженерных систем и выдача заключений.</p>
                </div>
                <div class="card">
                    <div class="card-icon"><i class="fas fa-hard-hat"></i></div>
                    <h3>Авторский надзор</h3>
                    <p>Контроль соответствия проекту, проверка узлов, консультации подрядчиков на всех этапах строительства.</p>
                </div>
                <div class="card">
                    <div class="card-icon"><i class="fas fa-microchip"></i></div>
                    <h3>Цифровые двойники</h3>
                    <p>Внедрение BIM-технологий и цифровых моделей для оптимизации эксплуатации объектов.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About section -->
    <section id="about" class="about">
        <div class="container">
            <div class="about-flex">
                <div class="about-text">
                    <h2>ООО ПК «Инженерные Решения»</h2>
                    <p>Наша компания основана в 2009 году группой экспертов в области промышленного и гражданского проектирования. За это время мы реализовали более 240 проектов для нефтегазового сектора, энергетики, логистических центров и производственных предприятий.</p>
                    <p>Мы ценим техническую точность, соблюдение сроков и индивидуальный подход к каждому объекту. Лицензии СРО, допуски к особо опасным работам и полное соответствие ГОСТ.</p>
                    <div class="stats">
                        <div class="stat-item"><h4>240+</h4><span>реализованных проектов</span></div>
                        <div class="stat-item"><h4>38</h4><span>квалифицированных инженеров</span></div>
                        <div class="stat-item"><h4>100%</h4><span>положительных экспертиз</span></div>
                    </div>
                </div>
                <div class="about-img">
                    <i class="fas fa-building"></i>
                    <div style="margin-top: 20px;"><strong>Ответственность и профессионализм</strong></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact / CTA -->
    <section id="contact" class="cta">
        <div class="container">
            <h2>Нужна консультация инженера?</h2>
            <p>Оставьте заявку, и наш технический специалист свяжется с вами в течение рабочего дня. Первичная оценка проекта — бесплатно.</p>
            <button class="btn-primary" id="contactBtn">Получить коммерческое предложение →</button>
        </div>
    </section>
</main>

<footer>
    <div class="container">
        <div class="footer-grid">
            <div class="footer-brand">
                <div style="font-weight: 700; font-size: 18px; color: #0A2540;">ООО ПК «Инженерные Решения»</div>
                <p>Лицензии СРО-П-089-25082010. Работаем по всей РФ и СНГ.</p>
                <div class="social" style="margin-top: 20px;">
                    <i class="fab fa-telegram-plane"></i>
                    <i class="fab fa-whatsapp"></i>
                    <i class="fas fa-envelope"></i>
                </div>
            </div>
            <div class="footer-links">
                <div class="footer-col">
                    <h4>Услуги</h4>
                    <a href="#">Проектирование</a>
                    <a href="#">Технический аудит</a>
                    <a href="#">Авторский надзор</a>
                    <a href="#">BIM-моделирование</a>
                </div>
                <div class="footer-col">
                    <h4>Документы</h4>
[19.05.2026 13:52] .: <a href="#">СРО и лицензии</a>
                    <a href="#">Политика конфиденциальности</a>
                    <a href="#">Реквизиты</a>
                </div>
                <div class="footer-col">
                    <h4>Контакты</h4>
                    <a href="tel:+74951234567">+7 (495) 123-45-67</a>
                    <a href="mailto:info@inzh-rf.ru">info@inzh-rf.ru</a>
                    <a href="#">Москва, ул. Инженерная, 12</a>
                </div>
            </div>
        </div>
        <div class="copyright">
            © 2025 ООО ПК «Инженерные Решения». Все права защищены. Проектная документация строго по законодательству РФ.
        </div>
    </div>
</footer>

<!-- Интерактивность -->
<script>
    (function() {
        const startBtn = document.getElementById('startProjectBtn');
        const demoBtn = document.getElementById('demoBtn');
        const contactBtn = document.getElementById('contactBtn');
        
        function showMessage(msg) {
            const toast = document.createElement('div');
            toast.innerText = msg;
            toast.style.position = 'fixed';
            toast.style.bottom = '30px';
            toast.style.left = '50%';
            toast.style.transform = 'translateX(-50%)';
            toast.style.backgroundColor = '#0A2540';
            toast.style.color = '#fff';
            toast.style.padding = '12px 28px';
            toast.style.borderRadius = '50px';
            toast.style.fontWeight = '500';
            toast.style.fontFamily = 'Inter, sans-serif';
            toast.style.fontSize = '14px';
            toast.style.zIndex = '9999';
            toast.style.boxShadow = '0 8px 20px rgba(0,0,0,0.2)';
            toast.style.backdropFilter = 'blur(4px)';
            document.body.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 400);
            }, 2800);
        }

        if (startBtn) {
            startBtn.addEventListener('click', () => {
                showMessage('✅ Заявка принята! Инженеры свяжутся с вами в ближайшие часы.');
            });
        }
        if (demoBtn) {
            demoBtn.addEventListener('click', () => {
                showMessage('📐 Наши эксперты готовы провести детальную консультацию по вашему объекту.');
            });
        }
        if (contactBtn) {
            contactBtn.addEventListener('click', () => {
                showMessage('📬 КП будет направлено на e-mail после уточнения деталей. Спасибо!');
            });
        }

        // плавный скролл к якорям
        const links = document.querySelectorAll('a[href^="#"]');
        links.forEach(link => {
            link.addEventListener('click', function(e) {
                const target = this.getAttribute('href');
                if (target === '#') return;
                const el = document.querySelector(target);
                if (el) {
                    e.preventDefault();
                    el.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });

        // небольшая анимация появления карточек
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                    observer.unobserve(entry.target);
                }
            });
        }, { threshold: 0.1 });
        document.querySelectorAll('.card, .about-flex > *').forEach(el => {
            el.style.transition = 'opacity 0.5s ease, transform 0.4s ease';
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            observer.observe(el);
        });
    })();
</script>
</body>
</html>
