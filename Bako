<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Site basique — Envoyer</title>
  <style>
    /* Style simple et centré */
    :root{--bg:#f6f7fb;--card:#ffffff;--accent:#2563eb}
    html,body{height:100%;margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial}
    body{display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,var(--bg),#e9eefb);padding:20px}
    .card{background:var(--card);padding:28px;border-radius:12px;box-shadow:0 8px 24px rgba(20,30,60,0.08);max-width:420px;width:100%;text-align:center}
    h1{margin:0 0 12px;font-size:20px}
    p{margin:0 0 20px;color:#4b5563}
    .btn{
      display:inline-flex;align-items:center;gap:10px;padding:10px 18px;border-radius:10px;border:0;background:var(--accent);
      color:white;font-weight:600;font-size:15px;cursor:pointer;box-shadow:0 6px 18px rgba(37,99,235,0.18);
    }
    .btn:disabled{opacity:0.6;cursor:not-allowed;box-shadow:none}
    .status{margin-top:18px;color:#065f46;font-weight:600;display:none}
    .hidden{display:none}
    input[type="text"]{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9f2;margin-bottom:12px;font-size:14px}
    footer{margin-top:18px;font-size:12px;color:#7b8794}
  </style>
</head>
<body>
  <div class="card" role="main">
    <h1>Test — Bouton Envoyer</h1>
    <p>Entrez un texte et appuie sur <strong>Envoyer</strong> pour voir que le site fonctionne.</p>

    <!-- Simple input pour tester l'interaction -->
    <form id="demoForm" onsubmit="return false;">
      <input id="message" type="text" placeholder="Tape quelque chose..." aria-label="message" />
      <div>
        <button id="sendBtn" class="btn" type="button">✉️ Envoyer</button>
      </div>
    </form>

    <!-- Message de statut -->
    <div id="status" class="status" role="status" aria-live="polite">Message envoyé ✔️</div>

    <footer>Fichier : <code>index.html</code></footer>
  </div>

  <script>
    // Comportement du bouton : simule l'envoi et montre un message de confirmation.
    const btn = document.getElementById('sendBtn');
    const status = document.getElementById('status');
    const input = document.getElementById('message');

    btn.addEventListener('click', () => {
      // lecture du texte (juste pour simuler)
      const text = input.value.trim();

      // Effet visuel : désactiver + changement de texte pendant 700ms
      btn.disabled = true;
      const previous = btn.innerHTML;
      btn.innerHTML = 'Envoi...';

      setTimeout(() => {
        // Afficher le statut (si texte vide on affiche "Envoyé — vide")
        status.textContent = text ? `Message envoyé : "${text}" ✔️` : 'Message envoyé (vide) ✔️';
        status.style.display = 'block';

        // rétablir bouton après 1.5s
        setTimeout(() => {
          btn.disabled = false;
          btn.innerHTML = previous;
          input.value = '';           // vider le champ pour retester
        }, 1500);
      }, 700);
    });
  </script>
</body>
</html>
