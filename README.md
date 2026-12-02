# Quest Expeditions

Quest Expeditions is a responsive landing page for whitewater rafting on Tennessee’s Ocoee River. It introduces the outfitter, helps visitors compare rafting trips, and presents options for families, groups, first-time rafters, and thrill-seekers.

## Key features

- Interactive homepage banner with an Ocoee River photo and a water ripple effect that responds to pointer movement.
- Rafting trip cards and a carousel for exploring Middle Ocoee, full-river, and Upper Ocoee options.
- Sections covering guide experience, safety, local knowledge, and customer reviews.
- Trip planning and contact links, with layouts for desktop and mobile.
- Scroll animations with reduced-motion handling in several sections.

## Technologies

| Technology | Role |
| --- | --- |
| HTML5, CSS3, and JavaScript | Page content, styling, and browser interactions |
| Bootstrap and jQuery | Layout and browser utilities |
| WebGL | Banner water ripple effect |
| Swiper | Trip carousel |
| GSAP and ScrollTrigger | Scroll-linked animation |
| AOS, Animate.css, and Font Awesome | Animation utilities and icons |

## Project structure

```text
Quest/
├── index.html              # Landing page, including the banner and trip sections
├── css/
│   ├── custom.css          # Site styles
│   ├── responsive.css      # Responsive layout overrides
│   └── ...                 # Library styles
├── js/
│   ├── custom.js           # Banner ripple, carousel, and scroll interactions
│   └── ...                 # Browser libraries
├── images/
│   ├── bnr_img.jpg         # Banner photograph
│   ├── bnr_water_mask.png  # Mask that limits ripples to the water
│   └── ...                 # Other site imagery
└── fonts/                  # Bundled fonts
```

## Installation and setup

Install Git and Python 3, and sign in to GitHub with an account that has access to the repository.

```sh
git clone https://github.com/hih7developer/Quest.git
cd Quest
```

The site is served directly from its HTML, CSS, and JavaScript files. Some animation libraries load from a CDN and require internet access.

## Run locally

From the Quest directory, run the following command.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py` in place of `python` if needed. Open [http://localhost:8000](http://localhost:8000) in a WebGL-capable browser. Move your pointer across the water in the banner to try the ripple effect. Stop the server with Ctrl+C.

## Banner screenshot

Desktop capture from the Quest source running locally.

![Quest Expeditions homepage banner with rafters on the Ocoee River](docs/homepage-banner.jpg)

## Live demo

Open the deployment and look for the banner at the top of the homepage. The deployment currently requires Vercel sign-in. [Quest Expeditions on Vercel](https://quest-hih12.vercel.app/)

## Developers and contributions

Quest is maintained in the [hih7developer/Quest repository](https://github.com/hih7developer/Quest). Create a branch from `main`, preview your changes locally, and submit a pull request with a short summary and verification steps. For banner changes, check desktop and mobile layouts, exercise the water ripple effect, and include an updated screenshot.
