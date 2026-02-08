# LuxeShop - Luxury Fashion E-Commerce Platform

A sophisticated e-commerce landing page for luxury fashion and lifestyle products, built with Next.js, TypeScript, and Tailwind CSS. Designed to showcase premium clothing, style collections, and fashion items with an elegant, modern interface that reflects the sophistication of high-end retail.

## Features

✨ **Modern Design**
- Responsive and mobile-friendly interface
- Beautiful gradient backgrounds and elegant typography
- Dark mode support with `next-themes`
- Smooth animations and transitions

🛍️ **E-commerce Components**
- Hero section with call-to-action
- Featured products showcase
- Statistics section highlighting key metrics
- Newsletter subscription CTA
- Product carousel with Embla carousel

🎨 **Rich UI Components**
- Comprehensive Radix UI component library
- Pre-built form components with validation using React Hook Form
- Toast notifications with Sonner
- Modal dialogs, dropdowns, and navigation menus
- Accordion, tabs, and collapsible sections

💬 **Customer Engagement**
- Integrated chat widget for customer support
- Newsletter subscription functionality

🔍 **Developer Experience**
- TypeScript for type safety
- ESLint for code quality
- Utility-first styling with Tailwind CSS
- Component-based architecture

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) 16.0.3
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with Autoprefixer
- **Component Library**: [Radix UI](https://www.radix-ui.com/)
- **Form Handling**: [React Hook Form](https://react-hook-form.com/) with Zod validation
- **Icons**: [Lucide React](https://lucide.dev/)
- **Carousel**: [Embla Carousel](https://www.embla-carousel.com/)
- **Notifications**: [Sonner](https://sonner.emilkowal.ski/)
- **Theme Management**: [next-themes](https://github.com/pacocoursey/next-themes)
- **Package Manager**: [pnpm](https://pnpm.io/)

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (or npm/yarn)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/ecommerce-landing-page.git
cd ecommerce-landing-page
```

2. Install dependencies:
```bash
pnpm install
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Project Structure

```
├── app/                    # Next.js app directory
│   ├── layout.tsx         # Root layout with theme provider
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── components/            # React components
│   ├── ui/               # Reusable UI components (Radix UI)
│   ├── header.tsx        # Navigation header
│   ├── hero-section.tsx  # Hero banner section
│   ├── featured-products.tsx
│   ├── stats-section.tsx
│   ├── cta-section.tsx   # Call-to-action section
│   ├── chat-widget.tsx   # Customer chat widget
│   ├── footer.tsx        # Footer section
│   └── theme-provider.tsx
├── hooks/                 # Custom React hooks
│   ├── use-toast.ts      # Toast notifications hook
│   └── use-mobile.ts     # Mobile detection hook
├── lib/                   # Utility functions
│   └── utils.ts
├── public/               # Static assets
├── styles/              # Additional stylesheets
└── Configuration files (tsconfig.json, next.config.mjs, etc.)
```

## Available Scripts

- `pnpm dev` - Start the development server
- `pnpm build` - Build for production
- `pnpm start` - Start the production server
- `pnpm lint` - Run ESLint

## Customization

### Theme
The application uses Tailwind CSS for styling. Customize colors, fonts, and spacing in the Tailwind configuration.

### Components
All UI components are located in the `components/ui/` directory and are built on top of Radix UI primitives. Modify these components to match your brand guidelines.

### Content
Update the content in component files like `hero-section.tsx`, `featured-products.tsx`, and `cta-section.tsx` to match your product offerings and messaging.

## Deployment

This project is optimized for deployment on [Vercel](https://vercel.com/), the platform created by the Next.js team:

1. Push your code to a Git repository (GitHub, GitLab, or Bitbucket)
2. Import the repository on Vercel
3. Vercel will automatically detect Next.js and configure the build settings
4. Your site will be deployed with automatic preview deployments on pull requests

**Manual Deployment:**
```bash
pnpm build
pnpm start
```

## Analytics

The application includes Vercel Analytics integration for monitoring performance and user behavior. Data is automatically collected and available in your Vercel dashboard.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions or issues, please open an issue on the GitHub repository or contact the development team.

---

Built with ❤️ using Next.js and modern web technologies.
