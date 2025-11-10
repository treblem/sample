# 🎨 Customization Guide - Studio DSK Inspired Website

## Quick Customization Options

### 1. **Color Schemes**
Choose from these pre-made color themes:

#### **Option A: Original (Current)**
- Primary Gradient: `#667eea → #764ba2` (Blue to Purple)
- Background: `#f8f9fa` (Light Gray)
- Text: `#000` / `#666`

#### **Option B: Sunset Theme**
- Primary Gradient: `#ff6b6b → #ffa726` (Red to Orange)
- Background: `#fff8f0` (Warm White)
- Text: `#2c3e50` / `#7f8c8d`

#### **Option C: Ocean Theme**
- Primary Gradient: `#36d1dc → #5b86e5` (Cyan to Blue)
- Background: `#f0fdff` (Ice Blue)
- Text: `#1a2238` / `#6c7b7f`

#### **Option D: Forest Theme**
- Primary Gradient: `#56ab2f → #a8e6cf` (Green to Mint)
- Background: `#f8fffe` (Mint White)
- Text: `#2d5016` / `#5a6c57`

### 2. **Typography Options**

#### **Current: Inter** (Professional, Clean)
```css
font-family: 'Inter', sans-serif;
```

#### **Option B: Poppins** (Modern, Friendly)
```css
font-family: 'Poppins', sans-serif;
```

#### **Option C: Playfair Display + Inter** (Elegant, Editorial)
```css
/* Headers */ font-family: 'Playfair Display', serif;
/* Body */ font-family: 'Inter', sans-serif;
```

### 3. **Hero Section Content**

#### **Current:**
- Title: "Digital Design Studio"
- Subtitle: "We craft beautiful digital experiences..."

#### **Business Types:**
- **Tech Startup:** "Innovation Meets Design" / "Building the future, one pixel at a time"
- **Creative Agency:** "Where Creativity Lives" / "Transforming brands through bold design"
- **Freelancer:** "Design That Speaks" / "Your vision, my expertise, extraordinary results"
- **E-commerce:** "Commerce Redefined" / "Beautiful stores that sell themselves"

### 4. **Animation Styles**

#### **Current: Subtle & Professional**
- Smooth fade-ins
- Gentle hover effects
- Floating background elements

#### **Option B: Bold & Dynamic**
- Faster animations
- Stronger hover effects
- More pronounced movements

#### **Option C: Minimal & Clean**
- Very subtle animations
- Focus on typography
- Less visual effects

### 5. **Layout Variations**

#### **Hero Section:**
- **Current:** Centered text with floating elements
- **Option B:** Split screen with text left, visual right
- **Option C:** Full-width background video with overlay text

#### **Services Section:**
- **Current:** 3-column grid with cards
- **Option B:** Horizontal scroll carousel
- **Option C:** List format with large icons

### 6. **Contact Information**
Update these in `src/components/Contact.js` and `src/components/Footer.js`:

```javascript
// Replace with your information
email: "your@email.com"
phone: "+1 (555) YOUR-NUMBER"
address: "Your Address"
company: "Your Company Name"
```

### 7. **Portfolio Projects**
Customize `src/components/Work.js` with your actual projects:

```javascript
{
  title: "Your Project Name",
  category: "your category",
  description: "Your project description",
  tags: ['Tech1', 'Tech2', 'Tech3'],
  gradient: "your gradient colors"
}
```

## Quick Theme Implementation

### To change color theme:
1. Update gradients in styled components
2. Change background colors
3. Adjust text colors for contrast

### To change fonts:
1. Update Google Fonts link in `public/index.html`
2. Change font-family in `src/styles/GlobalStyles.js`

### To change content:
1. Hero: Edit `src/components/Hero.js`
2. About: Edit `src/components/About.js`
3. Services: Edit `src/components/Services.js`
4. Contact: Edit `src/components/Contact.js`