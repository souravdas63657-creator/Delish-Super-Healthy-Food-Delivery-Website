Delish — Super Healthy Food Delivery Website

Suggested Repository Name: delish-food-delivery-website

Suggested Short Description: A responsive, modern landing page for Delish, a healthy food delivery service, built with semantic HTML5, CSS3, Ionicons, and Unsplash imagery.

📖 Overview

Delish is a clean, responsive food delivery landing page designed to showcase meal plans, ordering steps, available cities, and customer testimonials. It is built with pure HTML5, CSS3 (Flexbox & CSS Grid), and a lightweight JavaScript toggle for mobile navigation.

✨ Features & Sections

Header & Hero Banner

Circular Delish SVG logo and top navigation bar (FOOD DELIVERY, HOW IT WORKS, OUR CITIES, SIGN-UP).

Full-viewport background image with dark overlay for text readability.

Bold headline and dual CTA buttons (I'm Hungry and Show me more).

How It Works (3 Steps)

CSS-crafted smartphone mockup displaying the Delish app screen.

Three numbered steps explaining the sign-up and ordering process.

Google Play and App Store download buttons with Ionicons.

Our Cities (4-Column Grid)

Showcases Lisbon, London, Berlin, and San Francisco.

Includes Unsplash city photography, happy eater counts, chef counts, and social handles.

Customer Testimonials

Three customer quotes over a dark-overlay background image.

Includes circular profile avatars and customer names.

Pricing Plans (3-Column Layout)

Premium ($399 / month), Pro ($199 / month), and Starter (19$ / meal) cards.

Feature checklists using Ionicons checkmark and close icons, plus Sign up buttons.

Footer

Navigation links (About us, Blog, Press, iOS App, Android App), social media icons, and copyright notice.

📱 Responsive Design

The layout is fully responsive with dedicated media queries in queries.css and zero horizontal scrolling:

Desktop (>= 1200px): Full multi-column grid layout (4-column cities, 3-column testimonials & pricing, 2-column How It Works).

Tablet (<= 834px): Sections stack cleanly; grids adapt to 2 columns where needed.

Mobile (<= 390px): Single-column layout with a collapsible hamburger navigation menu, proportionally scaled images, and readable, aligned text and buttons.

🛠️ Tech Stack

HTML5 — Semantic structure

CSS3 — Flexbox, CSS Grid, and separate responsive media queries

JavaScript (Vanilla) — Mobile hamburger menu toggle

Icons — Ionicons v7

Typography — Google Fonts (Lato)

Images — Unsplash

📂 Project Structure

delish-food-delivery-website/
|__Index.html.
|__Resource.(have images and CSS File)
|__Vendor.(Third party CSS)


🚀 Getting Started

Clone the repository:

git clone https://github.com/your-username/delish-food-delivery-website.git


Navigate to the project folder:

cd delish-food-delivery-website


Open in your browser:
Double-click index.html or run it with a local server (e.g., VS Code Live Server).

🎨 Customization

Custom Logo: To use your own image file instead of the built-in circular SVG, replace the <svg class="logo">...</svg> block in index.html with:

<img src="path/to/delish-logo.png" alt="Delish Logo" class="logo" />


📄 License

This project is open source and available under the MIT License.
