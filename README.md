# Kanga Life Café Website

A static HTML and CSS website for Kanga Life Café, a local Melbourne cafe. The site is built to the Website Coding and File Standards Policy and is ready to deploy to GitHub Pages.

## Pages

| File | Page | Purpose |
| --- | --- | --- |
| index.html | Home | Hero, cafe introduction, featured menu items and opening hours |
| menu.html | Menu | Full menu with the client's food photography, descriptions and prices |
| about.html | About Us | The cafe story, values and team profiles |
| contact.html | Contact | Address, phone, email, opening hours and contact form |

## File structure

```
kangacafe/
├── index.html
├── menu.html
├── about.html
├── contact.html
├── style.css
├── README.md
└── images/
    ├── kanga-cafe-logo.png
    ├── egg-croissant.png
    ├── garden-salad.png
    ├── latte-coffee.png
    ├── iced-coffee.png
    ├── blueberry-muffin.png
    ├── chocolate-cake-slice.png
    ├── jake.svg
    └── mia.svg
```

All pages sit in the project root, the home page is named `index.html`, styling is kept in one shared `style.css`, and every image lives in the `images/` folder. File and folder names are lowercase with hyphens.

## Supplied client assets

All images in the `images/` folder were supplied by the client:

- The Kanga Life Café logo, used in the header and footer.
- Food photography for the egg croissant, garden salad, latte, iced coffee, blueberry muffin and chocolate cake slice.
- Illustrated team portraits for Jake and Mia.

## View the site locally

Open `index.html` in a web browser, or use the Live Preview extension in your IDE.

## Deploy to GitHub Pages

1. Create a new repository on GitHub named `kangalifecafe`.
2. Add these files to the root of the repository.
3. Commit the files with a clear message, then push to the `main` branch.
4. In the repository, open **Settings**, then **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder, then click **Save**.
7. Wait for GitHub to publish the site, then copy the published URL.

## Testing checklist

Before release, test the live site in at least two browsers and check:

- **Navigation:** every link opens the correct page and the current page is highlighted.
- **Page content:** headings, menu prices, the logo and all food images display correctly on desktop and mobile.
- **Accessibility:** every image has alt text, every form field has a label, and the site can be used with a keyboard.
- **Security:** no inline scripts, no stored passwords or keys, and the contact form does not expose private information.
- **Final:** all pages load without errors and the layout works at narrow and wide screen sizes.

## Notes

- The address, phone number and email are placeholders and should be replaced with the client's confirmed details.
- Menu descriptions and prices are placeholders and should be confirmed with the client before the advertising campaign.
