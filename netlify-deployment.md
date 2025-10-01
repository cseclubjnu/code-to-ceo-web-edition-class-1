# 🌐 Netlify Deployment Guide

## 📌 Overview

এই গাইডে step-by-step দেখানো হয়েছে কিভাবে আপনার GitHub repository থেকে Netlify তে free তে professional website host করবেন।

---

## 🚀 Step-by-Step Process

### Prerequisites

✅ **GitHub repository তৈরি হয়ে গেছে** ([GitHub Deployment Guide](./github-deployment.md) অনুসরণ করেছেন)  
✅ **HTML files public repository তে upload করা আছে**  
✅ **Main `index.html` file আছে** (multiple projects এর ক্ষেত্রে)

---

### Step 1: Netlify Account তৈরি করা

1. **Netlify এ যান**

   - [Netlify.com](https://www.netlify.com/) এ visit করুন
   - **"Sign up"** button এ click করুন

2. **GitHub দিয়ে Sign up করুন**

   - **"Sign up with GitHub"** option choose করুন
   - GitHub credentials দিয়ে login করুন
   - Netlify কে GitHub access permission দিন

3. **Account Verification**
   - Email verification complete করুন (যদি প্রয়োজন হয়)

---

### Step 2: New Site Deploy করা

1. **Dashboard এ যান**

   - Netlify login করার পর main dashboard দেখাবে
   - **"Add new site"** > **"Import an existing project"** click করুন

2. **GitHub Connect করুন**

   - **"Deploy with GitHub"** option select করুন
   - যদি already connected না থাকে, GitHub authorization complete করুন

3. **Repository Select করুন**
   - আপনার GitHub repositories এর list দেখাবে
   - আপনার HTML projects এর repository খুঁজে select করুন
   - যদি repository দেখা না যায়, **"Configure Netlify on GitHub"** click করুন

---

### Step 3: Deploy Settings Configure করা

1. **Deploy Settings**

   - **Owner:** আপনার Netlify account
   - **Branch to deploy:** `main` (default)
   - **Build command:** খালি রাখুন (HTML-only project এর জন্য)
   - **Publish directory:** খালি রাখুন বা `/` (root directory)

2. **Advanced Settings (Optional)**

   - Environment variables এর দরকার নেই HTML projects এর জন্য
   - Functions enable করার দরকার নেই

3. **Deploy Site**
   - সব settings ঠিক থাকলে **"Deploy site"** button এ click করুন

---

### Step 4: Deployment Process Monitor করা

1. **Build Process**

   - Netlify automatically আপনার repository থেকে files download করবে
   - Build process খুবই fast হবে (HTML-only project)
   - **"Site deploy in progress"** message দেখাবে

2. **Success Confirmation**
   - Deploy successful হলে **"Your site is live"** message দেখাবে
   - Green checkmark সহ **"Published"** status দেখাবে

---

### Step 5: Site URL পাওয়া এবং Test করা

1. **Default URL**

   - Netlify automatically একটি URL generate করবে
   - Format: `https://random-name-123456.netlify.app`
   - এই URL আপনার live website এর address

2. **Site Test করুন**
   - URL এ click করে আপনার website open করুন
   - সব pages এবং links properly working কিনা check করুন
   - Different devices/browsers এ test করুন

---

### Step 6: Custom Domain Setup (Optional)

1. **Site Settings**

   - Site dashboard এ **"Site settings"** click করুন
   - **"Domain management"** section এ যান

2. **Custom Domain Add**

   - **"Add custom domain"** click করুন
   - আপনার desired domain name type করুন
   - Example: `my-html-projects.netlify.app`

3. **Domain Verification**
   - Available থাকলে domain add করতে পারবেন
   - Netlify automatically SSL certificate provide করবে

---

### Step 7: Automatic Deployment Setup

1. **Auto Deploy Enable**

   - Default এ GitHub এর সাথে auto sync enable থাকে
   - মানে GitHub এ কোন change করলে automatically Netlify তে update হবে

2. **Deploy Hooks (Advanced)**
   - Manual deployment trigger করার জন্য webhook URL পাবেন
   - এটা advanced feature, এখনের জন্য দরকار নেই

---

## ✅ Success Checklist

Deploy successful হওয়ার পর check করুন:

- [ ] Site URL working এবং accessible
- [ ] Main `index.html` page properly loading
- [ ] সব project pages (toc.html, recipe.html etc.) working
- [ ] Images এবং media files loading হচ্ছে
- [ ] Internal links এবং navigation working
- [ ] Mobile তে site responsive দেখাচ্ছে

---

## 🔗 Site URL Format

আপনার Netlify site URL এই format এ হবে:

```
https://site-name-123456.netlify.app
```

**Example:**

```
https://elegant-cupcake-a1b2c3.netlify.app
```

---

## 📊 Netlify Dashboard Features

### Site Overview

- **Deploy status:** Latest deployment এর status
- **Site URL:** Direct link to your live site
- **Last published:** কখন last update হয়েছে

### Deploy History

- সব previous deployments এর record
- কোন commit থেকে deploy হয়েছে
- Deploy time এবং status

### Site Analytics (Free Tier)

- Page views এবং visitor statistics
- Bandwidth usage
- Form submissions (if any)

---

## ❗ Common Issues এবং Solutions

### Issue 1: Site loading কিন্তু blank page দেখাচ্ছে

**Solution:**

- `index.html` file properly আছে কিনা check করুন
- File name case-sensitive, `Index.html` নয়, `index.html` হতে হবে

### Issue 2: Images loading হচ্ছে না

**Solution:**

- Image paths relative করুন (`./images/photo.jpg`)
- GitHub এ images properly upload হয়েছে কিনা check করুন

### Issue 3: Deploy failed

**Solution:**

- GitHub repository public কিনা check করুন
- Repository তে `index.html` file আছে কিনা verify করুন

### Issue 4: Links broken

**Solution:**

- Internal links relative paths use করুন (`./page.html`)
- File names exactly match করছে কিনা check করুন

---

## 🎯 Performance Tips

### Optimization

- Image files optimize করুন (size কমান)
- HTML code clean এবং valid রাখুন
- File names space ছাড়া রাখুন

### SEO Friendly

- Proper `<title>` tags use করুন
- Meta descriptions add করুন
- Semantic HTML structure maintain করুন

---

## 🔄 Updating Your Site

### Automatic Updates

1. GitHub repository তে changes করুন
2. Commit এবং push করুন
3. Netlify automatically detect করে deploy করবে
4. 2-3 মিনিটের মধ্যে changes live হবে

### Manual Deploy

- Netlify dashboard এ **"Trigger deploy"** option আছে
- Emergency update এর জন্য use করতে পারেন

---

## 🎊 Congratulations!

আপনার HTML project এখন live এবং professional hosting এ আছে! 🚀

**Share করুন:**

- Family এবং friends দের সাথে site link share করুন
- Social media তে post করুন
- Portfolio তে add করুন

---

**Happy Coding!** 🌟

---

_[← Back to Main README](./README.md) | [← GitHub Deployment Guide](./github-deployment.md)_
