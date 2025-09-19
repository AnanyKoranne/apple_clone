# iPhone 15 Pro Website Clone

A modern, interactive clone of Apple's iPhone 15 Pro website featuring 3D models, smooth animations, and responsive design. Built with React, Three.js, and GSAP for an immersive user experience.

![iPhone 15 Pro Website](public/assets/images/hero.jpeg)

## ✨ Features

- **Interactive 3D Models**: Explore iPhone 15 Pro models in different colors and sizes
- **Smooth Animations**: GSAP-powered animations for seamless user interactions
- **Responsive Design**: Optimized for all screen sizes with Tailwind CSS
- **Video Integration**: Dynamic video content with responsive source switching
- **Color Variants**: Multiple iPhone color options with real-time preview
- **Size Selection**: Switch between different iPhone sizes
- **Modern UI**: Clean, Apple-inspired design language

## 🛠️ Tech Stack

- **Frontend Framework**: React 18
- **3D Graphics**: Three.js with React Three Fiber
- **Animations**: GSAP (GreenSock Animation Platform)
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **Error Tracking**: Sentry
- **Development**: ESLint for code quality

## 📦 Dependencies

### Core Dependencies

- `react` & `react-dom` - React framework
- `three` - 3D graphics library
- `@react-three/fiber` - React renderer for Three.js
- `@react-three/drei` - Useful helpers for React Three Fiber
- `gsap` & `@gsap/react` - Animation library
- `@sentry/react` - Error tracking and performance monitoring

### Development Dependencies

- `vite` - Fast build tool
- `tailwindcss` - Utility-first CSS framework
- `eslint` - Code linting
- `autoprefixer` & `postcss` - CSS processing

## 🚀 Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/AnanyKoranne/apple_clone.git
   cd iphone-main
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to view the application

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint for code quality check

## 📁 Project Structure

```
src/
├── components/           # React components
│   ├── Hero.jsx         # Hero section with video
│   ├── Highlights.jsx   # Product highlights
│   ├── Model.jsx        # 3D model showcase
│   ├── ModelView.jsx    # 3D model viewer component
│   ├── Features.jsx     # Feature highlights
│   ├── HowItWorks.jsx   # How it works section
│   ├── VideoCarousel.jsx # Video carousel component
│   ├── Navbar.jsx       # Navigation bar
│   ├── Footer.jsx       # Footer component
│   ├── IPhone.jsx       # iPhone 3D model
│   ├── Lights.jsx       # 3D scene lighting
│   └── Loader.jsx       # Loading component
├── constants/           # App constants and data
│   └── index.js        # Models, sizes, and other constants
├── utils/              # Utility functions
│   ├── index.js        # General utilities
│   └── animations.js   # GSAP animation helpers
├── App.jsx             # Main app component
├── main.jsx            # App entry point
└── index.css           # Global styles

public/
├── assets/
│   ├── images/         # Static images
│   ├── videos/         # Video files
│   └── models/         # 3D model files (.glb)
└── vite.svg            # Vite logo
```

## 🎯 Key Components

### Hero Section

- Responsive video background
- Smooth fade-in animations
- Call-to-action buttons

### 3D Model Viewer

- Interactive iPhone models
- Color and size selection
- Smooth transitions between variants
- Touch/mouse controls for rotation

### Video Carousel

- Multiple highlight videos
- Responsive design
- Smooth navigation

### Features Section

- Product feature highlights
- Animated content reveals

## 🎨 Customization

### Adding New iPhone Colors

1. Add color data to `src/constants/index.js`
2. Include corresponding images in `public/assets/images/`
3. Update the models array with new color values

### Modifying Animations

- Animation configurations are in `src/utils/animations.js`
- GSAP timelines can be adjusted for different effects
- Component-specific animations are in individual component files

### Styling Changes

- Global styles: `src/index.css`
- Component styles: Tailwind classes in component files
- Custom CSS: Add to `src/index.css` or component-specific files

## 🌐 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

_Note: 3D features require WebGL support_

## 📱 Responsive Design

The application is fully responsive and optimized for:

- Desktop (1024px+)
- Tablet (768px - 1024px)
- Mobile (320px - 768px)

## 🔧 Performance Optimizations

- Lazy loading of 3D models
- Optimized video formats
- Efficient GSAP animations
- Tailwind CSS purging for smaller bundle size
- Vite's fast build process

## 🐛 Troubleshooting

### Common Issues

1. **3D models not loading**

   - Check if WebGL is enabled in your browser
   - Ensure `.glb` files are in the correct directory

2. **Videos not playing**

   - Check video file formats and paths
   - Ensure autoplay policies are respected

3. **Animations not working**
   - Verify GSAP imports
   - Check for JavaScript errors in console

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is for educational purposes. Apple, iPhone, and related trademarks are property of Apple Inc.

## 🙏 Acknowledgments

- Apple Inc. for the original design inspiration
- Three.js community for 3D graphics capabilities
- GSAP for powerful animation tools
- React Three Fiber for seamless React integration

---

**Note**: This is a clone/recreation project for educational purposes and is not affiliated with Apple Inc.
