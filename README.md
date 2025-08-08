## Umapati Dumre – Personal Website

A single-page personal site built with Bootstrap 5 and Bootstrap Icons. This README documents the public components (sections), CSS surface area, and JavaScript behaviors available in `index.html`, with examples and usage tips.

### Contents
- Overview
- Quick start
- File structure
- Dependencies
- Public components (HTML sections)
- Public CSS API (custom classes)
- Public JavaScript behaviors (APIs)
- Extending the page (examples)
- FAQ

## Overview
This project is a static site with:
- A responsive layout using Bootstrap 5
- A hero section with profile image
- About, Experience, Qualifications, Training, Skills, and Contact sections
- Smooth in-page navigation
- vCard download functionality

## Quick start
- Open `index.html` directly in a browser, or
- Serve locally for best results:
  ```shell
  python3 -m http.server 8080
  # then open http://localhost:8080
  ```

## File structure
- `index.html`: Main HTML, inline CSS, and JavaScript
- `photo.jpg.jpg`: Profile photo used in the hero section

## Dependencies
External assets loaded via CDN in `index.html`:
- Bootstrap CSS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css`
- Bootstrap Icons: `https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css`
- Bootstrap JS Bundle: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js`

No build step or package manager is required.

## Public components (HTML sections)
Each section is reachable via a navbar link (`.nav-link`) that points to the section `id`.

- Hero (`#hero`)
  - Elements: profile image, name, title, location, call-to-action button
  - Image source: `photo.jpg.jpg` (change the filename to update)
- About (`#about`)
  - Unordered list of basic info
- Experience (`#experience`)
  - Two-column card layout of workplaces
- Qualifications (`#qualifications`)
  - List of degrees/certifications
- Training (`#training`)
  - List of trainings completed
- Skills (`#skills`)
  - List of skills and specialties
- Contact (`#contact`)
  - Contact details and a vCard download button (`#downloadVCard`)

Example: adding a new section and navbar link
```html
<!-- Navbar link -->
<li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>

<!-- Section -->
<section class="py-5" id="projects">
  <div class="container">
    <h2 class="section-title"><i class="bi bi-kanban icon"></i>Projects</h2>
    <!-- your content here -->
  </div>
</section>
```

## Public CSS API (custom classes)
These custom classes are defined in the inline `<style>` of `index.html` and are safe to rely on or extend:
- `.navbar`: Transparent, blurred sticky navbar
- `.hero`: Gradient header section
- `.hero-img`: Circular profile image with floating animation
- `.section-title`: Consistent section heading style
- `.info-list`: Spaced list of labeled items
- `.card` and `.card:hover`: Elevated cards with hover transform
- `.download-btn`: Emphasized call-to-action button
- `.icon`: Standard icon color/size/margin
- `.bg-light`: Overridden gradient background for light sections
- `.contact-card`: Elevated, rounded container for contact info
- `footer`: Subtle elevated footer

Tip: Prefer extending these classes over inlining styles elsewhere to keep a consistent look and feel.

## Public JavaScript behaviors (APIs)
Two behaviors are defined inline at the bottom of `index.html`.

### Smooth scrolling for navbar links
- Target: any anchor with class `.nav-link`
- Behavior: prevents default jump and scrolls to the target section smoothly
- Requirement: `href` of the link must match a section `id` (e.g., `href="#about"` → `<section id="about">`)

Example
```html
<a class="nav-link" href="#skills">Skills</a>
<section id="skills"> ... </section>
```
This will automatically scroll smoothly to the `#skills` section.

### vCard download button
- Target: button with `id="downloadVCard"`
- Behavior: Generates a `.vcf` file in memory and triggers a download
- Format: vCard 3.0
- Defaults to the contact info shown on the page

Minimal custom vCard example
```html
<button class="btn btn-primary" id="downloadVCard">Download vCard</button>
<script>
  document.getElementById('downloadVCard').addEventListener('click', function () {
    const vCardData = [
      'BEGIN:VCARD',
      'VERSION:3.0',
      'FN:Jane Doe',
      'ORG:Example Org',
      'TITLE:Senior Engineer',
      'ADR:;;123 Main St;City;State;ZIP;Country',
      'TEL;TYPE=CELL:+1-555-0100',
      'EMAIL:jane.doe@example.com',
      'URL:https://example.com',
      'END:VCARD'
    ].join('\n');

    const blob = new Blob([vCardData], { type: 'text/vcard' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'Jane_Doe.vcf';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  });
</script>
```
Supported vCard fields you can add: `N`, `NICKNAME`, `NOTE`, multiple `TEL` with different `TYPE` values, multiple `EMAIL`, `PHOTO;VALUE=URI:...`, etc.

## Extending the page (examples)

### Change the hero image
- Replace `photo.jpg.jpg` with your file and update the `src` attribute:
  ```html
  <img src="my-photo.jpg" alt="Your Name" class="hero-img">
  ```

### Add another experience card
```html
<div class="col-md-6">
  <div class="card shadow-sm">
    <div class="card-body">
      <h5 class="card-title"><i class="bi bi-building icon"></i>New Company</h5>
      <p class="card-text">Role or summary</p>
    </div>
  </div>
</div>
```

### Add a new navbar link that scrolls
```html
<li class="nav-item"><a class="nav-link" href="#new-section">New Section</a></li>
<section class="py-5" id="new-section"> ... </section>
```

## FAQ
- How do I change colors/fonts? Update the inline `<style>` in `index.html`. Prefer editing variables (e.g., primary color `#0d6efd`) and shared classes.
- Can I split CSS/JS out of the HTML? Yes. Move the `<style>` block into a `.css` file and the `<script>` block into a `.js` file, and include them via `<link>`/`<script src>`.
- Do I need Node.js or a bundler? No. This is a static site that runs directly in the browser.