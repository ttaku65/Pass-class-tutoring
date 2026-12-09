# Pass Class Tutoring

Single-page responsive website with an embedded Staff CRM prototype.

## Files
- `index.html` — complete website and CRM interface in one file.
- `crm-dashboard-preview.png` — visual concept preview of the CRM dashboard.

## Preview locally
Open `index.html` in a modern browser. An internet connection is needed for Google Fonts and the GSAP CDN animations. The hero student photograph is embedded in the HTML file.

## Publish with GitHub Pages
1. Create or open a GitHub repository.
2. Upload `index.html`, `README.md`, and `crm-dashboard-preview.png` to the repository's root folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your deployment branch (usually `main`) and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.

## Important CRM privacy limitation
The included CRM is a front-end prototype. It stores records in the current browser's `localStorage`; it does not have secure user authentication, cloud synchronisation, or role-based access. Anyone who can access the Staff CRM on that browser may be able to view its records. Do not enter real student, parent, payment, or other sensitive personal information until a secure backend and authentication are implemented. Also, a public GitHub Pages website is public by default; hiding the CRM link does not make the CRM private.
