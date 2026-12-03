# Setup Guide

1. Create a **public** repository named exactly `Biruk1407` (same as your username).
2. Upload everything in this folder, keeping the structure: `README.md`, `assets/`, `.github/`.
3. In the repository go to **Settings > Actions > General > Workflow permissions** and choose **Read and write permissions**.
4. Go to the **Actions** tab and run each workflow once with **Run workflow**: `snake`, `profile-3d`, `activity` and `blog-post`.
5. Enable **Issues** (Settings > General > Features) so the guestbook, vote and hire-me buttons work.

## What to edit

| Where | What |
|:--|:--|
| `README.md` > Experience, Education, Certifications | Replace the `[placeholders]` with real details. List only certifications you have earned. |
| `README.md` > Projects | Point each Repository and Live Demo button at the real URL (search for `TODO`). |
| `README.md` > Up Next | Update the planned builds and the 2026 progress numbers. |
| `.github/workflows/blog-post.yml` | Set `feed_list` to your real blog or dev.to RSS feed, or delete the Writing > Latest Posts block. |
| `assets/goals.svg` | Update the progress percentages if they change. |

## Optional

- The Spotify card needs your Spotify connected at spotify-github-profile.vercel.app; remove that block if you do not use it.
- Images from third-party services (stats, streak, trophies) can occasionally be slow or rate-limited. They recover on their own.
- Your WhatsApp number is intentionally not listed, to protect you from spam. Add it only if you want to.
