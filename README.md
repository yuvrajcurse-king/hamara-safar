# Hamara Safar

Made in memory of our beloved, with love.

## Owner publishing

The public site is static. The owner uses Decap CMS at `/admin/` to edit the homepage title and subtitle, upload story PDFs, add comic pages, and manage character sketches. CMS changes are committed to this repository; Netlify then publishes the updated public library.

To enable secure publishing on Netlify:

1. Connect the `hmara_safar` directory as the site's publish directory and deploy the `main` branch.
2. In Netlify, enable **Identity** and set registration to **Invite only**.
3. Invite only the owner's email address under Identity.
4. Enable **Git Gateway** under Identity services.
5. Open `/admin/`, sign in with the invited account, and use **Website → Stories, comics & characters**.

Do not enable open registration. The CMS does not store passwords or access tokens in the repository.

Uploaded files are stored under `hmara_safar/assts/uploads/`. Readers can browse published work at `/library.html`; there is no public submission form.
