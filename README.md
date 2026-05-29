# The Ink — Personal Blog

A clean, editorial-style personal blog built with pure HTML & CSS. No frameworks, no build tools — just open and go.

## 📁 Project Structure

```
my-blog/
├── index.html   → Homepage with post list
├── post.html    → Individual blog post page
├── style.css    → All styles
└── README.md    → This file
```

## 🚀 How to Use

1. Open `index.html` in any browser
2. Edit the content in `index.html` and `post.html` to make it yours
3. Change "Your Name" in the About section
4. Customize colors in `style.css` under `:root`

## ✏️ Adding a New Post

1. Duplicate `post.html`
2. Rename it (e.g. `post-2.html`)
3. Update the title, date, tag, and body content
4. Add a new card in `index.html` linking to the new file

## 🎨 Customizing Colors

In `style.css`, edit the `:root` variables:
```css
:root {
  --ink: #1a1714;       /* Main text color */
  --paper: #f5f0e8;     /* Background */
  --accent: #b5451b;    /* Highlight color */
}
```

## 🌐 Deploying

You can host this for free on:
- **GitHub Pages** (see push instructions)
- **Netlify** — drag and drop the folder
- **Vercel** — connect your GitHub repo
