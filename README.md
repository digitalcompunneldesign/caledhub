# CalEd Hub — California Education Hub (prototype)

A 5-page interactive website built with React (Material Design principles, lime-and-black theme).

## Run it
Open `index.html` in any modern browser. No install or build step is needed.
It needs an internet connection the first time to load React (cdnjs), Google Fonts and Material Symbols icons.
To host it, upload `index.html` to any static host (Netlify, Vercel, GitHub Pages, S3, your own server).

## Pages (hash routes)
- `#/` Home
- `#/find` Find your path (interest check → careers, study areas, schools near you)
- `#/programs` Programs and Careers
- `#/schools` All schools (grid, list, map)
- `#/faculty` Faculty hub

## Features
- Student / Faculty switch, light / dark / auto theme
- Site-wide search (press `/` or Ctrl/Cmd+K)
- Location and distance (type a California city or use device location)
- Save and compare up to 3 schools (stored in the browser)
- Interactive California map with links to Google Maps and directions
- Every program links to its official program page

## Notes
- Sample data: 24 institutions, 33 programs, 20 careers; events are made-up samples.
- Campus photos are placeholders from public GitHub projects; replace with licensed images before launch.
- Distances are straight-line. Confirm statewide counts (116 CC / 22 CSU / 10 UC) before launch.
- County boundaries: US Census Bureau via us-atlas.
