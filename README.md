# y-z-k
evlilik teklif yüzükleri
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Benimle Bir Ömre Var Mısın?</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #fdfbf7;
            --primary-color: #d4af37; /* Gold */
            --text-color: #4a4a4a;
            --accent-color: #e2b3c2; /* Rose Pink */
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Montserrat', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background: white;
            max-width: 500px;
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            padding: 30px;
            text-align: center;
            border: 1px solid rgba(212, 175, 55, 0.15);
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 26px;
            color: var(--primary-color);
            margin-bottom: 10px;
            font-weight: 600;
        }

        .subtitle {
            font-size: 14px;
            color: #8a8a8a;
            margin-bottom: 30px;
            line-height: 1.6;
        }

        /* Steps */
        .step {
            display: none;
        }

        .step.active {
            display: block;
            animation: fadeIn 0.5s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Ring Grid */
        .ring-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        .ring-card {
            border: 2px solid #f0f0f0;
            border-radius: 15px;
            padding: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
        }

        .ring-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }

        .ring-card.selected {
            border-color: var(--primary-color);
            background-color: rgba(214, 175, 55, 0.03);
        }

        .ring-image {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 10px;
            margin-bottom: 10px;
            background-color: #fafafa;
        }

        .ring-title {
            font-family: 'Playfair Display', serif;
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .ring-desc {
            font-size: 12px;
            color: #777;
        }

        /* Size Grid */
        .size-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin: 20px 0 30px 0;
        }

        .size-btn {
            border: 1px solid #ddd;
            background: white;
            padding: 12px 0;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.2s ease;
        }

        .size-btn:hover {
            border-color: var(--primary-color);
        }

        .size-btn.selected {
            background-color: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        /* Buttons */
        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 15px;
            font-weight: 600;
            border-radius: 30px;
            cursor: pointer;
            width: 100%;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(214, 175, 55, 0.3);
        }

        .btn:hover {
            background-color: #bda030;
            transform: translateY(-2px);
        }

        .btn:disabled {
            background-color: #cccccc;
            box-shadow: none;
            cursor: not-allowed;
        }

        .whatsapp-btn {
            background-color: #25D366;
            box-shadow: 0 5px 15px rgba(37, 211, 102, 0.3);
            text-decoration: none;
            display: inline-block;
            box-sizing: border-box;
        }

        .whatsapp-btn:hover {
            background-color: #20ba5a;
        }

        .heart-icon {
            color: #e2b3c2;
            font-size: 30px;
            margin-bottom: 15px;
        }
    </style>
</head>
<body>

