## Workflow
After making changes, run
```
hugo server -D
```
To run a localhost server to preview the changes.

When pushing, there's a github action that generates the site and puts it in
the gh-pages branch. The site is served from there. Note the CNAME record.

## Adding a post

Add a file to `content/writing`. The front matter takes two fields that the
lists use:

- `topic`: one of `Storage`, `Simulation testing` or `Query execution`. Posts
  and talks with the same topic are linked at the end of each post.
- `description`: one line, shown under the title in lists and search results.

## Design

The look lives in this repo: all styles are in `assets/css/main.css` and the
templates are in `layouts`. The fonts (Geist and Geist Mono) are in
`static/fonts`. Light and dark mode follow the visitor's system setting.

## Theme

I am using hello-friend-ng for this website, although the templates in `layouts`
now replace nearly all of it. I forked my own version to modify
the theme a little bit. The usual workflow is to update the theme (especially
if you're seeing build errors) by rebasing my master branch in the submodule
(./themes/hello-friend-ng) to include the commits in
https://github.com/rhazdon/hugo-theme-hello-friend-ng. Then commit that update in the parent directory of this repo.
