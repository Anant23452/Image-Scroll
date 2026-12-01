# Scroll-Driven Image Experiment

A standalone HTML experiment using GSAP and ScrollTrigger with a local image sequence and motion-design typography.

## Code map

- [index.html](<index.html>)
- [images](<images>)

## Run locally

~~~sh
git clone https://github.com/Anant23452/Image-Scroll.git
cd Image-Scroll
python -m http.server 8000
~~~

Open http://localhost:8000. Any static HTTP server is suitable; no npm build is required. If the page loads fonts, images, or libraries from a CDN, those resources need network access.

## Scope and credits

This repository is a visual interaction study. External CDN scripts need an internet connection; the local image sequence is part of the exercise.

## Next improvement

Compress image frames, measure loading cost, and add a reduced-motion alternative.

No automated browser or accessibility test suite is included. Check the actual page before making performance or accessibility claims.
