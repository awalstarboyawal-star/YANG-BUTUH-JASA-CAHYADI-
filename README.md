# YANG-BUTUH-JASA-CAHYADI-
Buatkan yang butuh jasa bikin website 
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Profil Cahyadi</title>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;700&display=swap" rel="stylesheet" />
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Outfit', sans-serif;
      background: linear-gradient(to right, #0f2027, #203a43, #2c5364);
      color: #fff;
      padding: 2rem;
    }
    header {
      text-align: center;
      margin-bottom: 2rem;
    }
    header h1 {
      font-size: 3rem;
      color: #00ffff;
    }
    header p {
      font-size: 1.2rem;
      color: #ddd;
    }
    .container {
      max-width: 800px;
      margin: auto;
      background: rgba(255, 255, 255, 0.05);
      padding: 2rem;
      border-radius: 15px;
      box-shadow: 0 0 10px rgba(0, 255, 255, 0.2);
    }
    section {
      margin-bottom: 2rem;
    }
    h2 {
      color: #00ffff;
      margin-bottom: 0.5rem;
    }
    ul {
      list-style: none;
      padding-left: 1rem;
    }
    ul li::before {
      content: "🔹";
      margin-right: 0.5rem;
    }
    a {
      color: #00ffff;
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }
    form {
      display: flex;
      flex-direction: column;
    }
    input, textarea {
      padding: 10px;
      margin: 8px 0;
      border-radius: 8px;
      border: none;
      outline: none;
      font-size: 1rem;
    }
    button {
      background-color: #00ffff;
      color: #000;
      border: none;
      padding: 10px;
      font-weight: bold;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background-color: #00dddd;
    }
    footer {
      text-align: center;
      margin-top: 2rem;
      font-size: 0.9rem;
      color: #aaa;
    }
  </style>
</head>
<body>
  <header>
    <h1>Cahyadi</h1>
    <p>Editor ✦ Programmer ✦ Otomotif Enthusiast</p>
  </header>

  <div class="container">
    <section>
      <h2>Tentang Saya</h2>
      <p>Halo, saya Cahyadi! Seorang yang hobi ngedit, jago di bidang programming, dan juga suka banget sama dunia otomotif. Saya suka membangun hal baru, baik itu website, aplikasi, maupun mesin motor.</p>
    </section>

    <section>
      <h2>Hobi & Keahlian</h2>
      <ul>
        <li>Editing (Foto & Video)</li>
        <li>Programming (HTML, CSS, JavaScript, dsb)</li>
        <li>Ngerakit motor / otomotif</li>
      </ul>
    </section>

    <section>
      <h2>Impian</h2>
      <p>Saya bercita-cita membangun bisnis sendiri, terutama di bidang toko yang menggabungkan teknologi dan otomotif.</p>
    </section>

    <section>
      <h2>Sosial Media</h2>
      <p>📺 YouTube: <a href="https://www.youtube.com/@Ceritaawal1" target="_blank">Cerita Awal</a></p>
    </section>

    <section>
      <h2>Kontak Saya</h2>
      <form action="https://wa.me/6287775671827" target="_blank">
        <label for="name">Nama Kamu</label>
        <input type="text" id="name" name="name" placeholder="Nama kamu..." required />

        <label for="message">Pesan</label>
        <textarea id="message" name="message" rows="4" placeholder="Tulis pesanmu..." required></textarea>

        <button type="submit">Kirim ke WhatsApp</button>
      </form>
    </section>
  </div>

  <footer>
    &copy; 2025 Cahyadi | Dibuat dengan semangat
  </footer>
</body>
</html>
