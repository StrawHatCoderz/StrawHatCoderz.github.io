# My blog

## One-time setup
1. Create a GitHub repo named `<your-username>.github.io` and push this folder to its `main` branch.
2. In the repo: Settings > Pages > Source > **GitHub Actions**.

## New post
1. Add `content/posts/my-post.md` (copy the header from an existing post).
2. Preview: `brew install hugo`, then `hugo server -D` and open http://localhost:1313
3. When it's ready, set `draft: false`, then `git push`. Live in about a minute.

Images go in `static/images/` and are used as `![alt](/images/name.png)`.
