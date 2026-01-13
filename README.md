# Digital for Planet Website

A Jekyll-based website showcasing UNDP's Digital for Planet initiative and Digital Public Goods for climate action.

## Getting Started

### Prerequisites

- Ruby (version 2.7 or higher)
- Bundler gem

### Installation

1. Install dependencies (gems will be installed locally in `vendor/bundle`):
```bash
bundle install --path vendor/bundle
```

   If you encounter "command not found: jekyll" errors, ensure gems are installed locally:
```bash
bundle config --local path vendor/bundle
bundle install
```

2. Build and serve the site:
```bash
bundle exec jekyll serve
```

3. Open your browser and navigate to `http://localhost:4000`

**Note:** The `vendor/bundle` directory is gitignored and contains locally installed gems. This ensures bundler can properly find and execute jekyll and other dependencies.

## Development

The site uses Jekyll 4.3 with the Minima theme as a base. Custom styling is in `assets/css/main.css`.

### Project Structure

```
.
├── _config.yml          # Jekyll configuration
├── _includes/           # Reusable components (header, footer)
├── _layouts/            # Page layouts
├── assets/              # CSS, JS, images
├── index.html           # Homepage
├── about.md             # About DPGs & DPI page
├── dpgs.md              # Digital Public Goods page
├── integration.md       # Integration page
└── contact.md           # Contact page
```

### Customization

- **Colors**: Edit CSS variables in `assets/css/main.css` (--undp-blue, etc.)
- **Content**: Edit the markdown files in the root directory
- **Navigation**: Update `navigation` in `_config.yml`

## Deployment

The site can be deployed to:
- GitHub Pages
- Netlify
- Any static hosting service

For GitHub Pages:
1. Push to a `gh-pages` branch
2. Enable GitHub Pages in repository settings

## License

This website content is part of UNDP's Digital for Planet initiative.
