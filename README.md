# Personal Portfolio Website

A modern, responsive personal portfolio website built with **HTML, CSS, and JavaScript**. The website introduces the developer, highlights skills and services, showcases selected projects, and provides a way for visitors to get in touch.

## Preview

![Desktop View](image/portfolio-preview.png)

## Features

- Clean, modern portfolio layout
- Fixed full-page background image while the content scrolls
- Smooth page-load and scroll animations
- Responsive design for desktop, tablet, and mobile screens
- Mobile navigation menu
- About section with Skills, Experience, and Education tabs
- Services section
- Selected work / project showcase
- Contact section
- JavaScript interactions for navigation and tabs
- Contact form that prepares an email using the visitor's default email application

## Built With

- **HTML5** — website structure
- **CSS3** — styling, animations, layout, and responsive design
- **JavaScript (Vanilla JS)** — menu, tabs, and form interactions

## Project Structure

```text
portfolio/
│
├── index.html
├── style.css
├── script.js
├── images/
│   ├── user.png
│   ├── work-1.png
│   ├── work-2.png
│   ├── work-3.png
│   ├── work-4.png
│   └── my-cv.pdf
└── screenshots/
    ├── desktop.png
    ├── tablet.png
    ├── mobile.png
    ├── about.png
    ├── services.png
    ├── portfolio.png
    └── contact.png
```

> Keep your actual file names in the `images` and `screenshots` folders, and update the paths in `index.html` and this README if they are different.

## Getting Started

You do not need to install any packages or frameworks to run this project.

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Make sure `index.html`, `style.css`, and `script.js` are in the correct locations.
4. Open `index.html` in your browser.

For a smoother development experience, you can use the **Live Server** extension in Visual Studio Code:

1. Install the Live Server extension.
2. Right-click `index.html`.
3. Select **Open with Live Server**.

## Customization

You can personalize the portfolio by editing:

- **Personal details:** Update your name, introduction, skills, education, and experience in `index.html`.
- **Projects:** Replace the sample project titles, descriptions, images, and links with your own work.
- **Profile and project images:** Add your images to the `images/` folder and update their file paths in `index.html`.
- **Colors and layout:** Edit the styles in `style.css`.
- **Contact email:** Update the email address used in `script.js` so contact messages open in your preferred email application.

## Contact Form Note

The contact form uses a `mailto:` link. When a visitor submits the form, their default email application opens with the message details prepared. This does **not** send messages directly from the website. To receive submissions without opening an email application, connect the form to a backend or a form-handling service.

## Deployment

You can deploy this static website using services such as:

- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [GitHub Pages](https://pages.github.com/)

For Vercel or Netlify, import your GitHub repository and deploy it as a static site. No build command is required for a plain HTML, CSS, and JavaScript project.

## Author

**Yasin Mithani**  
Frontend Developer

- GitHub: [yasin7458](https://github.com/yasin7458)
- LinkedIn: [Yasin Mithani](https://www.linkedin.com/in/yashin-mithani-7421093ab/)

---

If you found this project useful, feel free to explore the code and share your feedback.