<div class="container">
    <div id="step-1" class="step active">
        <div class="heart-icon">♥</div>
        <h1>Senin İçin Seçtiklerim</h1>
        <p class="subtitle">Hayatımı güzelleştiren insan, senin için seçtiğim tasarımlardan en çok kalbini çalanı seçer misin?</p>
        
        <div class="ring-grid">
            <div class="ring-card" onclick="selectRing('Sarı Altın Klasik Tektaş', this)">
                <img src="https://images.unsplash.com/photo-1605100804763-247f67b3557e?auto=format&fit=crop&w=500&q=80" alt="Sarı Altın" class="ring-image">
                <div class="ring-title">Sarı Altın Klasik</div>
                <div class="ring-desc">Zamansız bir asalet, göz alıcı sarı altın montür.</div>
            </div>
            <div class="ring-card" onclick="selectRing('Beyaz Altın Zarafet Tektaş', this)">
                <img src="https://images.unsplash.com/photo-1598560917505-59a3ad559071?auto=format&fit=crop&w=500&q=80" alt="Beyaz Altın" class="ring-image">
                <div class="ring-title">Beyaz Altın Zarafet</div>
                <div class="ring-desc">Modern ve duru bir ışıltı, beyaz altın şıklığı.</div>
            </div>
            <div class="ring-card" onclick="selectRing('Rose Gold Vintage Tektaş', this)">
                <img src="https://images.unsplash.com/photo-1603561591411-07134e71a2a9?auto=format&fit=crop&w=500&q=80" alt="Rose Gold" class="ring-image">
                <div class="ring-title">Rose Gold Rüya</div>
                <div class="ring-desc">Romantik ruhlar için pembe altının sıcak dokunuşu.</div>
            </div>
        </div>

        <button id="next-1" class="btn" onclick="goToStep(2)" disabled>Ölçü Seçimine Geç</button>
    </div>

    <div id="step-2" class="step">
        <div class="heart-icon">💍</div>
        <h1>Parmak Ölçün</h1>
        <p class="subtitle">Sana en uygun yüzük ölçüsünü seçebilirsin. (Eğer tam emin değilsen tahminini seçebilirsin sevgilim, sonradan ayarlayabiliriz.)</p>
        
        <div class="size-grid">
            <button class="size-btn" onclick="selectSize(8, this)">8</button>
            <button class="size-btn" onclick="selectSize(9, this)">9</button>
            <button class="size-btn" onclick="selectSize(10, this)">10</button>
            <button class="size-btn" onclick="selectSize(11, this)">11</button>
            <button class="size-btn" onclick="selectSize(12, this)">12</button>
            <button class="size-btn" onclick="selectSize(13, this)">13</button>
            <button class="size-btn" onclick="selectSize(14, this)">14</button>
            <button class="size-btn" onclick="selectSize(15, this)">15</button>
            <button class="size-btn" onclick="selectSize(16, this)">16</button>
            <button class="size-btn" onclick="selectSize(17, this)">17</button>
            <button class="size-btn" onclick="selectSize(18, this)">18</button>
            <button class="size-btn" onclick="selectSize(19, this)">19</button>
        </div>

        <button id="next-2" class="btn" onclick="goToStep(3)" disabled>Seçimi Tamamla</button>
    </div>

    <div id="step-3" class="step">
        <div class="heart-icon">✨</div>
        <h1>Harika Bir Seçim!</h1>
        <p class="subtitle">Seçtiğin yüzüğü ve ölçüyü kaydettim. Şimdi aşağıdaki butona tıklayarak seçtiğin modeli bana gönderebilirsin. Seni çok seviyorum!</p>
        
        <div style="background: #fafafa; border-radius: 12px; padding: 20px; margin-bottom: 30px; border: 1px dashed #d4af37;">
            <p style="font-size: 14px; margin-bottom: 8px;"><strong>Seçtiğin Model:</strong> <span id="summary-ring" style="color:#d4af37; font-weight:600;">-</span></p>
            <p style="font-size: 14px;"><strong>Parmak Ölçün:</strong> <span id="summary-size" style="color:#d4af37; font-weight:600;">-</span></p>
        </div>

        <a id="whatsapp-link" href="#" target="_blank" class="btn whatsapp-btn">Seçimimi Gönder 💬</a>
    </div>
</div>

<script>
    // BURAYI KENDİ TELEFON NUMARANLA DEĞİŞTİR (Başında 90 olacak şekilde birleşik yaz)
    const MY_PHONE_NUMBER = "905001234567"; 

    let selectedRing = "";
    let selectedSize = "";

    function selectRing(ringName, element) {
        // Remove selection from all cards
        document.querySelectorAll('.ring-card').forEach(card => card.classList.remove('selected'));
        // Add selection to clicked card
        element.classList.add('selected');
        
        selectedRing = ringName;
        document.getElementById('next-1').disabled = false;
    }

    function selectSize(size, element) {
        // Remove selection from all buttons
        document.querySelectorAll('.size-btn').forEach(btn => btn.classList.remove('selected'));
        // Add selection to clicked button
        element.classList.add('selected');

        selectedSize = size;
        document.getElementById('next-2').disabled = false;
    }

    function goToStep(stepNum) {
        // Hide all steps
        document.querySelectorAll('.step').forEach(step => step.classList.remove('active'));
        // Show target step
        document.getElementById('step-' + stepNum).classList.add('active');

        if(stepNum === 3) {
            document.getElementById('summary-ring').innerText = selectedRing;
            document.getElementById('summary-size').innerText = selectedSize + " Numara";

            // WhatsApp link generator
            const message = `Hayatım, senin için hazırladığım sayfadan yüzüğümü seçtim! 😍💍\n\n✨ Seçtiğim Model: *${selectedRing}*\n📏 Parmak Ölçüm: *${selectedSize}*`;
            const encodedMessage = encodeURIComponent(message);
            document.getElementById('whatsapp-link').href = `https://wa.me/${MY_PHONE_NUMBER}90386023164=${encodedMessage}`;
        }
    }
</script>

</body>
</html>
