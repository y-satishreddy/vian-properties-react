# VIAN Properties â€” Real Estate React Website

Corporate real estate platform for **VIAN Properties**, featuring completed, ongoing, and future projects, interactive Google Maps integration, SEO route metadata, and inquiry forms built with **React 19**, **Vite 7**, and **Tailwind CSS v4**.


**Live Demo:** https://y-satishreddy.github.io/vian-properties-react/

## Screenshots

| Desktop Hero | Desktop Overview | Mobile View |
| --- | --- | --- |
| ![Desktop Hero](screenshots/desktop-hero.png) | ![Desktop Overview](screenshots/desktop-overview.png) | ![Mobile View](screenshots/mobile-view.png) |

## Routes & Pages

- `/` â€” Home (`Home.jsx`): Hero banner, featured phases (`PhaseOne`, `PhaseTwo`, `VianCentral`)
- `/about` â€” About Us (`AboutUs.jsx`): Vision, mission, values, leadership
- `/completed-projects`, `/ongoing-projects`, `/future-projects` â€” Portfolio listings
- `/contact-us` â€” Contact Us (`ContactUs.jsx`): Enquiry form and Google Maps embed (`@react-google-maps/api`)
- `/terms`, `/privacy` â€” Terms of Use & Privacy Policy

## Tech Stack

- **Core:** React `19.1.1`, React Router DOM `7.8.2`, Vite `7.1.2`
- **Styling & UI:** Tailwind CSS `4.1.13` (`@tailwindcss/vite`), Swiper `11.2.10`, React Icons, `@react-google-maps/api`

## Project Structure & Versions

- Root (`main`) â€” Finalized latest version from `Github/VIAN-FILES-ORGANISED` (`2025-09-05`)
- `versions/` â€” Archived earlier versions:
  - `VIANProperties/` (`2025-09-04`)
  - `VIANLatestDevelopmentNew/` (`2025-09-03`)
  - `VIAN-Development-V1/` (`2025-08-29`)

## Local Setup

```bash
npm install
npm run dev
npm run build
npm run preview
```
