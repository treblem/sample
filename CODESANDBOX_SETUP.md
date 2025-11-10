# 🎯 CodeSandbox Quick Setup - Step by Step

## 🚀 2-Minute Deployment to CodeSandbox

### **Step 1: Create Sandbox**
1. Go to [codesandbox.io](https://codesandbox.io)
2. Click "Create Sandbox"
3. Choose "React" template

### **Step 2: Copy Package.json**
**Replace the default package.json with this:**

```json
{
  "name": "studio-dsk-inspired",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1",
    "framer-motion": "^10.16.4",
    "styled-components": "^6.0.8"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

### **Step 3: Update public/index.html**
**Replace with:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta name="description" content="Studio DSK Inspired - Modern Digital Design Studio" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <title>Studio DSK Inspired</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
  </body>
</html>
```

### **Step 4: File Structure Setup**
**Delete default files and create:**

```
src/
├── App.js
├── index.js
├── styles/
│   └── GlobalStyles.js
└── components/
    ├── Header.js
    ├── Hero.js
    ├── About.js
    ├── Services.js
    ├── Work.js
    ├── Contact.js
    └── Footer.js
```

### **Step 5: Copy Main Files**
**Copy exactly from workspace:**

1. **src/index.js** - Copy content from workspace
2. **src/App.js** - Copy content from workspace
3. **src/styles/GlobalStyles.js** - Copy content from workspace

### **Step 6: Copy All Components**
**Create each component file and copy content:**
- Header.js
- Hero.js  
- About.js
- Services.js
- Work.js
- Contact.js
- Footer.js

### **Step 7: Watch It Build!**
- Dependencies will auto-install
- Site will build automatically
- Live preview appears in right panel
- Get shareable URL from address bar

## 🎉 Success!
Your website is now live and shareable!

## Quick Customization After Deployment

### **Change Company Name:**
In Hero.js, line 141:
```javascript
// Change to your business:
Your <span>Company</span> Name
```

### **Update Contact Info:**
In Contact.js, find these lines:
```javascript
hello@yourcompany.com
+1 (555) 123-4567
123 Your Street, Your City
```

### **Add Your Projects:**
In Work.js, replace the projects array with your actual work.

## 🚀 Next Steps After Live

1. **Share the URL** - CodeSandbox gives you instant shareable link
2. **Custom Domain** - Upgrade to CodeSandbox Pro for custom domain
3. **Download Code** - Export to continue development locally
4. **Deploy Elsewhere** - Use the code for Netlify, Vercel, etc.

Your Studio DSK-inspired website is live! 🎯