# 🐙 GitHub Deployment Guide

## 📌 Overview

এই গাইডে step-by-step দেখানো হয়েছে কিভাবে আপনার HTML project GitHub এ upload করবেন এবং public repository তৈরি করবেন।

---

## 🚀 Step-by-Step Process

### Step 1: GitHub Account Setup

1. **GitHub Account তৈরি করুন**

   - [GitHub.com](https://github.com) এ যান
   - **Sign up** বাটনে click করুন
   - Email, username এবং password দিয়ে account তৈরি করুন
   - Email verification complete করুন

2. **Profile Setup**
   - Profile picture add করুন
   - Bio section fill up করুন (optional)

---

### Step 2: Repository তৈরি করা

1. **New Repository তৈরি করুন**

   - GitHub dashboard এ **"New"** বা **"+"** icon এ click করুন
   - **"New repository"** select করুন

2. **Repository Settings**
   - **Repository name:** `html-projects-class01` (বা আপনার পছন্দের নাম)
   - **Description:** "HTML-only web development projects for CSE Club Class 01"
   - **Public** select করুন (important!)
   - **Add a README file** checkbox টি check করুন
   - **Create repository** button এ click করুন

---

### Step 3: Files Upload করা

#### Method 1: Web Interface (সহজ পদ্ধতি)

1. **Upload Files**

   - Repository page এ **"Add file"** > **"Upload files"** click করুন
   - আপনার HTML files গুলো drag & drop করুন বা **"choose your files"** click করুন

2. **File Structure রাখুন**

   ```
   your-repo/
   ├── index.html          (main landing page - if multiple projects)
   ├── toc.html           (table of contents project)
   ├── recipe.html        (recipe project)
   ├── survey.html        (survey form project)
   └── images/            (if you have images)
       ├── photo1.jpg
       └── photo2.jpg
   ```

3. **Commit Changes**
   - Page এর নিচে **"Commit changes"** section এ যান
   - Commit message লিখুন: "Add HTML projects for Class 01"
   - **"Commit changes"** button এ click করুন

#### Method 2: Git Commands (Advanced)

```bash
# Terminal/Command Prompt এ এই commands run করুন

# Repository clone করুন
git clone https://github.com/your-username/your-repo-name.git

# Project folder এ যান
cd your-repo-name

# আপনার HTML files copy করুন এই folder এ

# Files add করুন
git add .

# Commit করুন
git commit -m "Add HTML projects for Class 01"

# Push করুন
git push origin main
```

---

### Step 4: Repository Public করা এবং Verify করা

1. **Public Access Check**

   - Repository Settings > General এ যান
   - **"Danger Zone"** section এ **"Change repository visibility"** click করুন
   - **"Public"** confirm করুন

2. **Files Check করুন**
   - Repository page এ সব files properly upload হয়েছে কিনা check করুন
   - প্রতিটি HTML file এ click করে content ঠিক আছে কিনা দেখুন

---

### Step 5: GitHub Pages Enable করা (Bonus)

GitHub Pages enable করলে আপনার site directly GitHub থেকেই host হবে:

1. **Settings এ যান**

   - Repository page এ **"Settings"** tab এ click করুন

2. **Pages Section**

   - Left sidebar এ **"Pages"** click করুন
   - **Source** হিসেবে **"Deploy from a branch"** select করুন
   - **Branch** হিসেবে **"main"** select করুন
   - **Save** button এ click করুন

3. **Site URL পাওয়া**
   - কয়েক মিনিট পর page refresh করুন
   - আপনার site URL দেখাবে: `https://your-username.github.io/your-repo-name`

---

## ✅ Success Checklist

নিম্নলিখিত বিষয়গুলো নিশ্চিত করুন:

- [ ] Repository public এবং accessible
- [ ] সব HTML files properly uploaded
- [ ] Main `index.html` file আছে (multiple projects এর ক্ষেত্রে)
- [ ] Files এর নাম correct এবং কোন space নেই
- [ ] Repository URL টি working

---

## 🔗 Repository URL Format

আপনার repository URL এই format এ হবে:

```
https://github.com/your-username/your-repo-name
```

**Example:**

```
https://github.com/john123/html-projects-class01
```

---

## ❗ Common Issues এবং Solutions

### Issue 1: Files Upload হচ্ছে না

**Solution:** Browser cache clear করুন এবং internet connection check করুন।

### Issue 2: Repository private হয়ে আছে

**Solution:** Settings > General > Danger Zone > Change visibility > Public

### Issue 3: HTML files browser এ properly display হচ্ছে না

**Solution:** File extension `.html` properly আছে কিনা check করুন।

---

## 🎯 Next Step

GitHub upload complete হলে পরবর্তী step হলো **[Netlify Deployment](./netlify-deployment.md)** - যেখানে আপনার site professional hosting পাবে।

---

**Happy Coding!** 🚀

---

_[← Back to Main README](./README.md)_
