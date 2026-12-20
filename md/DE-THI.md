# MOCK MIDTERM 01 — Web Authoring & Web Management

**90 phút · Không internet · Chỉ được mở file local**
**Tổng: 10 điểm · Mục tiêu A: ≥ 9.0**

> Đề này **giữ nguyên format và cách chấm** của đề thật (`exams/midterm/rubric.md`),
> nhưng **đổi toàn bộ tên club, nội dung, selector và giá trị CSS**.
> Mục đích: buộc bạn ĐỌC ĐỀ chứ không gõ theo trí nhớ đã học vẹt.
> ⚠️ Có 3 chi tiết đã đổi **có chủ đích** so với đề thật — xem mục "Bẫy" ở cuối.

---

## Start here

Thư mục thi đã tạo sẵn tại:

```
Midterm-Practice/exam-midterm-practice/
└── images/
    └── logo.png        ← ĐÃ CÓ SẴN, đừng tạo lại, đừng đổi tên
```

Bạn phải **tự tạo** 4 file còn lại, đúng tên, đúng chỗ:

```
exam-midterm-practice/
├── index.html          (Problem 3)
├── about.html          (Problem 1)
├── activities.html     (Problem 4)
└── css/
    └── style.css       (Problem 2)
```

**Không được tạo thêm folder con. Không được đổi tên file.**

---

## General Instructions

1. **No internet.** Close every browser tab except the one previewing your own files.
2. All files live inside `exam-midterm-practice/` with the exact names above.
3. HTML must be valid, properly nested, and consistently indented.
4. **All CSS goes in `css/style.css` — no inline `style="..."` anywhere.**
   (Inline styles = you lose the entire Problem 2 score.)
5. Use relative paths only. No `C:/...`, no `file:///`.
6. Test every link from every page before you finish.
7. Marking is **per criterion with partial credit** — never leave a problem blank.

---

## Context

You are building the website of a student club called **"BrightPages Book Club"** —
a club for students who like reading and reviewing books.

---

# Problem 1 — HTML Basics (2.0 points)

**Create the file `about.html`**

### Requirements

| # | Element | Details |
|---|---------|---------|
| 1 | DOCTYPE | `<!DOCTYPE html>` at line 1 |
| 2 | Structure | `<html>`, `<head>`, `<body>` properly nested and closed |
| 3 | Title | `<title>` contains **"About — BrightPages Book Club"** |
| 4 | H1 | `<h1>` containing **"About BrightPages Book Club"** |
| 5 | Paragraph 1 | **At least 2 sentences** about who the club is / when it started |
| 6 | Paragraph 2 | **At least 2 sentences** about what the club does each month |
| 7 | Unordered list | A `<ul>` with **exactly 4** `<li>` items listing what members get |
| 8 | Image | `<img>` with `src="images/logo.png"` **and** a descriptive `alt` |

> ⚠️ Read row 7 again. The count is **not** the one you may remember from the sample paper.

---

# Problem 2 — CSS Styling (3.0 points)

**Create the file `css/style.css`**

Every value below is **mandatory and must match exactly** — colour codes, units and all.

### Required rules

| # | Selector | Properties and exact values |
|---|----------|------------------------------|
| 1 | `body` | `font-family: Georgia, serif;` · `margin: 0;` · `background-color: #faf7f2;` |
| 2 | `h1` | `color: #2c3e50;` · `text-align: center;` |
| 3 | `p` | `font-size: 18px;` · `line-height: 1.6;` · `color: #444;` |
| 4 | `.card` | `background-color: #fff;` · `padding: 15px;` · `border-radius: 8px;` · `box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);` |
| 5 | `nav` | `background-color: #2c3e50;` · `padding: 12px;` |
| 6 | `nav a` | `color: #ecf0f1;` · `text-decoration: none;` · `margin-right: 20px;` |

### How this problem is marked (20 criteria × 0.15)

| Criteria 1–16 | One per property listed above |
|---|---|
| 1–2 | `body`: font-family (0.15) · margin + background-color (0.15) |
| 3–4 | `h1`: color (0.15) · text-align (0.15) |
| 5–7 | `p`: font-size (0.15) · line-height (0.15) · color (0.15) |
| 8–11 | `.card`: background-color (0.15) · padding (0.15) · border-radius (0.15) · box-shadow (0.15) |
| 12–13 | `nav`: background-color (0.15) · padding (0.15) |
| 14–16 | `nav a`: color (0.15) · text-decoration (0.15) · margin-right (0.15) |

| Criteria 17–20 | The four "free" marks people still drop |
|---|---|
| 17 | CSS file is inside the `css/` folder (0.15) |
| 18 | `<link rel="stylesheet">` present in **every** HTML page (0.15) |
| 19 | CSS syntax valid — no missing `}` or `;` (0.15) |
| 20 | Consistent formatting **and comments** (0.15) |

> Criteria 20 is real money. Write one rule per multi-line block and put a comment
> above each group, e.g. `/* ===== CARD ===== */`.

---

# Problem 3 — Page Layout with Semantic HTML (3.0 points)

**Create the file `index.html`**

### Required structure

```
+------------------------------------------------------+
| HEADER: club name "BrightPages Book Club" in an h1   |
+------------------------------------------------------+
| NAV: 3 links — Home | About | Activities             |
+------------------------------------------------------+
| div.container                                         |
|   MAIN:                                               |
|     - h2: "Welcome to BrightPages Book Club"         |
|     - p : welcome paragraph (2+ sentences)            |
|     - div.card containing an h3 + a short p           |
|     - img: club logo with alt text                    |
+------------------------------------------------------+
| FOOTER: "Copyright 2026 BrightPages Book Club"        |
+------------------------------------------------------+
```

