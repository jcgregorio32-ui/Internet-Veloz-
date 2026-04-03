
# Crear el archivo HTML completo con todas las funcionalidades
html_content = """<!DOCTYPE html>
<html lang="es-MX">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Totalplay - Internet Fibra Óptica + TV | Contrata Hoy</title>
    <meta name="description" content="Internet simétrico Totalplay desde $390. 100 Mbps + 185 canales. Instalación gratis, contrata por WhatsApp 56 36 43 38 04">
    <meta property="og:title" content="Totalplay - Internet + TV desde $390/mes">
    <meta property="og:description" content="100 Mbps simétricos + 185 canales HD. Instalación GRATIS.">
    <meta property="og:type" content="website">
    
    <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'GA_MEASUREMENT_ID');
        function trackEvent(eventName, params = {}) {
            gtag('event', eventName, params);
            if (typeof fbq !== 'undefined') fbq('track', eventName, params);
        }
        function trackConversion(label) {
            trackEvent('conversion', { 'label': label });
            trackEvent('Contact', { 'content_name': label });
        }
    </script>
    
    <script>
        !function(f,b,e,v,n,t,s){
        if(f.fbq)return;n=f.fbq=function(){n.callMethod?n.callMethod.apply(n,arguments):n.queue.push(arguments)};
        if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
        n.queue=[];t=b.createElement(e);t.async=!0;
        t.src=v;s=b.getElementsByTagName(e)[0];
        s.parentNode.insertBefore(t,s)}(window, document,'script','https://connect.facebook.net/en_US/fbevents.js');
        fbq('init', 'YOUR_PIXEL_ID');
        fbq('track', 'PageView');
    </script>
    
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --totalplay-purple: #6B2C91;
            --totalplay-purple-dark: #4A1F64;
            --totalplay-orange: #FF6B35;
            --totalplay-cyan: #00D4FF;
            --totalplay-pink: #E91E63;
            --totalplay-green: #7CB342;
            --totalplay-yellow: #FDD835;
            --bg-dark: #0a0a0a;
            --text-gray: #b0b0b0;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; background: var(--bg-dark); color: white; line-height: 1.6; overflow-x: hidden; }
        
        .urgency-bar {
            background: linear-gradient(90deg, var(--totalplay-orange) 0%, var(--totalplay-pink) 100%);
            color: white; text-align: center; padding: 12px; font-weight: 700; font-size: 14px;
            position: fixed; top: 0; width: 100%; z-index: 1001;
        }
        .countdown { display: inline-flex; gap: 10px; margin-left: 15px; font-family: monospace; }
        .countdown-item { background: rgba(0,0,0,0.3); padding: 4px 8px; border-radius: 4px; min-width: 30px; }
        
        header {
            position: fixed; top: 40px; width: 100%; background: rgba(10,10,10,0.95);
            backdrop-filter: blur(20px); z-index: 1000; padding: 15px 0;
            border-bottom: 1px solid rgba(107,44,145,0.2); transition: all 0.3s;
        }
        header.scrolled { top: 0; background: rgba(10,10,10,0.98); }
        .header-container { max-width: 1400px; margin: 0 auto; padding: 0 20px; display: flex; justify-content: space-between; align-items: center; }
        .logo { font-size: 28px; font-weight: 900; background: linear-gradient(135deg, var(--totalplay-purple), var(--totalplay-cyan)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .logo span { color: var(--totalplay-orange); -webkit-text-fill-color: var(--totalplay-orange); }
        .btn-whatsapp-header { background: linear-gradient(135deg, #25D366, #128C7E); color: white; padding: 12px 24px; border-radius: 50px; text-decoration: none; font-weight: 700; font-size: 14px; display: flex; align-items: center; gap: 8px; }
        
        .hero {
            min-height: 100vh; display: flex; align-items: center; justify-content: center;
            background: linear-gradient(135deg, #6B2C91 0%, #4A1F64 50%, #1a1a2e 100%);
            padding: 140px 20px 80px; text-align: center;
        }
        .hero-content { max-width: 900px; }
        .badge-promo { display: inline-block; background: linear-gradient(135deg, var(--totalplay-orange), var(--totalplay-pink)); color: white; padding: 8px 20px; border-radius: 50px; font-size: 12px; font-weight: 800; text-transform: uppercase; margin-bottom: 30px; animation: pulse 2s infinite; }
        @keyframes pulse { 0%,100% { transform: scale(1); } 50% { transform: scale(1.05); } }
        .hero h1 { font-size: clamp(36px, 8vw, 72px); font-weight: 900; line-height: 1.1; margin-bottom: 20px; }
        .hero h1 .highlight { background: linear-gradient(135deg, var(--totalplay-cyan), var(--totalplay-purple)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .hero-price-box { background: rgba(255,255,255,0.1); backdrop-filter: blur(20px); border: 1px solid rgba(255,255,255,0.2); border-radius: 24px; padding: 40px; margin: 40px 0; }
        .price-main { font-size: clamp(48px, 10vw, 80px); font-weight: 900; color: var(--totalplay-cyan); }
        .price-strike { text-decoration: line-through; opacity: 0.6; font-size: 24px; margin-right: 10px; }
        .btn-hero { display: inline-flex; align-items: center; gap: 12px; background: linear-gradient(135deg, var(--totalplay-orange), var(--totalplay-pink)); color: white; padding: 20px 50px; border-radius: 50px; font-size: 18px; font-weight: 800; text-decoration: none; margin-top: 30px; transition: all 0.3s; box-shadow: 0 10px 40px rgba(255,107,53,0.4); }
        .btn-hero:hover { transform: translateY(-3px) scale(1.02); }
        
        .lead-form-section { background: rgba(0,0,0,0.3); backdrop-filter: blur(10px); border-radius: 20px; padding: 30px; margin-top: 40px; border: 1px solid rgba(255,255,255,0.1); }
        .lead-form-title { font-size: 20px; font-weight: 700; margin-bottom: 20px; color: var(--totalplay-cyan); }
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 15px; }
        .form-group { text-align: left; }
        .form-group label { display: block; font-size: 12px; margin-bottom: 5px; opacity: 0.8; text-transform: uppercase; }
        .form-group input, .form-group select { width: 100%; padding: 12px 15px; border: 1px solid rgba(255,255,255,0.2); background: rgba(255,255,255,0.1); border-radius: 8px; color: white; font-size: 16px; }
        .btn-submit { width: 100%; background: linear-gradient(135deg, var(--totalplay-cyan), var(--totalplay-purple)); color: white; border: none; padding: 15px; border-radius: 8px; font-size: 16px; font-weight: 700; cursor: pointer; }
        
        .packages-section { padding: 100px 20px; }
        .section-header { text-align: center; max-width: 800px; margin: 0 auto 60px; }
        .section-header h2 { font-size: clamp(28px, 5vw, 48px); font-weight: 800; margin-bottom: 15px; }
        .packages-grid { max-width: 1400px; margin: 0 auto; display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; }
        .package-card { background: linear-gradient(145deg, #1a1a1a, #0d0d0d); border: 1px solid rgba(255,255,255,0.1); border-radius: 24px; padding: 35px; transition: all 0.4s; position: relative; overflow: hidden; }
        .package-card:hover { transform: translateY(-10px); box-shadow: 0 0 40px rgba(107,44,145,0.3); }
        .package-card.featured { grid-column: 1 / -1; background: linear-gradient(145deg, var(--totalplay-purple), var(--totalplay-purple-dark)); border: 2px solid var(--totalplay-orange); }
        .package-card.featured::before { content: 'MÁS POPULAR'; position: absolute; top: 20px; right: -35px; background: var(--totalplay-orange); color: white; padding: 8px 40px; font-size: 12px; font-weight: 800; transform: rotate(45deg); }
        .speed-badge { display: inline-flex; align-items: center; gap: 8px; background: rgba(107,44,145,0.3); padding: 8px 16px; border-radius: 50px; font-size: 14px; font-weight: 700; margin-bottom: 20px; }
        .package-name { font-size: 24px; font-weight: 800; margin-bottom: 10px; }
        .package-desc { color: var(--text-gray); font-size: 15px; margin-bottom: 25px; }
        .price-tag { font-size: 42px; font-weight: 900; color: var(--totalplay-cyan); }
        .price-original { text-decoration: line-through; color: var(--text-gray); font-size: 20px; margin-left: 10px; }
        .savings-tag { display: inline-block; background: var(--totalplay-orange); color: white; padding: 4px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; margin-top: 10px; }
        .features-list { list-style: none; margin-bottom: 25px; }
        .features-list li { padding: 10px 0; border-bottom: 1px solid rgba(255,255,255,0.05); display: flex; align-items: center; gap: 12px; }
        .check-icon { color: var(--totalplay-green); }
        .btn-package { width: 100%; background: linear-gradient(135deg, var(--totalplay-purple), var(--totalplay-cyan)); color: white; border: none; padding: 16px; border-radius: 12px; font-size: 16px; font-weight: 700; cursor: pointer; text-decoration: none; display: flex; align-items: center; justify-content: center; gap: 8px; }
        .btn-package.featured-btn { background: linear-gradient(135deg, var(--totalplay-orange), var(--totalplay-pink)); }
        
        .testimonials-section { padding: 100px 20px; background: #0a0a0a; }
        .testimonials-grid { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
        .testimonial-card { background: linear-gradient(145deg, #1a1a1a, #0d0d0d); border: 1px solid rgba(255,255,255,0.1); border-radius: 20px; padding: 30px; position: relative; }
        .testimonial-card::before { content: '"'; font-size: 60px; color: var(--totalplay-purple); opacity: 0.3; position: absolute; top: 10px; left: 20px; font-family: serif; }
        .testimonial-text { font-size: 16px; line-height: 1.6; margin-bottom: 20px; position: relative; z-index: 1; }
        .testimonial-author { display: flex; align-items: center; gap: 15px; }
        .author-avatar { width: 50px; height: 50px; border-radius: 50%; background: linear-gradient(135deg, var(--totalplay-purple), var(--totalplay-cyan)); display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 20px; }
        .stars { color: var(--totalplay-yellow); }
        
        .benefits-section { padding: 100px 20px; background: linear-gradient(180deg, #0a0a0a, #0f0f0f); }
        .benefits-grid { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; }
        .benefit-card { background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.1); border-radius: 20px; padding: 40px 30px; text-align: center; transition: all 0.3s; }
        .benefit-card:hover { background: rgba(107,44,145,0.1); transform: translateY(-5px); }
        .benefit-icon { font-size: 48px; margin-bottom: 20px; }
        .benefit-card h3 { font-size: 20px; font-weight: 700; margin-bottom: 10px; }
        .benefit-card p { color: var(--text-gray); font-size: 15px; }
        
        .final-cta { padding: 100px 20px; background: linear-gradient(135deg, var(--totalplay-purple), var(--totalplay-purple-dark)); text-align: center; }
        .final-cta h2 { font-size: clamp(32px, 6vw, 56px); font-weight: 900; margin-bottom: 20px; }
        .btn-final { display: inline-flex; align-items: center; gap: 12px; background: white; color: var(--totalplay-purple); padding: 25px 60px; border-radius: 50px; font-size: 20px; font-weight: 800; text-decoration: none; transition: all 0.3s; }
        .btn-final:hover { transform: scale(1.05); }
        .phone-big { font-size: 32px; font-weight: 900; margin-top: 30px; display: block; color: var(--totalplay-cyan); }
        
        .exit-popup { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 2000; justify-content: center; align-items: center; backdrop-filter: blur(5px); }
        .exit-popup.active { display: flex; }
        .exit-popup-content { background: linear-gradient(145deg, #1a1a1a, #0d0d0d); border: 2px solid var(--totalplay-orange); border-radius: 24px; padding: 40px; max-width: 500px; width: 90%; text-align: center; position: relative; }
        .exit-popup-close { position: absolute; top: 15px; right: 20px; font-size: 28px; cursor: pointer; color: var(--text-gray); }
        .exit-popup h3 { font-size: 28px; margin-bottom: 15px; color: var(--totalplay-orange); }
        .discount-badge { background: var(--totalplay-orange); color: white; padding: 10px 20px; border-radius: 50px; font-size: 18px; font-weight: 800; display: inline-block; margin: 20px 0; animation: pulse 1.5s infinite; }
        
        .toast-container { position: fixed; bottom: 120px; left: 50%; transform: translateX(-50%); z-index: 1500; display: flex; flex-direction: column; gap: 10px; pointer-events: none; }
        .toast { background: rgba(0,0,0,0.9); border: 1px solid var(--totalplay-purple); border-radius: 10px; padding: 15px 25px; color: white; font-size: 14px; animation: slideUp 0.3s ease; }
        @keyframes slideUp { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        
        .social-proof-bar { position: fixed; bottom: 0; left: 0; right: 0; background: rgba(10,10,10,0.95); backdrop-filter: blur(10px); border-top: 1px solid rgba(107,44,145,0.3); padding: 15px; z-index: 998; display: flex; justify-content: center; align-items: center; gap: 30px; font-size: 14px; }
        .social-proof-item { display: flex; align-items: center; gap: 8px; color: var(--text-gray); }
        .social-proof-item strong { color: var(--totalplay-cyan); }
        
        .whatsapp-float { position: fixed; bottom: 80px; right: 30px; width: 70px; height: 70px; background: linear-gradient(135deg, #25D366, #128C7E); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; font-size: 36px; text-decoration: none; box-shadow: 0 8px 30px rgba(37,211,102,0.4); z-index: 999; animation: bounce 2s infinite; }
        @keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
        
        @media (max-width: 768px) {
            .urgency-bar { font-size: 11px; padding: 8px; }
            .countdown { margin-left: 5px; gap: 3px; }
            .countdown-item { padding: 2px 5px; font-size: 11px; min-width: 22px; }
            header { top: 32px; }
            .form-row { grid-template-columns: 1fr; }
            .package-card.featured { grid-column: 1; }
            .social-proof-bar { flex-direction: column; gap: 8px; font-size: 12px; padding: 10px; }
            .whatsapp-float { width: 60px; height: 60px; font-size: 30px; bottom: 100px; right: 20px; }
        }
        
        .fade-in { opacity: 0; transform: translateY(30px); transition: opacity 0.6s, transform 0.6s; }
        .fade-in.visible { opacity: 1; transform: translateY(0); }
    </style>
</head>
<body>
    <div class="urgency-bar">
        🔥 OFERTA ESPECIAL TERMINA EN: 
        <div class="countdown">
            <span class="countdown-item" id="days">02</span>:
            <span class="countdown-item" id="hours">14</span>:
            <span class="countdown-item" id="minutes">35</span>:
            <span class="countdown-item" id="seconds">42</span>
        </div>
    </div>

    <header id="header">
        <div class="header-container">
            <div class="logo">Total<span>play</span></div>
            <a href="https://wa.me/525636433804?text=Hola!%20Me%20interesa%20contratar%20Totalplay" class="btn-whatsapp-header" target="_blank" onclick="trackConversion('header_whatsapp')">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
                Contratar
            </a>
        </div>
    </header>

    <section class="hero">
        <div class="hero-content">
            <div class="badge-promo">⚡ Promoción por Tiempo Limitado</div>
            <h1>Un solo internet,<br><span class="highlight">muchos universos</span></h1>
            <p style="font-size: clamp(18px, 4vw, 24px); opacity: 0.9; margin-bottom: 40px;">Fibra óptica simétrica + TV HD con los mejores canales<br>Instalación GRATIS • Soporte 24/7</p>
            
            <div class="hero-price-box">
                <div style="font-size: 14px; text-transform: uppercase; letter-spacing: 3px; opacity: 0.8; margin-bottom: 10px;">Paquete Estrella</div>
                <div class="price-main">$390<span style="font-size: 24px;">/mes</span></div>
                <div style="font-size: 18px; margin-top: 10px;">
                    <span class="price-strike">$490</span>
                    <strong>100 Mbps + 185 canales HD</strong>
                </div>
            </div>

            <a href="https://wa.me/525636433804?text=Hola!%20Quiero%20el%20paquete%20de%20100%20Megas%20por%20$390" class="btn-hero" target="_blank" onclick="trackConversion('hero_whatsapp')">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
                Contratar por WhatsApp
            </a>

            <div class="lead-form-section">
                <div class="lead-form-title">📋 O déjanos 
