# Personal Blog (`xiao2shiqi.github.io`)

Hugo static blog deployed to `https://xiao2shiqi.github.io/`.

## Content Positioning & Editorial Gate

- **定位**：一线工程老兵的「公开战功陈列室」，而非讲道理的自媒体布道者。
- **10 秒门禁（发前必过）**：把作者名字遮掉，一个不认识作者的资深工程师点进来，明天能否直接抄走一个具体解法或避开一个正在踩的坑？不能则直接拦下不发。
- **硬拦截清单**：禁止讲大道理、宏观趋势感叹、无实操落地的二手读书/播客/课程转述、情绪宣泄与泛科普水文。
- **一源多用一条龙**：博客中英双语（`.zh.md` + `.en.md`）作为唯一内容源头 → 自动同步精确英文 `title` 到 `xiao2shiqi/README.md` → 下游改写同步到 `wechat_official_account`（暂不运营 X）；作者仅提供真实踩坑素材并做真实性终审。

## Content Conventions

- Bilingual posts live in `content/posts/` as `<slug>.zh.md` (default Chinese) and `<slug>.en.md` (English).
- Set `date` to current or past local time so Hugo builds the post immediately (future dates are skipped without `-F`).

## Verification & Publishing

- Local preview: `hugo server -D`
- Image link check: `python3 check_images.py` and `python3 check_images_missing_zh.py`
- After publishing a new `.en.md` post, sync its exact English `title` to `~/Documents/workspace/xiao2shiqi/README.md` (see `xiao2shiqi/AGENTS.md`).
