# Movie App

## Overview

Movie App is a web application built with React and Vite, designed to help users search for movies and explore trending movies. It leverages the TMDB (The Movie Database) API to fetch movie data and provides a user-friendly interface to browse and discover movies.

## Features

- **Search Movies**: Search for movies by title using the TMDB API.
- **Trending Movies**: Browse a list of currently trending movies.
- **Responsive Design**: Optimized for both desktop and mobile devices.

## Tech Stack

**Frontend**: React, Vite

- **API**: TMDB API for movie data
- **Styling**: CSS (with potential use of Tailwind CSS or similar frameworks)
- **Deployment**: Configured for deployment with Vite

## Installation

To run the Movie App locally, follow these steps:

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/MeetMahadevwala/movie-app.git
   cd movie-app
   ```

2. **Install Dependencies**: Ensure you have Node.js installed, then run:

   ```bash
   npm install
   ```

3. **Set Up Environment Variables**: Create a `.env` file in the root directory and add your TMDB API key:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   ```

   You can obtain an API key from TMDB.

4. **Run the Development Server**: Start the app with:

   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:5173` (or another port specified by Vite).

## Usage

- **Search**: Use the search bar to find movies by title.
- **Browse Trending**: Check out the trending section to see popular movies.

## Acknowledgements

- TMDB for providing the movie data API.
- Vite for the fast build tool.
- React for the frontend framework.