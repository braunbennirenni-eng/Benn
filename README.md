<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BenjaminTube – Deine Creator live</title>
  <style>
    body {
      background: linear-gradient(135deg, gold, green, purple);
      margin: 0;
      font-family: sans-serif;
      color: white;
      text-align: center;
    }
    h1 {
      margin-top: 20px;
      font-size: 28px;
    }
    .video-grid {
      display: flex;
      flex-direction: column;
      gap: 20px;
      padding: 20px;
      align-items: center;
    }
    iframe {
      width: 90%;
      max-width: 600px;
      height: 315px;
      border-radius: 12px;
      border: none;
    }
    #liveBanner {
      background: red;
      color: white;
      padding: 10px;
      font-weight: bold;
      display: none;
    }
  </style>
</head>
<body>
  <h1>🎬 BenjaminTube – Die neuesten Videos deiner Creator</h1>
  <div id="liveBanner">🔴 Livestream läuft!</div>
  <div class="video-grid" id="videoGrid"></div>

  <script>
    const channelIds = [
      "UC2x6ZJbZkXJZs3tEwz3tU1g", // Paluten
      "UCW5xCzjGJtXQv4zGzvZ9ZJg", // Techtastisch
      "UCzKxKxKxKxKxKxKxKxKxKx", // Beispiel: Rhababs
      // Weitere IDs hier einfügen
    ];

    async function loadVideos() {
      const grid = document.getElementById("videoGrid");
      grid.innerHTML = "";

      for (const id of channelIds) {
        const feedUrl = `https://www.youtube.com/feeds/videos.xml?channel_id=${id}`;
        try {
          const res = await fetch(`https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(feedUrl)}`);
          const data = await res.json();
          const videos = data.items.slice(0, 10); // Zeige 10 Videos pro Kanal

          videos.forEach(video => {
            const iframe = document.createElement("iframe");
            iframe.src = `https://www.youtube.com/embed/${video.guid.split(":")[1]}`;
            iframe.allowFullscreen = true;
            grid.appendChild(iframe);

            if (video.title.toLowerCase().includes("live")) {
              document.getElementById("liveBanner").style.display = "block";
            }
          });
        } catch (e) {
          console.warn("Konnte Feed nicht laden:", e);
        }
      }
    }

    loadVideos();
    setInterval(loadVideos, 300000); // Alle 5 Minuten neu laden
  </script>
</body>
</html>
