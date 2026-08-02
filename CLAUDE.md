# CLAUDE.md – Ferez's blog

Hugo blog cá nhân, song ngữ. Live tại **https://ferez96.com/blog/**.

## Facts (đừng hỏi lại)

- Live URL có subpath `/blog/`, và `baseURL = "https://ferez96.com/blog"` trong `hugo.toml` là **đúng**. Lý do: `ferez96.com` thuộc về user site `ferez96/ferez96.github.io`, còn repo này là project site nên GitHub Pages phục vụ nó ở `ferez96.com/blog/`. Không phải do file `CNAME` nào cả, repo này **không có** `CNAME` và cũng không được thêm lại: domain đã bị user site claim nên Pages sẽ bỏ qua, `gh api repos/ferez96/blog/pages` trả `cname: null`.
- `defaultContentLanguage = "en"`, `defaultContentLanguageInSubdir = false`:
  - EN nằm ở `/blog/posts/<slug>/` – **không có** `/en/` trong path.
  - VI nằm ở `/blog/vi/posts/<slug>/`.
- Content dirs: `content/en/posts/`, `content/vi/posts/`. Ảnh: `static/images/`.
- Deploy: push `main` → `.github/workflows/hugo.yml` → GitHub Pages. `public/` gitignored, không commit.
- Verify trước khi báo xong: `hugo` phải exit 0 và link phải resolve (xem mục Verify).

## Viết bài mới

Mỗi bài là **một cặp file cùng slug**, cùng `date`, cùng nội dung – một ở `content/vi/posts/`, một ở `content/en/posts/`. Slug đặt tiếng Việt hay tiếng Anh đều được (repo đang có cả hai), miễn hai file trùng nhau.

Frontmatter, đúng format này:

```yaml
---
title: "Tôi Đã Xây Bộ Não Thứ Hai Sai Hai Lần"
date: 2026-08-01
draft: false
description: "Một câu, tóm ý chính của bài."
---
```

Body: **vào thẳng đoạn văn đầu tiên, không có heading nào cả.**

- **Không viết `# <title>` ở đầu body.** [single.html:3](layouts/_default/single.html) đã render `<h1>{{ .Title }}</h1>` từ frontmatter rồi; thêm `#` nữa là trang có 2 thẻ `<h1>` trùng nhau, hiện tiêu đề hai lần. Hai bài `21st-centurys-steam-turbine` và `nguoi-moi-nhat-phong` đang dính lỗi này, chưa sửa.
- **Không dùng `##` section header.** Không "Phần 1/2/3", không "Mở đầu", không "Kết luận". Chuyển mạch bằng đoạn văn.
- **Phân đoạn bằng dinkus `***`** đứng riêng một dòng, không phải bằng heading. Bài dài chia 4-5 khối là vừa; khối mở đầu ngắn (2 đoạn) làm cold open chạy tốt. Dùng `***`, **đừng dùng `---`**: `---` đặt ngay dưới một đoạn văn mà quên dòng trống thì markdown hiểu là setext heading và biến cả đoạn đó thành `<h2>`, im lặng, build vẫn xanh. `***` không có bẫy đó.
- CSS dinkus nằm ở [static/css/main.css](static/css/main.css): `.post-body hr::before` đổi `<hr>` thành `❦` căn giữa. Chỉ áp trong `.post-body`.
- Độ dài ~800-1950 từ.
- Bài EN không phải bản dịch từng chữ – viết lại cho tự nhiên bằng tiếng Anh, giữ nguyên mạch và ý.

## Typography

Global `~/.claude/CLAUDE.md` mục "Language & typography" áp cho repo này, kèm hai ngoại lệ đã chốt:

- **Gần như không dùng dash trong bài.** Không em-dash (—), và cũng đừng thay bằng en-dash (–) cho xong. Văn mẫu authentic của Minh dùng 0 dash trong 6 câu liền, toàn dấu phẩy với dấu chấm. Dash dày đặc là tic của model, không phải giọng Minh. Rule en-dash ở global chỉ áp khi thật sự cần một dash.
- Hai bài `21st-centurys-steam-turbine` và `nguoi-moi-nhat-phong` còn 8-13 em-dash mỗi bản, viết trước khi biết chuyện này. Chưa normalize, và fix đúng là viết lại câu chứ không phải replace ký tự.
- **Ngoại lệ: title bài viết dùng Title Case** ("Tôi Đã Xây Bộ Não Thứ Hai Sai Hai Lần"), không phải sentence case như rule global. Lý do: nhất quán với các bài đã publish. Rule sentence case vẫn áp cho heading trong tài liệu kỹ thuật.
- Straight quotes (`"` `'`), không smart quotes. Ngày YYYY-MM-DD.

## Voice

Giọng tôi (Minh), không phải giọng AI assistant. Đối chiếu `21st-centurys-steam-turbine.md` và `nguoi-moi-nhat-phong.md` làm chuẩn.

