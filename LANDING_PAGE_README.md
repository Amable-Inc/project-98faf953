# Landing Page

## Overview
A modern, responsive landing page built with Next.js 14, TypeScript, Tailwind CSS, and shadcn/ui components.

## Features

### 🎨 Design
- **Modern gradient backgrounds** with smooth color transitions
- **Responsive layout** that works on all devices
- **Dark mode support** with automatic theme switching
- **Smooth animations** and hover effects
- **Glass morphism** effects on navigation

### 📱 Sections Included

1. **Navigation Bar**
   - Sticky navigation with backdrop blur
   - Logo with icon
   - Navigation links (Features, Pricing, Testimonials)
   - Sign In and Get Started buttons

2. **Hero Section**
   - Eye-catching headline with gradient text
   - Subheading and call-to-action buttons
   - Badge showing "early access" status
   - Trust indicators (No credit card required, etc.)

3. **Features Section**
   - 6 feature cards with icons
   - Hover effects on cards
   - Icons from lucide-react
   - Grid layout (responsive: 1/2/3 columns)

4. **Benefits Section**
   - Two-column layout with image placeholder
   - Check-marked bullet points
   - Animated gradient background effect

5. **Testimonials Section**
   - 3 customer testimonials
   - Star ratings
   - Avatar placeholders
   - Responsive grid layout

6. **Call-to-Action (CTA) Section**
   - Gradient background card
   - Prominent action buttons
   - Centered layout

7. **Footer**
   - 4-column layout
   - Links to various sections
   - Copyright information
   - Social links placeholder

## Components Used

### shadcn/ui Components
- `Button` - Multiple variants (default, outline, secondary)
- `Card` - For feature boxes, testimonials, and sections

### Icons (lucide-react)
- `Zap` - Lightning/speed icon
- `Shield` - Security icon
- `Users` - Team/collaboration icon
- `CheckCircle2` - Checkmark icon
- `Star` - Rating icon
- `ArrowRight` - Navigation arrow

## Customization

### Colors
The page uses a blue-to-purple gradient theme. To customize:
- Primary: `from-blue-600 to-purple-600`
- Backgrounds: Slate color palette
- Update in `page.tsx` by searching for color classes

### Content
Edit the following arrays in `page.tsx`:
- `features` - Feature cards content
- `benefits` - Benefits list items
- `testimonials` - Customer quotes

### Brand
1. Replace "YourBrand" with your company name
2. Update the Zap icon with your logo
3. Customize footer links

## Running the Project

```bash
# Development mode
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Visit [http://localhost:3000](http://localhost:3000) to see the landing page.

## Tech Stack

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe code
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Re-usable components
- **lucide-react** - Icon library

## Performance Features

- ✅ Server-side rendering (SSR)
- ✅ Optimized images and assets
- ✅ Minimal JavaScript
- ✅ Fast page loads with Next.js
- ✅ SEO-friendly structure

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This template is free to use for your projects.