### How this problem is marked (9 criteria)

| # | Criterion | Marks |
|---|-----------|-------|
| 1 | DOCTYPE + `html`/`head`/`body` | 0.25 |
| 2 | `<link>` to CSS inside `<head>` | 0.25 |
| 3 | `<header>` containing the club name as `<h1>` | **0.5** |
| 4 | `<nav>` with 3 links: Home → `index.html`, About → `about.html`, Activities → `activities.html` | **0.5** |
| 5 | `<main>` **and** a container wrapper, holding an `<h2>` + a paragraph | **0.5** |
| 6 | Image **inside the main content area**, with `alt` | 0.25 |
| 7 | `<footer>` with the copyright text | 0.25 |
| 8 | Semantic elements used correctly (`header`/`nav`/`main`/`footer`, not bare `div`s) | 0.25 |
| 9 | Valid HTML — all tags closed and nested | 0.25 |

> ⚠️ Row 5 needs **both** a `<main>` element *and* a wrapper that the CSS can target.
> Row 4 also expects the `.card` block from the diagram to exist, since Problem 2
> styles `.card` — a `.card` rule with nothing to style still scores, but the
> layout looks unfinished.

---

# Problem 4 — Multi-page Navigation (2.0 points)

**Create `activities.html`, then update the nav on all 3 pages.**

### Requirements

| # | Requirement | Details |
|---|-------------|---------|
| 1 | Consistent nav | All 3 pages carry the **same** `<nav>` with the same 3 links |
| 2 | Correct paths | Relative, plain filenames — every file sits at the root, so **no `../` anywhere** |
| 3 | Active indicator | On each page, **its own** link gets `class="active"` |
| 4 | CSS for active | A `nav a.active` rule exists in `css/style.css` — use `font-weight: bold;` and `color: #f39c12;` |
| 5 | `activities.html` content | `<h1>` = "Reading Activities" + one paragraph of **2+ sentences** |
| 6 | Same footer | `activities.html` footer is **byte-identical** to the `index.html` footer |
| 7 | Links work | The marker clicks all 9 links (3 pages × 3 links) |

### How this problem is marked (8 criteria × 0.25)

| # | Criterion |
|---|-----------|
| 1 | `about.html` has a navigation bar |
| 2 | `activities.html` exists and has proper page structure |
| 3 | `activities.html` has a navigation bar |
| 4 | All nav links use correct relative paths |
| 5 | The current page has `class="active"` (on all three pages) |
| 6 | The `nav a.active` rule exists in the CSS |
| 7 | Every link works when clicked |
| 8 | `activities.html` repeats the same `<footer>` as `index.html` |

---

## Grading summary

| Problem | File | Marks | Suggested time |
|---|---|---|---|
| 1 — HTML Basics | `about.html` | 2.0 | 15 min |
| 2 — CSS Styling | `css/style.css` | 3.0 | 25 min |
| 3 — Page Layout | `index.html` | 3.0 | 25 min |
| 4 — Navigation | all 3 pages | 2.0 | 20 min |
| — Check & save | — | — | 5 min |
| **Total** | | **10.0** | **90 min** |

**Grade scale:** 9.0–10.0 A · 7.5–8.9 B · 6.0–7.4 C · 5.0–5.9 D · <5.0 F

### Recommended order

Read all four problems first (5 min) → type the **boilerplate into all three HTML
files** (6 min) → Problem 2 CSS (mechanical, 20 marks) → Problem 3 → Problem 1 →
Problem 4 → final check. Partial credit is per criterion, so a half-built page still scores.

---

## Last-5-minutes self check

| # | Check | How |
|---|---|---|
| 1 | CSS actually loads | F12 → Network → reload → `style.css` returns **200**, not 404 |
| 2 | All 9 links work | Click each link **from each of the 3 pages** |
| 3 | No inline styles | Ctrl+F `style=` in each HTML → **0 results** |
| 4 | No absolute paths | Ctrl+F `C:/` and `file:///` → **0 results** |
| 5 | Every `<img>` has `alt` | Ctrl+F `<img` — each one followed by `alt="` |
| 6 | 4 files exist | `index.html`, `about.html`, `activities.html`, `css/style.css` |
| 7 | 3 different `<title>`s | Look at the browser tabs |
| 8 | Footer identical on 3 pages | Ctrl+C the footer, paste over the other two |

---

## Bẫy — 3 chỗ đã đổi so với đề thật

Đừng gõ autopilot. Ba khác biệt này là lý do đề này tồn tại:

| # | Bạn nhớ là | Đề này đòi | Mất điểm nếu gõ theo trí nhớ |
|---|---|---|---|
| 1 | `<ul>` có **3** `<li>` | **exactly 4** `<li>` | Problem 1 #7: −0.15 |
| 2 | Footer ghi **2025** | **`Copyright 2026 BrightPages Book Club`** | Problem 3 #7 trừ 1 phần |
| 3 | Wrapper là `div.container` với 4 property | Vẫn cần wrapper, **và thêm `div.card`** với `border-radius` + `box-shadow` | Problem 2 #10, #11 = −0.30 |

Nội dung các trang cũng khác (CodeBreakers → BrightPages, coding → reading).

---

## Nộp bài để chấm

Khi hết giờ hoặc làm xong, **đừng tự mở thêm tài liệu**. Trả lời tôi:

```
nộp bài
```

Tôi sẽ đọc trực tiếp 4 file trong `exam-midterm-practice/` và chấm theo đúng
45 tiêu chí, trả về score sheet từng dòng + tổng điểm + chữ (A/B/C/D/F).

Chúc bạn thi tốt. Bắt đầu khi nào sẵn — đồng hồ 90 phút có sẵn trong khung chat.
