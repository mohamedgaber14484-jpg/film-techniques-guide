# Contributing to Film Techniques Guide

Thank you for helping build a free, open-source filmmaking reference library for film students, educators, and independent directors. Whether you are a cinematographer who has never touched Git or a developer polishing HTML layouts, there is a way for you to contribute.

## Ways to Contribute

* **Suggest a technique or share feedback (no coding required):** Open a GitHub Issue to propose a new camera movement, shot type, lighting setup, or diagram—or to report a typo or technical inaccuracy. If we add your suggestion, we will gladly credit you.
* **Add or refine technique entries:** Submit a pull request updating or expanding reference content and templates.
* **Improve the website:** Fix broken links, improve mobile responsiveness, enhance accessibility, or clean up HTML/CSS.
* **Contribute visuals or diagrams:** Share original, clearly labeled illustrations or diagrams you have the rights to distribute under this project's license.

## Repository Structure

This is a lightweight static HTML project with no build step required:

* `index.html` — Main landing page
* `Technique.dc.html` — Core technique breakdown and reference page
* `Templates.dc.html` — Structured layout templates for reference pages
* `Popup.dc.html` — Modal/popup view component
* `Credits.dc.html` — Contributor and reference credits
* `Contact.dc.html` — Contact page
* `Pricing.dc.html` — Pricing/access page
* `README.md` & `LICENSE` — Project overview and MIT License

## Template for New Technique Suggestions

When opening an issue or submitting a new technique in a pull request, please include these details so entries stay consistent and easy to learn from:

```text
Technique Name: (e.g., Dolly Zoom / Vertigo Effect)
Category: (Camera Movement | Shot Type | Framing & Composition | Lighting Setup | Editing/Transition)
Short Summary: (1–2 sentences explaining what it is)
When & Why to Use It: (The emotional or storytelling effect it creates)
How to Execute It: (Brief practical steps, gear notes, or lens/lighting tips)
Example Film / Scene: (Optional — title, director/DP, and brief note on the moment)
Visual / Diagram Idea: (Optional — original diagram or sketch)
```

## How to Submit a Pull Request

1. **Find or open an issue:** Check open issues (especially ones labeled `good first issue`) or create a new one first if you plan a large structural change.
2. **Fork and clone** the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/film-techniques-guide.git](https://github.com/YOUR-USERNAME/film-techniques-guide.git)
   cd film-techniques-guide
   ```
3. **Create a new branch** with a clear name:
   ```bash
   git checkout -b add-dolly-zoom-technique
   ```
4. **Make your edits** using your preferred text or code editor.
   * Keep changes focused—one technique, fix, or improvement per pull request is easiest to review.
   * Keep the project dependency-free (plain HTML/CSS/JS) unless a new tool is agreed upon in an issue first.
5. **Preview locally:** Open `index.html` (and any edited `.html` page) directly in your web browser to verify layout, links, and readability.
6. **Add your credit (optional):** Feel free to add your name or handle to `Credits.dc.html`.
7. **Commit and push:**
   ```bash
   git add .
   git commit -m "Add Dolly Zoom technique entry"
   git push origin add-dolly-zoom-technique
   ```
8. **Open a Pull Request:** Describe what you added or fixed, link any related issue (e.g., `Closes #12`), and include a screenshot if you made visual changes.

## Media, Copyright & Accuracy

* **No copyrighted stills or textbook scans:** Only submit original diagrams, illustrations, or assets licensed for free redistribution (CC0, CC BY, or MIT-compatible). When referencing famous film scenes, describe them in text or link to legitimate external clips rather than committing copyrighted frames.
* **Keep language practical:** Write explanations so a student can read and apply them on set, in the classroom, or during self-study.

## Respectful Collaboration

Be constructive, welcoming, and patient—many contributors here come from filmmaking and education rather than software engineering. Clear, kind feedback keeps the guide better for everyone.

## License

By contributing to **Film Techniques Guide**, you agree that your contributions will be licensed under the repository's **MIT License**. See `LICENSE` for details.
