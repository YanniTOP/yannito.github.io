# yannito.github.io
[page 1 .html](https://github.com/user-attachments/files/23375053/page.1.html)
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Rejoindre — Mon site</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #e3f2fd, #bbdefb);
      font-family: 'Inter', Arial, sans-serif;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 40px 50px;
      border-radius: 20px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.1);
      text-align: center;
      width: 320px;
      max-width: 90%;
      transition: transform 0.2s ease;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    h1 {
      margin-bottom: 20px;
      color: #0b63d6;
      font-size: 22px;
    }

    input[type="text"], input[type="email"] {
      width: 100%;
      padding: 10px 12px;
      margin-bottom: 15px;
      border: 1px solid #cfd8dc;
      border-radius: 8px;
      font-size: 14px;
      transition: border-color 0.2s;
    }

    input:focus {
      border-color: #0b63d6;
      outline: none;
    }

    button {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background-color: #0b63d6;
      color: white;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      transition: background-color 0.3s, transform 0.2s;
    }

    button:hover {
      background-color: #084a9e;
      transform: scale(1.03);
    }

    .footer-text {
      margin-top: 20px;
      font-size: 13px;
      color: #607d8b;
    }

    .confirmation {
      opacity: 0;
      transform: scale(0.9);
      transition: all 0.6s ease;
    }

    .confirmation.show {
      opacity: 1;
      transform: scale(1);
    }

    .checkmark {
      font-size: 40px;
      color: #0b63d6;
      margin-bottom: 10px;
      animation: pop 0.5s ease;
    }

    @keyframes pop {
      0% { transform: scale(0); opacity: 0; }
      70% { transform: scale(1.2); opacity: 1; }
      100% { transform: scale(1); }
    }
  </style>
</head>
<body>
  <div class="card" id="formCard">
    <h1>Fiche de renseignement</h1>
    <form id="joinForm">
      <input type="text" placeholder="Nom complet" required>
      <input type="email" placeholder="Adresse e-mail" required>
      <button type="submit">Rejoindre</button>
    </form>
    <div class="footer-text">Vos informations restent confidentielles.</div>
  </div>

  <div class="card confirmation" id="confirmationCard" style="display:none">
    <div class="checkmark">✅</div>
    <h1>Bienvenue !</h1>
    <p>Merci de nous avoir rejoints.</p>
  </div>

  <script>
    const form = document.getElementById('joinForm');
    const formCard = document.getElementById('formCard');
    const confirmationCard = document.getElementById('confirmationCard');

    form.addEventListener('submit', e => {
      e.preventDefault();
      formCard.style.display = 'none';
      confirmationCard.style.display = 'block';
      setTimeout(() => confirmationCard.classList.add('show'), 100);
    });
  </script>
</body>
</html>
