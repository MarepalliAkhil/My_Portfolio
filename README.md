# Akhil Marepalli: portfolio

A cinematic, single-page portfolio. Headlights reveal me beside a black classic car; on scroll I turn my back and face a wall of screens, each one a tab into skills, education, projects, certificates and contact.

**Live:** https://marepalliakhil.github.io/My_Portfolio/

## What's inside

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: HTML, CSS and JavaScript |
| `images/` | Photos, lighting maps, favicon and link preview |
| `film.mp4` | The 16-second film behind the "Watch film" button |

Built with plain HTML, CSS and JavaScript, plus [Three.js](https://threejs.org) r128 for the 3D figure. There is no build step.

## Run it locally

Images load into WebGL, so open it through a small web server rather than by double-clicking the file:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Change links or details

Open `index.html` and search for `EDIT YOUR LINKS AND DETAILS HERE`. Certificates, projects, skills and the education timeline are lists right below it. Email, phone and social links are in the Contact section.
