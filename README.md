# Gulf AI Data Labs website

Responsive bilingual static website for Cloudflare Workers Static Assets / Cloudflare Pages.

## Files
- `index.html` - English landing page
- `ar.html` - Arabic landing page (RTL)
- `privacy.html` - English privacy notice
- `privacy-ar.html` - Arabic privacy notice
- `gulf-ai-emblem.png` - emblem used for favicon and header
- `gulf-ai-data-labs-logo.webp` - full logo used in the footer

## Deploy
Upload/commit all files and both image assets to the root of the GitHub repository connected to Cloudflare. Keep the existing Cloudflare project, custom domain, DNS and environment settings unchanged. No build command is required for this static site.

## Before publishing
- Verify that `info@gulfaidatalabs.com` receives email and forwarding works. The `mailto:` links only open the visitor's email application; they do not prove that the mailbox exists or receives messages.
- Review the privacy notice against the actual services, hosting, email configuration and applicable legal requirements.
- Do not describe the Gulf Arabic benchmark as validated or commercially available until the dataset, rubric and pilot have actually been completed and reviewed.