- Ngôi thứ nhất "tôi". Thẳng, không rào đón, không motivational.
- **Tự trào, không tự thương.** Minh kể cái dở của mình bằng giọng cười mình, không phải giọng nạn nhân. "vô công rỗi nghề", "thả thính rất nhiều công ty", "thấy ai đăng số lương cao cao là nhắn tin lân la hỏi ngay". Đừng viết thành "mớ hỗn loạn do chính tôi tạo ra", nghe đạo đức hóa và giả.
- **Khẩu ngữ, không sách vở.** "mớ bòng bong", "chả nhớ nổi", "ngớ người ra", "lục tung máy lên", "mấy chốc", "các trò". Viết tắt tự nhiên như "cty" là được.
- **Nhịp chốt hạ giọng rồi đóng đinh:** "Không đến mức ác mộng, **nhưng** tôi chính thức lạc trong đó không biết đường ra." Dùng ít nhất một lần mỗi bài.
- **Chi tiết cụ thể có số.** "ba ngày", "một tiếng hết quota 5 giờ", "4.4% → 71.7%", "208 dòng hướng dẫn để quản lý việc xin việc của đúng một người". Không nói chung chung.
- Câu ngắn, ít mệnh đề lồng. Sai lầm hay gặp: câu 40+ từ nhét 2-3 vế phụ vào giữa.
- **Cấu trúc xoay:** dựng luận điểm → `Nhưng...` lật lại → tự chỉ ra mặt trái của chính mình. Mọi bài đều phải có beat tự đập trước khi kết ("Nhưng đây không phải chuyện cổ tích có hậu"). Thiếu nó thì bài đọc như quảng cáo.
- Thuật ngữ kỹ thuật giữ nguyên tiếng Anh trong câu tiếng Việt: `grooming`, `PoC`, `standup`, `retrieval`, `knowledge base`, `backend engineer`.
- Kết: một đoạn ngắn, câu chốt sắc, thường **bold**. Vòng lại mở bài nếu được.
- Link chéo sang bài cũ để thành series, không để bài rời rạc.

## Link và ảnh – chỗ dễ sai nhất

Markdown viết link **root-absolute**, render hook tự thêm prefix `/blog/`:

| Từ bài | Viết trong markdown |
|---|---|
| VI → VI | `[text](/vi/posts/<slug>/)` |
| EN → EN | `[text](/posts/<slug>/)` – **không** `/en/posts/` |
| Ảnh (cả 2) | `![alt](/images/<file>.png)` |

Hai render hook lo phần prefix, đừng bypass chúng bằng URL tuyệt đối:

- `layouts/_default/_markup/render-link.html`
- `layouts/_default/_markup/render-image.html`

Cả hai: URL ngoài (`http://`, `https://`, `//`, `mailto:`, `#`) giữ nguyên; còn lại strip `/` đầu rồi `relURL`.

## UI

Hướng "print editorial": chữ serif, nền giấy, cột hẹp. **CSS thuần trong [static/css/main.css](static/css/main.css), không framework, không CDN.** Bootstrap đã gỡ hẳn, đừng thêm lại class kiểu `mb-3`, `d-flex`, `img-fluid`, chúng không còn nghĩa gì.

- Token nằm ở `:root`, có sẵn bản dark qua `prefers-color-scheme`. Đổi màu thì sửa token, đừng hardcode rải rác.
- `--measure: 34rem` là bề rộng cột chữ trong bài, `--measure-wide: 46rem` cho header/footer/trang danh sách.
- **Drop cap dùng `.post-body > p:first-of-type`, phải có dấu `>`.** Bỏ `>` là nó ăn nhầm vào `<p>` bên trong `<blockquote>` mở bài; hai bài `21st-centurys-steam-turbine` đang mở bằng blockquote nên sẽ dính ngay.
- `text-align: justify` + `hyphens: auto` áp cho desktop. Tiếng Việt viết rời từng âm tiết nên nhiều điểm ngắt, justify ăn đẹp; tiếng Anh thì nhờ `hyphens` cứu. Mobile bỏ justify vì cột quá hẹp.
- Mermaid CDN chỉ nạp khi trang thật sự dùng shortcode (`{{ if .HasShortcode "mermaid" }}`), không nạp toàn site.
- RSS trong `<head>` và footer trỏ `site.Home.OutputFormats`, **không phải `.OutputFormats`**: `[outputs]` chỉ bật rss cho `home` và `section`, nên trang single trả nil và link biến mất.

## Verify

```bash
rm -rf public && hugo --quiet && echo BUILD_OK
```

Rồi check link trong body có resolve không – `hugo` build xanh vẫn không bắt được link 404. Cách nhanh: grep `href="/blog/...` trong `public/**/index.html` và đối chiếu file đích tồn tại.
