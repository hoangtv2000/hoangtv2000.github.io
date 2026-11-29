# hoangtv2000.github.io

Trang CV và blog của Tran Viet Hoang. GitHub Pages tự build bằng Jekyll mỗi khi có commit lên `main`.

## Viết bài mới

1. Tạo file trong `_posts/`, tên theo dạng `YYYY-MM-DD-ten-bai.md` (ví dụ `2026-12-05-tu-viettel-den-fpt.md`). Phần `ten-bai` sẽ thành URL: `/blog/tu-viettel-den-fpt/`.
2. Copy front matter từ mẫu trong `_drafts/`:
   - `_drafts/journey-template.md` cho bài **Journey** (hành trình cá nhân)
   - `_drafts/notes-template.md` cho bài **Technical notes** (compiler, AI algorithms, chip architecture)
3. Commit lên `main`. Khoảng 1–2 phút sau bài sẽ lên trang.

Viết trên điện thoại: mở repo trên github.com → `_posts` → **Add file → Create new file**. Trên máy tính, nhấn phím `.` trong repo để mở github.dev (VS Code trên web).

## Front matter

| Trường | Bắt buộc | Giá trị |
|---|---|---|
| `title` | có | Tiêu đề bài |
| `section` | có | `journey` hoặc `notes` |
| `description` | nên có | Một câu tóm tắt, hiện ở danh sách bài và khi chia sẻ link |
| `topics` | chỉ cho `notes` | Danh sách trong `compiler`, `ai-algorithms`, `chip-architecture` |
| `lang` | không | `vi` cho bài tiếng Việt (dùng font Be Vietnam Pro), mặc định `en` |
| `math` | không | `true` để bật KaTeX cho công thức |

## Định dạng trong bài

- Code: dùng ```` ```python ````, ```` ```cpp ````, ```` ```mlir ````… để có tô màu.
- Công thức (cần `math: true`): `$$...$$` nằm trong câu là công thức giữa dòng; `$$...$$` đứng riêng một đoạn là công thức riêng dòng.
- Ảnh: để trong `assets/blog/`, chèn bằng `![mô tả](/assets/blog/ten-anh.png)`. Dòng `*chú thích*` ngay dưới ảnh sẽ thành caption.
- Code có chứa `{{` hoặc `{%` (ví dụ C++ template, Jinja): bọc khối code trong `{% raw %}` … `{% endraw %}`, nếu không Jekyll sẽ hiểu nhầm là Liquid và build lỗi.
- Bài nháp chưa muốn đăng: để trong `_drafts/` (GitHub Pages không đăng thư mục này), hoặc thêm `published: false` vào front matter.

## Thêm hoặc đổi topic

Sửa danh sách `topics:` trong `_config.yml`, rồi tạo trang `blog/notes/<slug>/index.html` giống các trang topic có sẵn.

## Cấu trúc

```
_config.yml            cấu hình site, 2 section và các topic
_layouts/base.html     khung chung: menu, footer, font, KaTeX
_layouts/post.html     trang bài viết
_layouts/section.html  danh sách bài của một section
_layouts/topic.html    danh sách bài theo topic
_includes/             danh sách bài, hàng chip topic
index.html             trang CV
blog/                  trang blog, Journey, Technical notes, topic
assets/css/site.css    toàn bộ CSS
```

RSS feed: `/blog/feed.xml`.
