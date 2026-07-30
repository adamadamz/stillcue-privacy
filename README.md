# Stillcue HTML documents

Upload the contents of this folder to the root of a GitHub repository:

- `index.html`
- `privacy.html`
- `terms.html`
- `support.html`
- `.nojekyll`

In the repository, open **Settings → Pages**, select **Deploy from a branch**, then choose `main` and `/(root)`.

If the published root is:

```text
https://<github-user>.github.io/<repo>/
```

the App Store URLs will be:

```text
Privacy Policy: https://<github-user>.github.io/<repo>/privacy.html
Terms of Use:    https://<github-user>.github.io/<repo>/terms.html
Support:         https://<github-user>.github.io/<repo>/support.html
```

After deployment, send the repository link and these three HTTPS links back to Codex. Codex will update the App Store submission documents and remove the remaining URL placeholders.
