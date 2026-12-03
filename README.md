# Siya.dev | Personal Portfolio Website

A responsive, single-page personal portfolio built with plain **HTML and CSS**. It introduces me, shows my skills and projects, tracks my learning progress, and gives visitors a way to get in touch.


## Features

- **Sticky navigation bar** with smooth scrolling to each section
- **Hero section** with an animated, colour-changing title and a floating profile photo
- **About Me** section with my story and quick facts
- **Skills** section with animated progress bars and a summary table
- **Projects** section with hover-effect cards linking to GitHub
- **Certifications & Progress** section for learning milestones
- **Learning Roadmap** showing a 6-step plan for my growth
- **Contact section** with email, GitHub link, and a `mailto:` contact form
- **Fully responsive** layout for desktop, tablet, and mobile
- **Accessibility:** respects `prefers-reduced-motion` and includes alt text for images

## Built With

- HTML5
- CSS3 (Grid, Flexbox, CSS variables, keyframe animations, media queries)
- Hosted on Netlify

## Project Structure

```
.
├── lab3.html      # Main portfolio page (HTML + embedded CSS)
├── profile.jpg    # Profile photo (add your own)
└── README.md      # Project documentation
```

> **Note:** The page expects an image named `profile.jpg` in the same folder as the HTML file. If it is missing, the profile photo will not display.

## Getting Started

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/siyapandey2402/<your-repo-name>.git
   ```
2. Open the project folder.
3. Add your photo as `profile.jpg` in the same folder.
4. Open `lab3.html` in any web browser (consider renaming it to `index.html` so hosting platforms load it automatically).

### Deploy

**GitHub Pages:** go to *Settings → Pages*, choose the main branch, and save. Make sure the main file is named `index.html`.

## Customisation

- **Colours:** edit the CSS variables at the top of the `<style>` block (`--dark`, `--green`, `--mint`, etc.)
- **Skill levels:** change the `--level` value on each `.progress-fill` element (e.g. `style="--level:80%"`)
- **Projects:** duplicate a `.project-card` block and update the title, description, tag, and GitHub link
- **Contact details:** update the email address in the contact section and form `action`

## Sections Overview

| Section | Purpose |
|---------|---------|
| Home | Introduction and call-to-action buttons |
| About | Story, course, city, interests, and goals |
| Skills | HTML, CSS, C, Python, Git/GitHub, Data Analysis |
| Projects | Portfolio website and Quiz Game |
| Progress | Courses and certifications in progress |
| Roadmap | Path from programming basics to AI and Data Science |
| Contact | Email, GitHub, and message form |

## Roadmap

- [ ] Add JavaScript for interactivity
- [ ] Add live demo links for each project
- [ ] Upload completed certifications
- [ ] Replace the `mailto:` form with a Netlify Forms or Formspree backend
- [ ] Add more projects as I learn

## Known Notes

- The "Powered by Netlify" badge at the bottom of the page has no CSS styling in the file yet (`.netlify-badge`), so it appears as plain text. Add styles for it or remove the badge if you prefer.
- The contact form uses `mailto:`, which opens the visitor's email app rather than sending directly from the page.

## Contact

- **Email:** 2601201001@krmu.edu.in
- **GitHub:** [@siyapandey2402](https://github.com/siyapandey2402)
- **Location:** Faridabad, India

## License

This project is open for learning and inspiration. Feel free to use it as a reference, but please give credit and add your own personal touch.

---

Made with ❤️ by Siya
