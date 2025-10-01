# 🌐 Web Development Projects (HTML Only)

## 📌 Overview

This project set contains multiple small HTML-only projects.  
The purpose is to practice **pure HTML (no CSS, no JavaScript)** while building useful and interactive web pages.

Each project should be kept in a **separate HTML file**, clearly named.  
Example:

- `toc.html` for Interactive Table of Contents
- `story.html` for Story/Poem Presentation
- `recipe.html` for Recipe Page

---

## ✅ Project Options

### 1. Interactive Table of Contents

- Create a structured **table of contents** at the top.
- Each section should be **clickable** to jump within the same page.
- Sections must have **unique headings**.

---

### 2. Story or Poem Presentation

- Add a **title** for the story or poem.
- Use proper **paragraphs** and formatting.
- Maintain readability and natural flow.

---

### 3. Recipe Page

- Add a **main title** (name of the recipe).
- Include an **ingredients list**.
- Add **step-by-step instructions** in order.

---

### 4. Survey / Feedback Form

- Create a **form** to collect user feedback.
- Must include:
  - Text input
  - Radio buttons
  - Checkboxes
  - Textarea
- Add a **submit button**.

---

### 5. Collapsible Sections

- Add sections that can **expand/collapse** when clicked.
- Useful for **FAQ** or **Table of Contents** type content.

---

### 6. Photo Gallery

- Display **thumbnail images**.
- Clicking on a thumbnail should open the **full image**.
- Ensure multiple images are included.

---

### 7. Embedded Media

- Embed a **YouTube video**.
- Optionally add an **audio player**.
- Media should be visible and playable inside the page.

---

## 🎨 General Requirements

- **HTML only** (no CSS or JavaScript).
- Use **headings, paragraphs, lists, forms, tables, links, images, and media tags** properly.
- Every HTML file should have:
  - `<head>` with a meaningful `<title>`
  - `<body>` with structured content
- Add **HTML comments** (`<!-- -->`) in code for clarity.
- Keep formatting **clean and readable**.

### 📋 Main Index File (For Multiple Projects)

If you choose to create **multiple projects**, you must include a main `index.html` file that contains:

- **Page title** describing your project collection
- **Navigation links** to each individual project
- **Brief description** of what each project contains
- Example structure:
  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <title>My Web Development Projects</title>
    </head>
    <body>
      <h1>Web Development Project Collection</h1>
      <h2>Available Projects:</h2>
      <ul>
        <li><a href="toc.html">Interactive Table of Contents</a></li>
        <li><a href="recipe.html">Recipe Page</a></li>
        <li><a href="survey.html">Survey Form</a></li>
      </ul>
    </body>
  </html>
  ```

---

## 🚀 Deployment Instructions

### 📚 Detailed Deployment Guides

For complete step-by-step instructions, follow these detailed guides:

- **[🐙 GitHub Deployment Guide](./github-deployment.md)** - Complete tutorial for uploading your project to GitHub
- **[🌐 Netlify Deployment Guide](./netlify-deployment.md)** - Professional hosting setup with Netlify

### Quick Overview

### Step 1: Development

- Write clean HTML code.
- Keep each project in a separate `.html` file.
- Test each file locally by opening it in a browser.
- **If you choose multiple projects**, create a main `index.html` file that serves as a landing page with links to all your individual projects.

### Step 2: GitHub Upload

1. Create a **new public repository** on GitHub.
2. Upload all HTML files.
3. **Important:** If you have multiple projects, make sure your main `index.html` file is included as GitHub and hosting platforms look for this file as the entry point.
4. Make sure the repo is accessible to anyone with the link.

### Step 3: Hosting on Netlify

1. Go to [Netlify](https://www.netlify.com/).
2. Log in and connect your GitHub repository.
3. Deploy the repository.
4. Copy the **live Netlify link**.

---

## 📤 Final Submission

You must submit:

1. **GitHub Repository Link** (public)
2. **Netlify Live Site Link**

---

## 🌟 Bonus (Optional Improvements)

- Add a **favicon** to your site.
- Use different **heading levels** for better structure.
- Include a simple **table** for extra content (like ingredients or schedule).
- Write multiple HTML pages and interlink them.

---

✍️ **Note:** The main goal is to practice **semantic, structured, and standards-compliant HTML** with no styling or scripting.
