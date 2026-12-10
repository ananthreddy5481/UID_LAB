# Lab Sheet 1 – HTML Fundamentals: Document Structure to Meta Tags

**Course:** 23AID215 – User Interface Design  **Programme:** B.Tech AI & DS (S4)
**Topics:** DOCTYPE, html/head/body, headings, paragraphs, text formatting, comments, `<hr>`, `<br>`, meta tags

> Screenshots were captured from the pages rendered in a browser (Chromium). The browser-tab title for each page is listed under its screenshot.

## File Index

| Task | File | Description |
| --- | --- | --- |
| 1 | [index1.html](index1.html) | First HTML page |
| 2 | [index2.html](index2.html) | Headings, paragraphs and `<br>` |
| 3 | [index3.html](index3.html) | Text-formatting elements and `<hr>` |
| 4 | [index4.html](index4.html) | Comments and meta tags |
| 5 | [ecotech_summit.html](ecotech_summit.html) | EcoTech Summit 2027 reproduction |
| In-lab | [learning_journey.html](learning_journey.html) | Mandatory in-lab assignment |

---

## Task 1 – Set Up Your First HTML Page

**File:** `index1.html` | **Tab title:** My First Webpage

![Task 1 output](screenshots/task1_index1.png)

**Observation:** The `<title>` appears on the browser tab, while the `<h1>` and `<p>` appear on the page.
Opening and closing tags: `<h1>…</h1>`, `<p>…</p>`, `<title>…</title>`, `<head>…</head>`, `<body>…</body>`, `<html>…</html>`.

---

## Task 2 – Headings and Paragraphs

**File:** `index2.html` | **Tab title:** My Academic Introduction

![Task 2 output](screenshots/task2_index2.png)

**Observation:** One `<h1>`, three `<h2>` sections (About Me, My Academic Interests, Skills I Want to Develop) and three paragraphs. `<br>` is used once, inside the "About Me" paragraph.

---

## Task 3 – Text-Formatting Elements

**File:** `index3.html` | **Tab title:** My Academic Introduction

![Task 3 output](screenshots/task3_index3.png)

| Element | Effect observed |
| --- | --- |
| `<b>`, `<strong>` | Bold text (`<strong>` also marks importance) |
| `<i>`, `<em>` | Italic text (`<em>` also marks emphasis) |
| `<small>` | Smaller text |
| `<mark>` | Yellow highlight |
| `<sub>`, `<sup>` | Lowered (H₂O) and raised (x²) text |
| `<del>`, `<ins>` | Strikethrough and underline |
| `<hr>` | Horizontal line separating the sections |

---

## Task 4 – Comments and Metadata

**File:** `index4.html` | **Tab title:** My Academic Profile

**A. Rendered page (comments are not visible):**

![Task 4 output](screenshots/task4_index4.png)

**B. Source of the head section (comments and all five meta tags are present in the source):**

![Task 4 head source](screenshots/task4_head_source.png)

**Verification:** The comments (`<!-- Page information starts here -->`, `<!-- Visible page content starts here -->` and others) appear only in the source, never in the browser. All five meta elements (charset, description, keywords, author, viewport) are inside `<head>`.

---

## Task 5 – EcoTech Summit 2027

**File:** `ecotech_summit.html` | **Tab title:** EcoTech Summit 2027

![Task 5 output](screenshots/task5_ecotech_summit.png)

**Verification:**
- Valid HTML5 structure with all five meta elements inside `<head>`.
- Headings `<h1>` to `<h6>` are all used (h1 title, h2 sections, h3 Objectives/AI for Social Good/Terms, h4 IoT Applications, h5 Clean Energy Solutions, h6 Smart Healthcare).
- All ten formatting elements are used, with `<hr>`, `<br>` and nine comments.
- No CSS, JavaScript, images, tables, hyperlinks or lists are used.

---

## Mandatory In-Lab Assignment – My Learning Journey in AI and Technology

**File:** `learning_journey.html` | **Tab title:** My Learning Journey in Artificial Intelligence and Technology

![In-lab output](screenshots/inlab_learning_journey.png)

**Checklist:** HTML5 structure and meaningful title; five meta tags; one `<h1>`, three `<h2>`; three paragraphs; all ten formatting elements; `<hr>`, `<br>` and three comments.

---

## Quick Verification Checklist

- [x] Files open in a browser as webpages, not plain source text
- [x] Browser tab shows the specified title
- [x] Headings and paragraphs appear in the correct order
- [x] Formatting elements produce the expected effect
- [x] Comments appear in source only, not on the page
- [x] All meta elements are inside `<head>`
- [x] The recreated page uses only the elements covered in this lab

---

## Review Questions

**1. What is the purpose of `<!DOCTYPE html>`?**
It tells the browser that the document is HTML5, so the page is rendered in standards mode instead of quirks mode. It is not an HTML tag and must be the first line of the file.

**2. Differentiate between `<head>` and `<body>`.**
`<head>` holds information about the page (title, meta tags, etc.) that is not shown as page content. `<body>` holds all the visible content such as headings, paragraphs and formatted text.

**3. What is the difference between an HTML tag and an HTML element?**
A tag is the markup itself, such as `<p>` or `</p>`. An element is the complete unit: the opening tag, the content and the closing tag, e.g. `<p>Text</p>`.

**4. What is the purpose of `<title>`?**
It sets the page title shown in the browser tab, in bookmarks and in search results.

**5. How are `<h1>` and `<h6>` different?**
`<h1>` is the highest-level heading, the largest and most important (normally the main page heading). `<h6>` is the lowest level and the smallest.

**6. Differentiate between `<br>` and `<hr>`.**
`<br>` breaks a line within text and has no visible mark. `<hr>` is a thematic break that draws a horizontal line between sections. Both are empty elements with no closing tag.

**7. Why are HTML comments used? Are they displayed in the browser?**
Comments label and explain sections of the code for developers and are also used to temporarily disable code. They are written as `<!-- comment -->` and are **not** displayed in the browser (they remain visible in the page source).

**8. Differentiate between `<b>` and `<strong>`, and between `<i>` and `<em>`.**
`<b>` and `<i>` only change appearance (bold, italic). `<strong>` marks text as important and `<em>` marks emphasis; they also carry meaning that screen readers and search engines understand, while looking bold and italic by default.

**9. Where should meta elements be placed?**
Inside the `<head>` element.

**10. What information can be specified using meta elements?**
Character encoding (`charset`), page description, keywords, author, and viewport settings, among other metadata.

**11. What is the purpose of the viewport meta element?**
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` makes the page width match the device width and sets the initial zoom, so the page displays properly on phones and tablets.
