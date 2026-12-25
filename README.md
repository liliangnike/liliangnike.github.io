# liliangnike.github.io

Personal technical notes: C/C++, VoIP, Qt, embedded Linux.

Live site (after GitHub Pages is enabled): https://liliangnike.github.io/

## Local preview

Need Hugo on PATH (`hugo version` should work):

```powershell
cd C:\Work\Programming\blog
git submodule update --init --recursive
hugo server -D
```

Open http://localhost:1313/

## Add a post

```powershell
hugo new content posts/short-english-name.md
```

In the file header set `draft: false` and add tags, for example:

```yaml
tags: ["voip", "embedded-linux"]
```

Valid tags used by the top menu:

- `c-cpp`
- `voip`
- `qt`
- `embedded-linux`

Then:

```powershell
git add content/posts
git commit -m "Add post: title"
git push
```

Wait for the GitHub Actions run to go green, then refresh the site.

Do not commit the `public/` folder.
