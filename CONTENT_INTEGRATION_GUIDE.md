# 🔄 Content Integration Guide

## How to Copy Content from Your Reference Site

Since I cannot directly access external websites, here's how you can integrate content from www.iamtr3b.qzz.io into your Studio DSK-inspired website:

### **Step 1: Extract Content from Your Reference Site**

#### **Manual Method:**
1. **Visit** www.iamtr3b.qzz.io in your browser
2. **Copy text content** from each section:
   - Hero/Header text
   - About section
   - Services/Skills
   - Portfolio projects
   - Contact information
3. **Save images** you want to use (right-click → Save As)
4. **Note the structure** and sections you like

#### **Developer Tools Method:**
1. **Right-click** on the page → "Inspect" or "View Source"
2. **Copy HTML content** from specific sections
3. **Extract text** and image URLs
4. **Note CSS styling** you want to replicate

### **Step 2: Integration into Your Website**

#### **Hero Section (src/components/Hero.js)**
```javascript
// Replace line 141-151 with your content:
<HeroTitle>
  Your Name/Brand <span>Your Specialty</span>
</HeroTitle>

<HeroSubtitle>
  Your personal bio or company description from the reference site
</HeroSubtitle>
```

#### **About Section (src/components/About.js)**
```javascript
// Replace the about text with content from reference:
<AboutText>
  Copy the about text from www.iamtr3b.qzz.io about section
</AboutText>

// Update stats to match:
<StatNumber>X+</StatNumber> // Projects from reference
<StatNumber>X+</StatNumber> // Years experience
<StatNumber>X+</StatNumber> // Clients/followers
```

#### **Services Section (src/components/Services.js)**
```javascript
// Replace services array with skills/services from reference:
const services = [
  {
    icon: '🎨', // Choose appropriate emoji
    title: 'Service Name from Reference',
    description: 'Description from reference site',
    features: [
      'Feature 1 from reference',
      'Feature 2 from reference',
      // etc.
    ]
  },
  // Add more services based on reference
];
```

#### **Portfolio Section (src/components/Work.js)**
```javascript
// Replace projects array with actual projects:
const projects = [
  {
    title: 'Project Name from Reference',
    category: 'Category from Reference',
    description: 'Project description from reference',
    tags: ['Tech1', 'Tech2', 'Tech3'], // From reference
    gradient: '#667eea 0%, #764ba2 100%' // Keep or change
  },
  // Add all projects from reference site
];
```

#### **Contact Section (src/components/Contact.js)**
```javascript
// Replace contact details with actual info:
📧 your-actual-email@domain.com
📞 your-actual-phone
📍 your-actual-location

// Update social links to match reference site
```

### **Step 3: Add Real Images**

#### **Portfolio Images:**
```javascript
// In Work.js, replace gradient backgrounds:
<WorkImage 
  style={{
    backgroundImage: 'url("/path/to/your/project-image.jpg")',
    backgroundSize: 'cover',
    backgroundPosition: 'center'
  }}
/>
```

#### **About Image:**
```javascript
// In About.js, replace gradient with your photo:
<AboutImage 
  style={{
    backgroundImage: 'url("/path/to/your/photo.jpg")',
    backgroundSize: 'cover',
    backgroundPosition: 'center'
  }}
/>
```

### **Step 4: Match the Style/Theme**

#### **If Reference Site Has Specific Colors:**
1. **Extract color palette** from reference site
2. **Update color themes** in `src/themes/colorThemes.js`
3. **Create custom theme** matching reference

#### **If Reference Site Has Different Layout:**
1. **Note layout differences**
2. **Modify component structure** as needed
3. **Adjust CSS styling** in styled-components

### **Step 5: Quick Implementation**

#### **Copy-Paste Method:**
1. **Open both sites** side by side
2. **Copy text sections** one by one
3. **Replace placeholder content** in our components
4. **Test and adjust** styling as needed

#### **Bulk Update Method:**
1. **Create content document** with all text
2. **Batch replace** placeholder content
3. **Add images** in second pass
4. **Final styling** adjustments

## Alternative: Share Content with Me

If you can:
1. **Copy and paste** the text content from www.iamtr3b.qzz.io
2. **Share it** in your next message
3. **I'll integrate it** directly into your website files
4. **Customize** the styling to match

## Need Help?

Let me know:
- What specific content you want to copy
- What style elements you like from the reference
- Any particular sections that need special attention

I'll help you integrate everything perfectly! 🎯