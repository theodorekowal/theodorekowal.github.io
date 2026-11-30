# Theodore Kowal · Engineering Portfolio

This static GitHub Pages site uses HTML, CSS, and JavaScript. The homepage, DeskDeck case study, and background page share one stylesheet and use relative paths.

## Local preview

Open `index.html` directly in a browser or run the following from this directory.

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then visit [the local preview](http://127.0.0.1:8765/). Use a desktop viewport and a narrow mobile viewport. The case study contents and image links also work with JavaScript disabled.

## Adding projects

Follow the structure of `deskdeck.html` for new case studies. Add a linked project card in the Engineering projects section of `index.html` when the story, evidence, and public-facing assets are ready. Place curated assets under `assets/` and keep their file references relative.

## GitHub Pages deployment

After release approval, clone the existing GitHub repository to a separate directory so its initialized README history is retained. On a new branch, copy the approved release files listed in the local review manifest into the clone root, including `.nojekyll`. Review the staged names and diff, use the desired public commit identity, and commit. Push that branch and merge it into `main` after reviewing the pull request.

In the repository's **Settings → Pages**, select **Deploy from a branch**, then **main** and **/(root)**. Save and verify the Pages workflow and production navigation after deployment.

[GitHub repository](https://github.com/theodorekowal/theodorekowal.github.io) · [Website](https://theodorekowal.github.io) · [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
