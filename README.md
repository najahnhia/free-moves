<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FreeFlicks Archive - 2026 & Upcoming</title>
    <style>
        body { font-family: Arial, sans-serif; background: #0f0f0f; color: #eee; margin: 0; padding: 0; }
        header { background: #000; padding: 25px; text-align: center; }
        h1 { color: #ffcc00; margin: 0; }
        .search { padding: 14px; width: 75%; max-width: 650px; margin: 15px auto; display: block; border-radius: 8px; border: none; font-size: 1.1em; }
        .featured { background: linear-gradient(135deg, #8B0000, #4B0000); padding: 25px; margin: 20px; border-radius: 12px; text-align: center; }
        .categories { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; padding: 20px; background: #1a1a1a; }
        .cat-btn { background: #222; color: #ffcc00; padding: 12px 24px; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; transition: all 0.3s; }
        .cat-btn.active { background: #ffcc00; color: #000; transform: scale(1.05); }
        .movie-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 25px; padding: 30px; }
        .movie-card { background: #1f1f1f; border-radius: 12px; overflow: hidden; transition: all 0.3s; }
        .movie-card:hover { transform: translateY(-8px); box-shadow: 0 10px 20px rgba(255,204,0,0.4); }
        .trailer { position: relative; padding-top: 56.25%; background: #000; }
        .trailer iframe { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
        .movie-info { padding: 16px; }
        .movie-info h3 { margin: 0 0 10px 0; }
        .watch-btn { background: #ffcc00; color: #000; border: none; padding: 12px; border-radius: 8px; cursor: pointer; width: 100%; font-weight: bold; margin-top: 8px; }
        .upcoming { color: #ffcc00; font-size: 0.9em; }
    </style>
</head>
<body>

    <header>
        <h1>🎬 FreeFlicks Archive</h1>
        <p>Bollywood • Tamil • South Indian • 2026 & Upcoming</p>
        <input type="text" id="searchInput" class="search" placeholder="Search movies or actors...">
    </header>

    <div class="featured">
        <h2>🔥 2026 & UPCOMING HITS</h2>
        <h3>Jana Nayagan (Vijay) • Durandur 1 & 2</h3>
    </div>

    <div class="categories">
        <button class="cat-btn active" data-category="all">All</button>
        <button class="cat-btn" data-category="bollywood">Bollywood</button>
        <button class="cat-btn" data-category="tamil">Tamil</button>
        <button class="cat-btn" data-category="south">South Indian</button>
        <button class="cat-btn" data-category="upcoming">2026 Upcoming</button>
    </div>

    <div class="movie-grid" id="movieGrid"></div>

    <footer style="text-align:center; padding:30px; background:#000;">
        <p>FreeFlicks Archive • New & Classic Indian Cinema</p>
    </footer>

    <script>
        const movies = [
            // 2026 & Upcoming
            { title: "Jana Nayagan", year: "2025-26", genre: "tamil", trailer: "https://www.youtube.com/embed/dQw4w9wgxcq", link: "#", upcoming: true },
            { title: "Durandur Part 1", year: "2026", genre: "bollywood", trailer: "https://www.youtube.com/embed/9zO0x9zO0x9", link: "#", upcoming: true },
            { title: "Durandur Part 2", year: "2026", genre: "bollywood", trailer: "https://www.youtube.com/embed/8zO0x9zO0x9", link: "#", upcoming: true },

            // Bollywood
            { title: "Pathaan", year: "2023", genre: "bollywood", trailer: "https://www.youtube.com/embed/7zO0x9zO0x9", link: "#" },
            { title: "Sholay", year: "1975", genre: "bollywood", trailer: "https://www.youtube.com/embed/6zO0x9zO0x9", link: "#" },

            // Tamil
            { title: "GOAT", year: "2024", genre: "tamil", trailer: "https://www.youtube.com/embed/5zO0x9zO0x9", link: "#" },
            { title: "Thangalaan", year: "2024", genre: "tamil", trailer: "https://www.youtube.com/embed/4zO0x9zO0x9", link: "#" },

            // South Indian
            { title: "Kalki 2898 AD", year: "2024", genre: "south", trailer: "https://www.youtube.com/embed/3zO0x9zO0x9", link: "#" },
            { title: "Manjummel Boys", year: "2024", genre: "south", trailer: "https://www.youtube.com/embed/2zO0x9zO0x9", link: "#" }
        ];

        const grid = document.getElementById('movieGrid');

        function renderMovies(list) {
            grid.innerHTML = '';
            list.forEach(m => {
                const card = document.createElement('div');
                card.className = 'movie-card';
                card.innerHTML = `
                    <div class="trailer">
                        <iframe src="${m.trailer}" title="${m.title} Trailer" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
                    </div>
                    <div class="movie-info">
                        <h3>${m.title} (${m.year}) ${m.upcoming ? '<span class="upcoming">[Upcoming]</span>' : ''}</h3>
                        <button class="watch-btn" onclick="alert('Full movie coming soon!')">▶ Watch Full Movie</button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        document.querySelectorAll('.cat-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                
                const cat = btn.dataset.category;
                let filtered = movies;

                if (cat !== 'all') {
                    filtered = movies.filter(m => m.genre === cat);
                }

                renderMovies(filtered);
            });
        });

        document.getElementById('searchInput').addEventListener('keyup', (e) => {
            const term = e.target.value.toLowerCase();
            const filtered = movies.filter(m => m.title.toLowerCase().includes(term));
            renderMovies(filtered);
        });

        // Initial load
        renderMovies(movies);
    </script>
</body>
</html>
