# Article Popularity-Based News Website

An academic project exploring how article popularity signals can be used to organise and present a news feed. The repository combines a React front end, sample news data, supporting scripts and project documentation.

## Project components
- `web/news/` — React application created with Create React App.
- `web/news/src/components/` — navigation, top-story and news components.
- `web/news/src/components/jsons/` — JSON data and related UI components.
- `algorithms/implemented algorithms/` — Python scripts exploring news retrieval, trending topics and feed ranking.
- `algorithms/pdfs/` — project reports, presentation material and diagrams.

## Front-end functionality
The React app includes a navigation component, a top-stories section and a latest-news section. Its application state includes location and category selections, which are passed to the news components.

## Run the React application
1. Install Node.js and npm.
2. Change into the front-end directory:

   ```bash
   cd "web/news"
   ```

3. Install dependencies and start the development server:

   ```bash
   npm install
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000).

Build a production bundle with `npm run build`.

## Algorithm scripts
The Python scripts in `algorithms/implemented algorithms/` explore retrieving article links from trending topics and extracting article text. Some scripts depend on external services and command-line tools such as `twurl`, Google search libraries and NewsPlease. Their historical API assumptions may no longer work without changes.

The scripts also include legacy Python syntax and environment-specific behavior. Treat them as research prototypes and review dependencies and API availability before running them.

## Project documentation
The `algorithms/pdfs/` directory contains design reports, proposed-method material and presentation files that provide additional project context.

## Limitations
This repository combines research artefacts and a front-end prototype. The presence of a ranking or retrieval script does not mean it is currently integrated into the React application.

## License
No license is currently specified. Check third-party dependency and dataset terms before reuse.
