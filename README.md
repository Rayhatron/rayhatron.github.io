# rayhatron.github.io

This site has moved to **https://rufaro.madamombe.com/**. Every old page and post redirects to its new address.

The 32 posts from 2017 to 2020 now live in the "Early writing" archive at https://rufaro.madamombe.com/writing/.

## How the redirects work

GitHub Pages cannot send server redirects, so this repo uses the supported [`jekyll-redirect-from`](https://github.com/jekyll/jekyll-redirect-from) plugin. Each old post, and each index page, has a `redirect_to:` in its front matter. The plugin builds a page at the old URL with a canonical link and an instant refresh to the new one, which search engines treat as a move.

The map from old to new post URLs is kept in the workspace repo, in `docs/rayhatron-redirects.csv`.
