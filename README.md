# Studio DSK Inspired Website

A modern, minimalist React website inspired by Studio DSK's design aesthetic. Features smooth animations, clean typography, and a sophisticated layout.

## Features

- ✨ Modern, minimalist design
- 🎨 Smooth animations with Framer Motion
- 📱 Fully responsive layout
- 🚀 Fast performance
- 🎯 Clean, accessible code
- 💫 Interactive portfolio showcase
- 📧 Contact form with validation

## Technologies Used

- **React 18** - Modern React with hooks
- **Styled Components** - CSS-in-JS styling
- **Framer Motion** - Smooth animations and transitions
- **Inter Font** - Clean, modern typography

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository or download the files
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) to view the website

### Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## Project Structure

```
src/
├── components/
│   ├── Header.js          # Navigation header with smooth scroll
│   ├── Hero.js           # Landing section with animated elements
│   ├── About.js          # About section with stats
│   ├── Services.js       # Services showcase with cards
│   ├── Work.js           # Portfolio with filtering
│   ├── Contact.js        # Contact form and information
│   └── Footer.js         # Footer with links and social media
├── styles/
│   └── GlobalStyles.js   # Global CSS styles
├── App.js               # Main app component
└── index.js            # App entry point
```

## Customization

### Colors
The website uses a modern color palette. You can customize the main colors by updating the gradients in the styled components:
- Primary gradient: `#667eea` to `#764ba2`
- Background colors: `#f8f9fa`, `#e9ecef`
- Text colors: `#000`, `#666`, `#aaa`

### Content
Update the content in each component file:
- **Hero.js** - Main heading and description
- **About.js** - Company information and stats
- **Services.js** - Service offerings
- **Work.js** - Portfolio projects
- **Contact.js** - Contact information

### Animations
Animations are powered by Framer Motion. You can adjust timing and effects in each component's motion properties.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.