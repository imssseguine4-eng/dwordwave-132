# VoidPress Blog

This is a static HTML and CSS blog created to showcase the latest supermarket specials. It is designed to be lightweight, fast, and easy to deploy on various free static hosting platforms.

## Randomly Selected Attributes
- **Blog Name:** VoidPress
- **Language:** English
- **Theme:** VoidPress (Dark, Minimalist)
- **Font:** Inter (Sans-Serif)
- **Tone of Voice:** Informative & Straightforward

## Features
- **Purely Static:** Built with only HTML5 and CSS3. No JavaScript.
- **Responsive Design:** Mobile-first layout using CSS Grid and Flexbox.
- **SEO Optimized:** Semantic HTML, unique meta tags per page, and clean structure.
- **Cross-Browser Compatible:** Works on all modern web browsers.
- **Easy to Deploy:** Ready for hosting on Netlify, Vercel, GitHub Pages, etc.

## File Structure
- `index.html`: The homepage.
- `offers.html`: Page listing all supermarket categories.
- `about.html`: Information about the blog.
- `contact.html`: Contact information.
- `styles.css`: A single stylesheet for the entire website.
- `/supermarkets/`: Directory containing category pages for each supermarket.
  - `checkers.html`, `shoprite.html`, etc.
- `/articles/`: Directory containing all individual blog posts.
  - `checkers-article-1.html`, `shoprite-article-1.html`, etc.

## How to Deploy for Free

You can host this website for free on several platforms. Here's a quick guide:

### 1. GitHub Pages
1. Create a new repository on GitHub.
2. Upload all the files from this project into the repository.
3. Go to the repository's `Settings` tab.
4. In the left sidebar, click on `Pages`.
5. Under `Source`, select the `main` branch and `/ (root)` folder, then click `Save`.
6. Your site will be live at `https://<your-username>.github.io/<repository-name>/`.

### 2. Netlify
1. Sign up for a free Netlify account.
2. Connect your GitHub account and authorize Netlify.
3. Click "New site from Git".
4. Choose your repository.
5. The build settings can be left blank since this is a static site. Click "Deploy site".

### 3. Vercel
1. Sign up for a free Vercel account.
2. Connect your GitHub account.
3. Import your project repository.
4. Vercel will automatically detect that it's a static site. Click "Deploy".

### 4. Surge.sh
1. Install Surge via npm: `npm install --global surge`.
2. Navigate to the project directory in your terminal.
3. Run the command: `surge`.
4. Follow the prompts to create an account and deploy your site.

## Customization
- **Content:** Edit the HTML files directly to change text, add new articles, or update links.
- **Styling:** All styles are in `styles.css`. You can modify colors, fonts, and layouts there. The primary colors are defined as CSS variables at the top of the file for easy changes.
