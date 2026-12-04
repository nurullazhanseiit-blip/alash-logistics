<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alash Logistics — Халықаралық жүк тасымалы</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #0f4c5c;
            --primary-light: #1b6b80;
            --accent: #e36414;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text: #1e293b;
            --text-muted: #64748b;
            --border: #e2e8f0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }

        /* Header */
        header {
            background: var(--card-bg);
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
        }

        .logo i {
            color: var(--accent);
        }

        .lang-switcher {
            display: flex;
            gap: 5px;
            background: var(--bg);
            padding: 4px;
            border-radius: 8px;
            border: 1px solid var(--border);
        }

        .lang-btn {
            border: none;
            background: transparent;
            padding: 6px 12px;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            color: var(--text-muted);
            transition: 0.2s;
        }

        .lang-btn.active {
            background: var(--primary);
            color: white;
        }

        /* Hero Section */
        .hero {
            padding: 3rem 5%;
            max-width: 1300px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1.1fr;
            gap: 2.5rem;
            align-items: center;
        }

        .hero-text h1 {
            font-size: 2.4rem;
            color: var(--primary);
            line-height: 1.2;
            margin-bottom: 1rem;
        }

        .hero-text p {
            color: var(--text-muted);
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
        }

        .map-container {
            background: #e5e8df;
            padding: 12px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.06);
            border: 1px solid var(--border);
        }

        .map-container img {
            width: 100%;
            height: auto;
            border-radius: 10px;
            display: block;
        }

        /* Calculator Section */
        .calc-section {
            padding: 2rem 5% 4rem;
            max-width: 1300px;
            margin: 0 auto;
        }

        .calc-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 2.5rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            border: 1px solid var(--border);
        }

        .calc-title {
            font-size: 1.6rem;
            color: var(--primary);
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        label {
            font-weight: 600;
            font-size: 0.9rem;
            color: var(--text);
        }

        select, input {
            padding: 0.85rem 1rem;
            border: 1px solid var(--border);
            border-radius: 10px;
            font-size: 1rem;
            background: var(--bg);
            color: var(--text);
            outline: none;
            transition: border-color 0.2s;
        }

        select:focus, input:focus {
            border-color: var(--primary);
        }

        /* Results Box */
        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 1.2rem;
            background: #f1f5f9;
            padding: 1.5rem;
            border-radius: 14px;
            margin-bottom: 1.5rem;
        }

        .currency-box {
            background: white;
            padding: 1.2rem;
            border-radius: 12px;
            border-left: 4px solid var(--primary);
            box-shadow: 0 2px 8px rgba(0,0,0,0.03);
        }

        .currency-box.highlight {
            border-left-color: var(--accent);
        }

        .currency-label {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 600;
            text-transform: uppercase;
        }

        .currency-value {
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--text);
            margin-top: 4px;
        }

        .delivery-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
        }

        .badge {
            background: #e0f2fe;
            color: #0369a1;
            padding: 6px 14px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.9rem;
        }

        .cta-btn {
            background: var(--accent);
            color: white;
            text-decoration: none;
            padding: 0.9rem 1.8rem;
            border-radius: 10px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: 0.2s;
        }

        .cta-btn:hover {
            background: #c8550e;
        }

        /* Contact & Footer */
        .contact-section {
            background: var(--primary);
            color: white;
            padding: 3.5rem 5% 2rem;
        }

        .contact-container {
            max-width: 1300px;
            margin: 0 auto;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .contact-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 1.2rem;
            border-radius: 12px;
            text-decoration: none;
            color: white;
            display: flex;
            align-items: center;
            gap: 15px;
            transition: 0.2s;
        }

        .contact-card:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-2px);
        }

        .contact-card i {
            font-size: 1.6rem;
            color: #ffb703;
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.15);
            font-size: 0.9rem;
            color: rgba(255,255,255,0.7);
        }

        /* Responsive */
        @media (max-width: 900px) {
            .hero {
                grid-template-columns: 1fr;
            }
            .hero-text h1 {
                font-size: 1.9rem;
            }
            .calc-card {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <a href="#" class="logo">
            <i class="fa-solid fa-earth-asia"></i>
            <span>Alash Logistics</span>
        </a>
        <div class="lang-switcher">
            <button class="lang-btn active" onclick="setLang('kk')">ҚАЗ</button>
            <button class="lang-btn" onclick="setLang('ru')">РУС</button>
            <button class="lang-btn" onclick="setLang('en')">ENG</button>
        </div>
    </header>

    <section class="hero">
        <div class="hero-text">
            <h1 data-i18n="heroTitle">Халықаралық жүк тасымалын тиімді әрі дәл есептеңіз</h1>
            <p data-i18n="heroDesc">Қазақстан мен Еуразияның ірі сауда хабтары арасындағы бағытты, көлік түрін таңдап, тасымал құнын 3 валютада лезде біліңіз.</p>
            <a href="#calculator" class="cta-btn">
                <i class="fa-solid fa-calculator"></i>
                <span data-i18n="calcBtn">Құнын есептеу</span>
            </a>
        </div>
        <div class="map-container">
            <!-- Жоғарыдағы сурет осында орналасады -->
            <img src="map.png" alt="Alash Logistics бағыттар картасы">
        </div>
    </section>

    <section id="calculator" class="calc-section">
        <div class="calc-card">
            <h2 class="calc-title">
                <i class="fa-solid fa-route"></i>
                <span data-i18n="calcHeading">Тасымал калькуляторы</span>
            </h2>

            <div class="form-grid">
                <div class="form-group">
                    <label data-i18n="dirLabel">Бағыт түрі</label>
                    <select id="direction" onchange="calculate()">
                        <option value="export" data-i18n="dirExport">Қазақстаннан → Қалаға</option>
                        <option value="import" data-i18n="dirImport">Қаладан → Қазақстанға</option>
                    </select>
                </div>

                <div class="form-group">
                    <label data-i18n="cityLabel">Қала (Хаб)</label>
                    <select id="city" onchange="calculate()">
                        <option value="istanbul">Ыстамбұл (Түркия)</option>
                        <option value="tashkent">Ташкент (Өзбекстан)</option>
                        <option value="bishkek">Бішкек (Қырғызстан)</option>
                        <option value="dushanbe">Душанбе (Тәжікстан)</option>
                        <option value="dubai">Дубай (БАӘ)</option>
                        <option value="delhi">Дели (Үндістан)</option>
                        <option value="bangkok">Бангкок (Тайланд)</option>
                        <option value="urumqi">Үрімші (Қытай)</option>
                        <option value="beijing">Бейжің (Қытай)</option>
                        <option value="shanghai">Шанхай (Қытай)</option>
                        <option value="seoul">Сеул (Оңт. Корея)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label data-i18n="transportLabel">Көлік түрі</label>
                    <select id="transport" onchange="calculate()">
                        <option value="auto" data-i18n="trAuto">Автокөлік (Фура)</option>
                        <option value="rail" data-i18n="trRail">Теміржол (Контейнер)</option>
                        <option value="air" data-i18n="trAir">Әуе тасымалы (Авиа)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label data-i18n="cargoLabel">Жүк түрі</label>
                    <select id="cargoType" onchange="calculate()">
                        <option value="1" data-i18n="cgGeneral">Стандартты жүк (Қорап/Паллет)</option>
                        <option value="1.25" data-i18n="cgFragile">Сынғыш / Арнайы күтім</option>
                        <option value="1.4" data-i18n="cgTemp">Температуралық режим (Реф)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label data-i18n="weightLabel">Жүк салмағы (кг)</label>
                    <input type="number" id="weight" value="100" min="1" max="50000" oninput="calculate()">
                </div>
            </div>

            <!-- 3 Валютадағы нәтиже -->
            <div class="results-grid">
                <div class="currency-box highlight">
                    <div class="currency-label" data-i18n="curKzt">Қазақстан теңгесі (KZT)</div>
                    <div class="currency-value" id="resKzt">0 ₸</div>
                </div>
                <div class="currency-box">
                    <div class="currency-label" data-i18n="curUsd">АҚШ доллары (USD)</div>
                    <div class="currency-value" id="resUsd">$0.00</div>
                </div>
                <div class="currency-box">
                    <div class="currency-label" id="localCurLabel">Ел валютасы</div>
                    <div class="currency-value" id="resLocal">0</div>
                </div>
            </div>

            <div class="delivery-info">
                <span class="badge" id="estTime">Болжалды мерзім: 5-7 күн</span>
                <a id="waOrderBtn" href="https://wa.me/77081894847" target="_blank" class="cta-btn">
                    <i class="fa-brands fa-whatsapp"></i>
                    <span data-i18n="orderBtn">Осы бағытқа тапсырыс беру</span>
                </a>
            </div>
        </div>
    </section>

    <footer class="contact-section">
        <div class="contact-container">
            <h2 data-i18n="contactTitle">Бізбен байланысу</h2>
            <p style="opacity: 0.85; margin-top: 5px;" data-i18n="contactSub">Сұрақтарыңыз болса, кез келген ыңғайлы тәсілмен хабарласыңыз:</p>

            <div class="contact-grid">
                <a href="tel:+77081894847" class="contact-card">
                    <i class="fa-solid fa-phone"></i>
                    <div>
                        <div style="font-size: 0.8rem; opacity: 0.8;" data-i18n="callText">Қоңырау шалу</div>
                        <strong>+7 708 189 48 47</strong>
                    </div>
                </a>

                <a href="https://wa.me/77081894847" target="_blank" class="contact-card">
                    <i class="fa-brands fa-whatsapp"></i>
                    <div>
                        <div style="font-size: 0.8rem; opacity: 0.8;">WhatsApp</div>
                        <strong>+7 708 189 48 47</strong>
                    </div>
                </a>

                <a href="https://t.me/xn0tb" target="_blank" class="contact-card">
                    <i class="fa-brands fa-telegram"></i>
                    <div>
                        <div style="font-size: 0.8rem; opacity: 0.8;">Telegram</div>
                        <strong>@xn0tb (+7 708 189 48 47)</strong>
                    </div>
                </a>

                <a href="mailto:nurullazhanseiit@gmail.com" class="contact-card">
                    <i class="fa-solid fa-envelope"></i>
                    <div>
                        <div style="font-size: 0.8rem; opacity: 0.8;">Email</div>
                        <strong>nurullazhanseiit@gmail.com</strong>
                    </div>
                </a>
            </div>

            <div class="copyright">
                &copy; 2026 Alash Logistics. <span data-i18n="rights">Барлық құқықтар қорғалған.</span>
            </div>
        </div>
    </footer>

    <script>
        let currentLang = 'kk';

        // Бағамдар (1 USD-ге шаққандағы шамамен мәндер)
        const rates = {
            KZT: 495,
            TRY: 34.5,   // Ыстамбұл
            UZS: 12850,  // Ташкент
            KGS: 86.5,   // Бішкек
            TJS: 10.7,   // Душанбе
            AED: 3.67,   // Дубай
            INR: 84.5,   // Дели
            THB: 34.2,   // Бангкок
            CNY: 7.25,   // Үрімші, Бейжің, Шанхай
            KRW: 1395    // Сеул
        };

        // Қалалар деректері (базалық USD/кг тарифі және валютасы)
        const cities = {
            istanbul: { cur: 'TRY', symbol: '₺', baseUsd: 2.2, names: { kk: 'Ыстамбұл (Түркия)', ru: 'Стамбул (Турция)', en: 'Istanbul (Turkey)' }, curName: { kk: 'Түрік лирасы (TRY)', ru: 'Турецкая лира (TRY)', en: 'Turkish Lira (TRY)' } },
            tashkent: { cur: 'UZS', symbol: "so'm", baseUsd: 0.45, names: { kk: 'Ташкент (Өзбекстан)', ru: 'Ташкент (Узбекистан)', en: 'Tashkent (Uzbekistan)' }, curName: { kk: 'Өзбек сумы (UZS)', ru: 'Узбекский сум (UZS)', en: 'Uzbekistani Som (UZS)' } },
            bishkek:  { cur: 'KGS', symbol: 'сом', baseUsd: 0.35, names: { kk: 'Бішкек (Қырғызстан)', ru: 'Бишкек (Кыргызстан)', en: 'Bishkek (Kyrgyzstan)' }, curName: { kk: 'Қырғыз сомы (KGS)', ru: 'Кыргызский сом (KGS)', en: 'Kyrgyzstani Som (KGS)' } },
            dushanbe: { cur: 'TJS', symbol: 'SM', baseUsd: 0.65, names: { kk: 'Душанбе (Тәжікстан)', ru: 'Душанбе (Таджикистан)', en: 'Dushanbe (Tajikistan)' }, curName: { kk: 'Тәжік сомониі (TJS)', ru: 'Таджикский сомони (TJS)', en: 'Tajikistani Somoni (TJS)' } },
            dubai:    { cur: 'AED', symbol: 'AED', baseUsd: 2.8, names: { kk: 'Дубай (БАӘ)', ru: 'Дубай (ОАЭ)', en: 'Dubai (UAE)' }, curName: { kk: 'БАӘ дирхамы (AED)', ru: 'Дирхам ОАЭ (AED)', en: 'UAE Dirham (AED)' } },
            delhi:    { cur: 'INR', symbol: '₹', baseUsd: 2.6, names: { kk: 'Дели (Үндістан)', ru: 'Дели (Индия)', en: 'Delhi (India)' }, curName: { kk: 'Үнді рупиясы (INR)', ru: 'Индийская рупия (INR)', en: 'Indian Rupee (INR)' } },
            bangkok:  { cur: 'THB', symbol: '฿', baseUsd: 3.1, names: { kk: 'Бангкок (Тайланд)', ru: 'Бангкок (Таиланд)', en: 'Bangkok (Thailand)' }, curName: { kk: 'Тай баты (THB)', ru: 'Тайский бат (THB)', en: 'Thai Baht (THB)' } },
            urumqi:   { cur: 'CNY', symbol: '¥', baseUsd: 0.9, names: { kk: 'Үрімші (Қытай)', ru: 'Урумчи (Китай)', en: 'Urumqi (China)' }, curName: { kk: 'Қытай юані (CNY)', ru: 'Китайский юань (CNY)', en: 'Chinese Yuan (CNY)' } },
            beijing:  { cur: 'CNY', symbol: '¥', baseUsd: 1.6, names: { kk: 'Бейжің (Қытай)', ru: 'Пекин (Китай)', en: 'Beijing (China)' }, curName: { kk: 'Қытай юані (CNY)', ru: 'Китайский юань (CNY)', en: 'Chinese Yuan (CNY)' } },
            shanghai: { cur: 'CNY', symbol: '¥', baseUsd: 1.8, names: { kk: 'Шанхай (Қытай)', ru: 'Шанхай (Китай)', en: 'Shanghai (China)' }, curName: { kk: 'Қытай юані (CNY)', ru: 'Китайский юань (CNY)', en: 'Chinese Yuan (CNY)' } },
            seoul:    { cur: 'KRW', symbol: '₩', baseUsd: 2.9, names: { kk: 'Сеул (Оңт. Корея)', ru: 'Сеул (Юж. Корея)', en: 'Seoul (South Korea)' }, curName: { kk: 'Корей воны (KRW)', ru: 'Южнокорейская вона (KRW)', en: 'South Korean Won (KRW)' } }
        };

        const translations = {
            kk: {
                heroTitle: "Халықаралық жүк тасымалын тиімді әрі дәл есептеңіз",
                heroDesc: "Қазақстан мен Еуразияның ірі сауда хабтары арасындағы бағытты, көлік түрін таңдап, тасымал құнын 3 валютада лезде біліңіз.",
                calcBtn: "Құнын есептеу",
                calcHeading: "Тасымал калькуляторы",
                dirLabel: "Бағыт түрі",
                dirExport: "Қазақстаннан → Қалаға",
                dirImport: "Қаладан → Қазақстанға",
                cityLabel: "Қала (Хаб)",
                transportLabel: "Көлік түрі",
                trAuto: "Автокөлік (Фура)",
                trRail: "Теміржол (Контейнер)",
                trAir: "Әуе тасымалы (Авиа)",
                cargoLabel: "Жүк түрі",
                cgGeneral: "Стандартты жүк (Қорап/Паллет)",
                cgFragile: "Сынғыш / Арнайы күтім",
                cgTemp: "Температуралық режим (Реф)",
                weightLabel: "Жүк салмағы (кг)",
                curKzt: "Қазақстан теңгесі (KZT)",
                curUsd: "АҚШ доллары (USD)",
                orderBtn: "Осы бағытқа тапсырыс беру",
                contactTitle: "Бізбен байланысу",
                contactSub: "Сұрақтарыңыз болса, кез келген ыңғайлы тәсілмен хабарласыңыз:",
                callText: "Қоңырау шалу",
                rights: "Барлық құқықтар қорғалған.",
                days: "күн",
                estPrefix: "Болжалды мерзім:"
            },
            ru: {
                heroTitle: "Рассчитайте международную доставку выгодно и точно",
                heroDesc: "Выберите направление, вид транспорта между Казахстаном и торговыми хабами Евразии и узнайте стоимость в 3 валютах.",
                calcBtn: "Рассчитать стоимость",
                calcHeading: "Калькулятор перевозки",
                dirLabel: "Направление",
                dirExport: "Из Казахстана → В город",
                dirImport: "Из города → В Казахстан",
                cityLabel: "Город (Хаб)",
                transportLabel: "Вид транспорта",
                trAuto: "Автотранспорт (Фура)",
                trRail: "Железная дорога (Контейнер)",
                trAir: "Авиаперевозка",
                cargoLabel: "Тип груза",
                cgGeneral: "Стандартный груз (Коробки/Паллеты)",
                cgFragile: "Хрупкий / Особый уход",
                cgTemp: "Температурный режим (Реф)",
                weightLabel: "Вес груза (кг)",
                curKzt: "Казахстанский тенге (KZT)",
                curUsd: "Доллар США (USD)",
                orderBtn: "Оформить заказ по направлению",
                contactTitle: "Связаться с нами",
                contactSub: "Если у вас есть вопросы, свяжитесь любым удобным способом:",
                callText: "Позвонить",
                rights: "Все права защищены.",
                days: "дней",
                estPrefix: "Ориентировочный срок:"
            },
            en: {
                heroTitle: "Calculate International Cargo Shipping Accurately",
                heroDesc: "Select your route and transport mode between Kazakhstan and major Eurasian hubs to estimate costs in 3 currencies instantly.",
                calcBtn: "Calculate Cost",
                calcHeading: "Freight Calculator",
                dirLabel: "Direction",
                dirExport: "From Kazakhstan → To City",
                dirImport: "From City → To Kazakhstan",
                cityLabel: "City (Hub)",
                transportLabel: "Transport Mode",
                trAuto: "Road Freight (Truck)",
                trRail: "Rail Freight (Container)",
                trAir: "Air Freight",
                cargoLabel: "Cargo Type",
                cgGeneral: "General Cargo (Boxes/Pallets)",
                cgFragile: "Fragile / Special Care",
                cgTemp: "Temperature Controlled (Reefer)",
                weightLabel: "Cargo Weight (kg)",
                curKzt: "Kazakhstani Tenge (KZT)",
                curUsd: "US Dollar (USD)",
                orderBtn: "Book This Route",
                contactTitle: "Contact Us",
                contactSub: "Have questions? Reach out to us via any convenient channel:",
                callText: "Call Us",
                rights: "All rights reserved.",
                days: "days",
                estPrefix: "Estimated transit time:"
            }
        };

        function setLang(lang) {
            currentLang = lang;
            document.querySelectorAll('.lang-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');

            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                if (translations[lang][key]) {
                    el.textContent = translations[lang][key];
                }
            });

            // Қалалар тізімін аудару
            const citySelect = document.getElementById('city');
            Array.from(citySelect.options).forEach(opt => {
                opt.textContent = cities[opt.value].names[lang];
            });

            calculate();
        }

        function calculate() {
            const dir = document.getElementById('direction').value;
            const cityKey = document.getElementById('city').value;
            const transport = document.getElementById('transport').value;
            const cargoMult = parseFloat(document.getElementById('cargoType').value);
            const weight = Math.max(1, parseFloat(document.getElementById('weight').value) || 1);

            const cityData = cities[cityKey];

            // Көлік түріне қарай коэффициент пен мерзім
            let trMult = 1;
            let timeStr = "7-12";
            if (transport === 'rail') { trMult = 0.8; timeStr = "12-18"; }
            if (transport === 'air')  { trMult = 2.6; timeStr = "2-4"; }

            // Импорт сәл қымбатырақ коэффициентпен есептеледі (мысал ретінде)
            const dirMult = dir === 'import' ? 1.1 : 1.0;

            // Жалпы USD құны (минималды жеткізу шегі 25 USD)
            let totalUsd = Math.max(25, weight * cityData.baseUsd * trMult * cargoMult * dirMult);
            let totalKzt = totalUsd * rates.KZT;
            let totalLocal = totalUsd * rates[cityData.cur];

            document.getElementById('resKzt').textContent = Math.round(totalKzt).toLocaleString('ru-RU') + ' ₸';
            document.getElementById('resUsd').textContent = '$' + totalUsd.toFixed(2);
            
            document.getElementById('localCurLabel').textContent = cityData.curName[currentLang];
            document.getElementById('resLocal').textContent = Math.round(totalLocal).toLocaleString('ru-RU') + ' ' + cityData.symbol;

            const t = translations[currentLang];
            document.getElementById('estTime').textContent = `${t.estPrefix} ${timeStr} ${t.days}`;

            // WhatsApp сілтемесіне дайын хабарлама қосу
            const msg = encodeURIComponent(`Сәлеметсіз бе, Alash Logistics! Бағыт: ${cityData.names.kk} (${dir}), Көлік: ${transport}, Салмағы: ${weight} кг. Болжалды баға: $${totalUsd.toFixed(2)}`);
            document.getElementById('waOrderBtn').href = `https://wa.me/77081894847?text=${msg}`;
        }

        // Бастапқы есептеу
        calculate();
    </script>
</body>
</html>  
