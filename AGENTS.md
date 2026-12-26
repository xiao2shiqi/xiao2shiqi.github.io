# Personal Blog (`xiao2shiqi.github.io`)

Hugo static blog deployed to `https://blog.xiao27.com/`.

## Content Conventions

- Bilingual posts live in `content/posts/` as `<slug>.zh.md` (default Chinese) and `<slug>.en.md` (English).
- Set `date` to current or past local time so Hugo builds the post immediately (future dates are skipped without `-F`).

## Verification & Publishing

- Local preview: `hugo server -D`
- Image link check: `python3 check_images.py` and `python3 check_images_missing_zh.py`
- After publishing a new `.en.md` post, sync its exact English `title` to `~/Documents/workspace/xiao2shiqi/README.md` (see `xiao2shiqi/AGENTS.md`).
