# Q Earnings RevealJS Presentation

This repository contains an interactive quarterly earnings presentation
for a major financial institution, built with [RevealJS](https://revealjs.com/).

## Features

- Hosted on **GitHub Pages** (static HTML)
- At least one slide written in **Markdown**
- Animated bullet points using RevealJS **fragments**
- **Code samples** with syntax highlighting (Python example)
- **Mathematical equations** for financial formulas (NPV, EPS)
- **Speaker notes** for presenter guidance
- Author contact: **23f3002760@ds.study.iitm.ac.in**

## How to Run Locally

1. Clone or download this repository.
2. Open `index.html` directly in your browser **or** use a simple HTTP server:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000/index.html` in your browser.

## Deploying to GitHub Pages

1. Create a public GitHub repository, for example:

   ```text
   earnings-revealjs
   ```

2. Push this project to that repository.

3. In **Repository Settings → Pages**:
   - Source: `Deploy from a branch`
   - Branch: `main` (or `master`) / root

4. Your presentation will be available at:

   ```text
   https://&lt;your-github-username&gt;.github.io/&lt;your-repo-name&gt;/
   ```

   Example:

   ```text
   https://your-username.github.io/earnings-revealjs/
   ```

5. To refresh cached content, add a query parameter:

   ```text
   ?v=1  ?v=2  ?v=3
   ```

   Example:

   ```text
   https://your-username.github.io/earnings-revealjs/?v=2
   ```

## Presenter Notes

Use the **RevealJS Speaker View** (press `s`) during the presentation to
see your notes and upcoming slides.
