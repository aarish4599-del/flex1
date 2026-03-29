<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MovieHub - Discover Great Movies</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            overflow-x: hidden;
        }

        /* Header */
        header {
            background: rgba(0,0,0,0.9);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ff6b6b;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #ff6b6b;
        }

        .search-box {
            display: flex;
            background: rgba(255,255,255,0.1);
            border-radius: 25px;
            padding: 0.5rem;
        }

        .search-box input {
            background: none;
            border: none;
            color: white;
            padding: 0.5rem 1rem;
            outline: none;
        }

        .search-box input::placeholder {
            color: rgba(255,255,255,0.7);
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23000" width="1200" height="600"/><circle fill="%23ff6b6b" opacity="0.1" cx="200" cy="150" r="100"/><circle fill="%23feca57" opacity="0.1" cx="800" cy="200" r="120"/><circle fill="%2348dbfb" opacity="0.1" cx="1000" cy="400" r="80"/></svg>');
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .cta-button {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            color: white;
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: transform 0.3s;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .cta-button:hover {
            transform: translateY(-3px);
        }

        /* Movies Grid */
        .movies-section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
        }

        .movies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .movie-card {
            background: rgba(255,255,255,0.1);
            border-radius: 20px;
            overflow: hidden;
            transition: all 0.3s;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2);
        }

        .movie-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .movie-poster {
            width: 100%;
            height: 400px;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            position: relative;
        }

        .movie-info {
            padding: 1.5rem;
        }

        .movie-title {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        .movie-rating {
            color: #feca57;
            font-weight: bold;
            margin-bottom: 0.5rem;
        }

        .movie-genre {
            color: #4ecdc4;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .movie-description {
            font-size: 0.9rem;
            line-height: 1.5;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .movies-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Scroll animations */
        .movie-card {
            opacity: 0;
            transform: translateY(50px);
        }

        .movie-card.animate {
            opacity: 1;
            transform: translateY(0);
            transition: all 0.6s ease;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">🎬 MovieHub</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#movies">Movies</a></li>
                <li><a href="#genres">Genres</a></li>
                <li><a href="#about">About</a></li>
            </ul>
            <div class="search-box">
                <i class="fas fa-search"></i>
                <input type="text" placeholder="Search movies...">
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Discover Amazing Movies</h1>
            <p>Find your next favorite film from our curated collection</p>
            <button class="cta-button">Explore Now</button>
        </div>
    </section>

    <!-- Movies Section -->
    <section id="movies" class="movies-section">
        <h2 class="section-title">Featured Movies</h2>
        <div class="movies-grid" id="moviesGrid">
            <!-- Movies will be populated by JavaScript -->
        </div>
    </section>

    <script>
        // Sample movie data
        const movies = [
            {
                title: "Inception",
                rating: "8.8",
                genre: "Sci-Fi, Action",
                description: "A thief who steals corporate secrets through dream-sharing technology is given the inverse task of planting an idea into the mind of a CEO."
            },
            {
                title: "The Matrix",
                rating: "8.7",
                genre: "Sci-Fi, Action",
                description: "A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers."
            },
            {
                title: "Interstellar",
                rating: "8.6",
                genre: "Sci-Fi, Drama",
                description: "A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival."
            },
            {
                title: "The Godfather",
                rating: "9.2",
                genre: "Crime, Drama",
                description: "The aging patriarch of an organized crime dynasty transfers control of his clandestine empire to his reluctant son."
            },
            {
                title: "Fight Club",
                rating: "8.8",
                genre: "Drama",
                description: "An insomniac office worker and a devil-may-care soap maker form an underground fight club that evolves into something much more."
            },
            {
                title: "Pulp Fiction",
                rating: "8.9",
                genre: "Crime, Drama",
                description: "The lives of two mob hitmen, a boxer, a gangster and his wife, and a pair of diner bandits intertwine."
            }
        ];

        // Populate movies grid
        function createMovieCards() {
            const grid = document.getElementById('moviesGrid');
            movies.forEach((movie, index) => {
                const card = document.createElement('div');
                card.className = 'movie-card';
                card.style.animationDelay = `${index * 0.1}s`;
                card.innerHTML = `
                    <div class="movie-poster">
                        <i class="fas fa-film"></i>
                    </div>
                    <div class="movie-info">
                        <h3 class="movie-title">${movie.title}</h3>
                        <div class="movie-rating">⭐ ${movie.rating}</div>
                        <div class="movie-genre">${movie.genre}</div>
                        <p class="movie-description">${movie.description}</p>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        // Scroll animations
        function handleScroll() {
            const cards = document.querySelectorAll('.movie-card');
            cards.forEach(card => {
                const cardTop = card.getBoundingClientRect().top;
                const cardVisible = window.innerHeight - 200;
                
                if (cardTop < cardVisible) {
                    card.classList.add('animate');
                }
            });
        }

        // Smooth scrolling for nav links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // CTA button scroll
        document.querySelector('.cta-button').addEventListener('click', () => {
            document.getElementById('movies').scrollIntoView({
                behavior: 'smooth'
            });
        });

        // Search functionality (basic)
        document.querySelector('.search-box input').addEventListener('input', function(e) {
            const searchTerm = e.target.value.toLowerCase();
            const cards = document.querySelectorAll('.movie-card');
            
            cards.forEach(card => {
                const title = card.querySelector('.movie-title').textContent.toLowerCase();
                if (title.includes(searchTerm)) {
                    card.style.display = 'block';
                } else {
                    card.style.display = 'none';
                }
            });
        });

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            createMovieCards();
            window.addEventListener('scroll', handleScroll);
        });

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(0,0,0,0.95)';
            } else {
                header.style.background = 'rgba(0,0,0,0.9)';
            }
        });
    </script>
</body>
</html># flex1
movies
