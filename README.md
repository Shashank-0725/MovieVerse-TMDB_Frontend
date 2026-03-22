# MovieVerse - TMDB Frontend

MovieVerse is a dynamic, responsive frontend web application built using Vanilla JavaScript, HTML, and CSS. It utilizes the [TMDB (The Movie Database) API](https://developer.themoviedb.org/docs) to fetch and display the latest movies, TV shows, and trending entertainment content in a Netflix-style interface.

## 🌟 Features

- **Dynamic Hero Banner**: Auto-sliding banner showcasing top revenue movies with manual navigation controls.
- **Categorized Content**: Browse through curated lists such as:
  - Top Rated, Trending, New Releases, and Coming Soon Movies.
  - Airing Today, Popular, and Top Rated TV Shows.
- **Horizontal Scrolling**: Smooth horizontal scrolling for movie and TV show rows using custom navigational buttons.
- **Search Functionality**: A built-in search bar to quickly find specific movies or TV shows across the TMDB database.
- **Detailed Information Page**: Click on any movie or TV show card to view its high-quality poster, release date, rating, and description.
- **Responsive Design**: Fully responsive layout that adapts seamlessly to desktop, tablet, and mobile devices.
- **Interactive Navigation**: Fixed vertical sidebar for quick traversal between different sections.

## 🚀 Tech Stack

- **HTML5**: Structure and semantics.
- **CSS3**: Styling, animations, flexbox layout, gradient backgrounds, and responsive media queries.
- **Vanilla JavaScript (ES6+)**: DOM manipulation, event handling, and asynchronous `fetch` API requests.
- **TMDB API**: External REST API for fetching movie and TV show data.

## 🛠️ Getting Started

### Prerequisites
You only need a modern web browser and TMDB api key to fetch movies and tv shows

### Installation & Setup

1. **Clone the repository** (or download the source code):
   ```bash
   git clone <repository-url>
   ```

2. **Navigate to the project directory**:
   ```bash
   cd "tmdb frontend"
   ```
3. **Navigate to the Script.js**:
   Enter the TMDB api key in `script.js` file

4. **Open the application**:
   Simply open `index.html` in your preferred web browser. You can do this by double-clicking the file or using an extension like **Live Server** in VS Code for hot-reloading.


## 📁 Project Structure

```text
tmdb frontend/
│
├── assets/          # Contains necessary icons and logo images
├── index.html       # The main HTML document containing the structure
├── script.js        # JavaScript logic for API calls, UI interactions, and search
├── styles.css       # Stylesheet for the application design and responsiveness
└── README.md        # Project documentation
```

##  Acknowledgments
- Data and images provided by [The Movie Database (TMDB)](https://www.themoviedb.org/).
- Typography using "Bebas Neue" from [Google Fonts](https://fonts.google.com/).
