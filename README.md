# FlowAI – AI Productivity Landing Page

A modern, dark-themed landing page for an AI productivity SaaS tool. Built with HTML, Tailwind CSS, and vanilla JavaScript.

## Features

- **Dark futuristic design** with gradient accents (indigo/cyan/violet)
- **Fully responsive** – works on all devices
- **Single-page layout** with smooth scrolling navigation
- **9 sections**: Hero, Features, How It Works, Pricing, Testimonials, FAQ, CTA, Footer
- **Modern typography** using Inter font from Google Fonts
- **CSS-only animations** for hover effects
- **No external dependencies** except Tailwind CDN

## File Structure

```
ai-saas-landing/
├── index.html          # Main page with all sections
├── styles/
│   └── custom.css     # Custom animations and overrides
└── README.md          # This file
```

## Sections Included

1. **Navigation** – Fixed header with logo, links, and CTA
2. **Hero** – Bold headline, subtext, dual CTAs, visual mockup
3. **Features** – 3 feature cards with icons
4. **How It Works** – 3-step process
5. **Pricing** – 2 tiers (Free + Pro with "Most Popular" badge)
6. **Testimonials** – 3 user quotes with avatars
7. **FAQ** – 4 accordion-style questions
8. **CTA Section** – Final conversion push
9. **Footer** – Links and copyright

## Deployment

### Option 1: Vercel (Recommended)

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel` in this folder
3. Follow prompts to deploy

### Option 2: Netlify Drop

1. Zip this folder
2. Go to [netlify.com/drop](https://netlify.com/drop)
3. Drag and drop the zip file

### Option 3: GitHub Pages

1. Push to a GitHub repository
2. Go to Settings → Pages
3. Select source branch
4. Your site will be live at `username.github.io/repo-name`

## Customization Guide

### Change Colors

Edit the gradient classes in `index.html`:
- Default: `from-indigo-500 to-cyan-400`
- Options: Try `from-purple-500 to-pink-400` or `from-blue-500 to-teal-400`

### Add Contact Form

Replace the contact section or add a Formspree form:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <input type="email" name="email" placeholder="Your email" required>
    <textarea name="message" placeholder="Your message" required></textarea>
    <button type="submit">Send</button>
</form>
```

### Update Content

- **Logo**: Change "A" in the nav to your logo
- **Headline**: Edit the `<h1>` in the Hero section
- **Testimonials**: Replace names and quotes
- **Pricing**: Update prices in the Pricing section
- **FAQ**: Add/remove questions as needed

## Tech Stack

- **HTML5** semantic markup
- **Tailwind CSS** (CDN) – utility-first styling
- **Google Fonts** – Inter font family
- **Custom CSS** – animations and fine-tuning

## Browser Support

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Credits

Built for website flipping. Ready to deploy and sell on Flippa or direct to clients.

## License

This template is sold with full commercial rights. The buyer can modify, rebrand, and resell.
