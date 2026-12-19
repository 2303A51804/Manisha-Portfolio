# Boddu Manisha — Developer Portfolio

A simple, professional portfolio built with React, Tailwind CSS, Vite, and subtle Framer Motion animations. All content is from the supplied resume. The downloadable PDF has the phone number redacted.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this ZIP and open the project folder in VS Code.
3. Open the terminal and run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL shown in the terminal.

## Deploy to Vercel
1. Create a new GitHub repository and upload the project files (do not upload node_modules).
2. Sign in to vercel.com and choose **Add New → Project**.
3. Import your GitHub repository.
4. Set the Framework Preset to **Vite**. Set Build Command to `npm run build`, Output Directory to `dist`, and Install Command to `npm install` (or keep Vercel's defaults).
5. Click **Deploy**. Vercel displays a public site URL. Review the site before sharing it with recruiters.

## Customize
- `src/main.jsx`: content, projects, links, and components.
- `src/styles.css`: colors, layout, typography and responsive breakpoints.
- `public/Boddu_Manisha_Resume.pdf`: phone-redacted resume.
- `npm run build`: generate production files in `dist/`.

Project details expand when clicked. The mobile menu, typing effect, resume download, profile links and copy email button are functional. No contact form or backend is needed.
