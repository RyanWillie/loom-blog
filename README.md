# Loom Blog

A technical blog documenting the journey of building a tensor library from scratch in C++.

## 🚀 Quick Start

### Local Development

```bash
# Install Hugo (macOS)
brew install hugo

# Run development server
hugo server -D

# Build for production
hugo --gc --minify
```

The site will be available at `http://localhost:1313/loom-blog/`

## 📝 Creating New Posts

```bash
hugo new content/posts/my-post-title.md
```

Edit the generated file and set `draft: false` when ready to publish.

## 🏗️ Project Structure

```
.
├── content/           # All content (posts, pages)
│   ├── posts/        # Blog posts
│   ├── about.md      # About page
│   ├── archives.md   # Archive page
│   └── search.md     # Search page
├── themes/PaperMod/  # Hugo theme
├── hugo.toml         # Site configuration
└── public/           # Generated site (git ignored)
```

## 🎨 Features

- ✅ Modern, responsive design with PaperMod theme
- ✅ Syntax highlighting for code blocks
- ✅ Search functionality
- ✅ Archive page
- ✅ Tags and categories
- ✅ Social sharing buttons
- ✅ Reading time estimates
- ✅ SEO optimized
- ✅ Automatic deployment via GitHub Actions

## 🚢 Deployment

The site automatically deploys to GitHub Pages when you push to the `main` branch.

**First-time setup:**
1. Go to your GitHub repository settings
2. Navigate to **Settings** → **Pages**
3. Under "Build and deployment", set **Source** to "GitHub Actions"
4. Push your changes to `main` branch
5. The site will be live at: `https://ryanwillie.github.io/loom-blog/`

## 🔧 Configuration

Main configuration is in `hugo.toml`. Key settings:

- **baseURL**: Set to your GitHub Pages URL
- **Social links**: Update in `params.socialIcons`
- **Menu**: Customize navigation in `menu.main`
- **Analytics**: Uncomment and add your tracking IDs

## 📦 Theme

This blog uses [PaperMod](https://github.com/adityatelange/hugo-PaperMod), a fast and feature-rich Hugo theme.

## 📄 License

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

