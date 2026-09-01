PORTFOLIO — WHAT'S IN THIS FOLDER
=================================

index.html
    The whole site. The profile photo is embedded inside it, so
    the page cannot show a broken avatar.

assets/
    certs/*.jpg          the six certificate scans, used by the
                         credential viewer
    og-card.png          1200x630 image shown when the link is
                         shared on LinkedIn / WhatsApp / X
    surya-prakash.jpg    the profile photo as a separate file
                         (spare copy — not required)

STILL TO ADD BY YOU
-------------------
1. assets/Surya-Prakash-Resume.pdf
   Drop your resume PDF in with exactly this filename.
   If the file is missing the button will 404, so either add it
   or set  resume: ''  in the CONFIG block to hide the button.

2. GitHub + LinkedIn URLs
   Open index.html, find the CONFIG block near the bottom:
       const CONFIG = { github: '', linkedin: '', resume: '...' };
   Paste your URLs between the quotes. While they are empty the
   links are removed from the page instead of sitting there dead.

3. Project demos and screenshots
   Same file, the PROJECT_LINKS block just below CONFIG:
       proctor: { demo:'', repo:'', media:[] }
   demo  = hosted app, or a Drive / YouTube link to a recording
   repo  = GitHub repo
   media = screenshots, e.g. ['assets/projects/proctor-1.jpg']
           first image renders large, up to three are shown
   Empty demo + repo shows "Demo link coming soon" instead of a
   dead link.

4. Your domain
   Three lines at the top of index.html contain
   REPLACE-WITH-YOUR-DOMAIN. Replace them once the site is live,
   or the share-card preview will not resolve.

DEPLOYING
---------
Upload the whole folder as-is. On GitHub Pages, Netlify or Vercel
just drag the folder in; index.html must stay at the top level.

NOTE ON PREVIEWS
----------------
Inside a preview sandbox (like the Claude artifact viewer) links
that leave the page — the resume download and the mailto buttons —
will show an "open external link" confirmation. That is the
sandbox, not your site. On a real domain they open the PDF and
the mail client directly.
