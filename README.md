# One Nation, One Portal

A unified multi-page directory providing quick access to official Indian government websites across Central Government ministries/agencies, all 28 States, and all 8 Union Territories.

## Coverage

| Section | Pages | Portal Cards |
| --- | ---: | ---: |
| Central Government | 1 | 25 |
| States | 28 | 303 |
| Union Territories | 8 | 38 |
| Navigation & Info (`index`, `state`, `union`, `about`) | 4 | — |
| **Total** | **41 HTML pages** | **366 cards (350 unique URLs)** |

## Features

- Centralized directory of official `.gov.in` / `.nic.in` and state government portals
- Responsive card-based layout built with Bootstrap 5.3.7
- Real-time date and time display (IST / `en-IN` locale) in the header
- Accessible markup with descriptive `alt` attributes and proper page titles
- External links open safely in a new tab with `rel="noopener noreferrer"`
- Consistent navigation bar with active state indicator and Back / section buttons in the footer

## Project Structure

```text
one-nation-one-portal-main/
├── index.html              # Landing page with quick navigation
├── central.html            # Central Government portals (25)
├── state.html              # Directory of all 28 States
├── union.html              # Directory of all 8 Union Territories
├── about.html              # Project overview, technologies, and disclaimer
├── <state>.html            # Individual portal pages for each of the 28 states
├── <ut>.html               # Individual portal pages for each of the 8 UTs
├── iconlion.jpeg           # Header emblem image
├── india-state-map.jpg     # Home page India map illustration
└── README.md
```

## Technologies Used

- **HTML5** & **CSS3**
- **Bootstrap 5.3.7** (via jsDelivr CDN, with Flexbox and responsive Grid)
- **JavaScript** (live date & time clock)

## Getting Started

No build step or dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/A-Venkatesh2/one-nation-one-portal.git
   ```
2. Open `index.html` directly in any modern web browser (or serve the folder with a static server such as VS Code Live Server).

## Disclaimer

This project is built for educational and informational purposes only. It is not affiliated with, endorsed by, or maintained by any government authority. All external links redirect to their respective official government websites.

## Created By

**Venkatesh A.** ([@A-Venkatesh2](https://github.com/A-Venkatesh2))
