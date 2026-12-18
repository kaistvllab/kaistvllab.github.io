# VL Lab website

Source of the Vision and Learning Laboratory (KAIST) website, served by GitHub Pages.
Every push to the `main` branch is published automatically after one or two minutes.

## How to update the content

All content lives in the `content/` folder as JSON files. To change the site, edit the file and commit.
Small edits can be made directly on github.com with the pencil button.

| What | File | Images |
| --- | --- | --- |
| Publications | `content/publications/index.json` | `content/publications/thumbnail/` |
| News | `content/news/index.json` | |
| Members | `content/members/index.json` | `content/members/profile-image/` |
| Projects | `content/projects/index.json` | `content/projects/thumbnail/` |
| Courses | `content/courses/index.json` | |
| Main page text and photo | `content/index/index.json` | `content/index/` |

- New entries go at the top of the list, because the pages show the entries in file order.
- A publication appears on the main page when `showMainPage` is `true`.
- When a thumbnail or a profile photo is missing, a placeholder image is shown instead.
- Please keep images small (thumbnails under 1200 px wide, profile photos under 800 px).
- The JSON must stay valid. A missing comma breaks the whole page, so check the site after an edit.

Detail pages of projects and news are Markdown files in `content/projects/md/` and `content/news/md/`.
They are shown at `/viewer/?type=project&id=<file name>` and `/viewer/?type=news&id=<file name>`.

## How to preview locally

```
gem install jekyll
jekyll serve
```

Then open http://localhost:4000.

## Structure

- `index.html`, `members.html`, `projects.html`, `publications.html`, `courses.html`, `news.html` are the pages. Each page loads its JSON file in the browser and draws the list.
- `_includes/` holds the shared head, header and footer.
- `css/` holds the styles.
- `404.html` redirects the addresses of the old PHP site (for example `/members.php`) to the new pages.
