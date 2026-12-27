# CovidTracker

A React dashboard that presents COVID-19 statistics by country and city, alongside dedicated news and informational pages.

**Live Demo:** [covidtrackerweb.netlify.app](https://covidtrackerweb.netlify.app/)

## Features

- **Global & Country Data:** Browse COVID-19 statistics powered by Axios API calls.
- **City-Level Details:** Dedicated view for drilling into city-specific numbers (`detailsByCity.js`).
- **News & About Pages:** Multi-page navigation with React Router DOM.
- **Material UI Components:** Styled with `@mui/material`, `@mui/icons-material`, and `styled-components`.

## Tech Stack

- **Framework:** React (Create React App)
- **Routing:** React Router DOM
- **UI & Styling:** Material UI, `@emotion/react`, `styled-components`, `@fontsource/roboto`
- **HTTP Client:** Axios

## Getting Started

```bash
git clone https://github.com/brijeshyadav2312/CovidTracker.git
cd CovidTracker
npm install
npm start
```

### Build for Production

```bash
npm run build
```

## Project Structure

```text
src/
├── pages/             # Navbar, Home, countryData, News, About, Footer
├── covidDetails.js    # Country/summary data view
├── detailsByCity.js   # City breakdown view
└── resources.js       # Shared constants and resources
```
