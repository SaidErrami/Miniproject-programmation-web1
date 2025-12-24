# MI-lab Page Documentation (All Code Explained)

This document walks through every part of `index.html` and `index style.css` as they exist currently. It is written in English and explains the purpose of each tag, class, and rule so you can learn the logic and design decisions step by step. Whenever the page changes, update this file with the new HTML/CSS behavior you add.

---

## 1. HTML breakdown

### 1.1. Hero header

```html
<header class="hero">
  <nav class="top-nav">
    <span class="logo">MI Lab</span>
    <div class="nav-links">
      <a href="#informatique">MI Info</a>
      <a href="#maths">MI Maths</a>
    </div>
  </nav>
  <div class="hero-content">
    <p class="hero-eyebrow">Accueil</p>
    <h1>Bienvenue sur MI-Lab</h1>
    <p class="hero-subtitle">
      Explore les ressources et les semestres de MI Informatique et MI Maths depuis une seule page.
    </p>
    <div class="hero-actions">
      <a class="btn primary" href="#informatique">Découvrir MI Info</a>
      <a class="btn ghost" href="#maths">Explorer MI Maths</a>
      <a class="btn ghost" href="#contact">Contactez-nous</a>
    </div>
  </div>
</header>
```

- The `<header>` has the gradient hero background and introduces the page.  
- `.top-nav` contains the logo and two anchor links that jump to the Informatique and Maths sections.  
- `.hero-content` includes the eyebrow label, headline, subtitle, and CTAs: primary (filled) and ghost (outlined) buttons for the two tracks plus a ghost button that jumps straight to the contact section.

### 1.2. Informatique study block

```html
<section id="informatique" class="study-block">
  <div class="section-header">
    <h5>MI-informatique</h5>
    <p>Parcours des quatre semestres dédiés à l'informatique.</p>
  </div>
  <div class="semester-grid">
    <a class="semester-card" href="semester1.html">Semester 1</a>
    <a class="semester-card" href="semester2.html">Semester 2</a>
    <a class="semester-card" href="semester3.html">Semester 3</a>
    <a class="semester-card" href="semester4.html">Semester 4</a>
  </div>
  <div class="quotes-container">
    <blockquote class="quote active">
      "The greatest pleasure in life is doing what people say you cannot do."
      <br><small>— Walter Bagehot</small>
    </blockquote>
    <blockquote class="quote">
      "Success is not final, failure is not fatal: it is the courage to continue that counts."
      <br><small>— Winston Churchill</small>
    </blockquote>
    <blockquote class="quote">
      "The only way to do great work is to love what you do."
      <br><small>— Steve Jobs</small>
    </blockquote>
    <blockquote class="quote">
      "Education is the most powerful weapon which you can use to change the world."
      <br><small>— Nelson Mandela</small>
    </blockquote>
    <blockquote class="quote">
      "The future belongs to those who believe in the beauty of their dreams."
      <br><small>— Eleanor Roosevelt</small>
    </blockquote>
  </div>
</section>
```

- This section has `id="informatique"` so the nav links can target it.  
- `.section-header` gives a title + description.  
- `.semester-grid` holds four `.semester-card` anchors for each semester page.  
- The `.quotes-container` holds multiple `<blockquote class="quote">` elements. Only the one with the `.active` class is visible at a time. The JavaScript automatically rotates through all quotes every 5 seconds, creating a smooth transition effect.

### 1.3. Maths study block

```html
<section id="maths" class="study-block">
  <div class="section-header">
    <h5>MI-maths</h5>
    <p>Les ressources de chaque semestre pour approfondir les mathématiques.</p>
  </div>
  <div class="semester-grid">
    <a class="semester-card" href="sem1M.html">Semester 1</a>
    <a class="semester-card" href="sem2M.html">Semester 2</a>
    <a class="semester-card" href="sem3M.html">Semester 3</a>
    <a class="semester-card" href="sem4M.html">Semester 4</a>
  </div>
</section>
```

- Mirrors the Informatique section with Maths-specific copy and links.  
- Reuses the same grid and card pattern for consistency.

### 1.4. Student review

```html
<section class="study-block review-block">
  <div class="section-header">
    <h5>Student review</h5>
    <p>Feedback from learners who rely on MI Lab every day.</p>
  </div>
  <div class="review-content">
    <div class="star-rating" role="radiogroup" aria-label="Rating: 5 out of 5 stars">
      <span role="radio" tabindex="0" aria-checked="true" data-value="1">★</span>
      <span role="radio" tabindex="0" aria-checked="true" data-value="2">★</span>
      <span role="radio" tabindex="0" aria-checked="true" data-value="3">★</span>
      <span role="radio" tabindex="0" aria-checked="true" data-value="4">★</span>
      <span role="radio" tabindex="0" aria-checked="true" data-value="5">★</span>
      <span class="sr-only">Five out of five stars</span>
    </div>
    <p class="rating-feedback" aria-live="polite">You rated 5 stars.</p>
    <p class="review-text">
      “MI Lab keeps every module in one place, highlights the must-read notes, and gives me a quick
      feel for what the semester will cover. The layout is calm but motivating.”
    </p>
    <p class="review-author">— Amina, MI Informatique student</p>
  </div>
</section>
```

- The review section still reuses `.study-block`, but `.review-block` now adds a slightly darker tinge to separate it from the semester cards.  
- `.star-rating` now contains five `<span role="radio">` elements, each with `data-value` so the script can update the “active” state. The `.rating-feedback` paragraph mirrors whatever rating the visitor selects and uses `aria-live` so screen readers announce the change.  
- The testimonial text and `.review-author` remain styled to feel supportive.

### 1.5. Contact block

```html
<section id="contact" class="study-block contact-block">
  <div class="section-header">
    <h5>Contact us</h5>
    <p>Need help with a semester or want to share your experience?</p>
  </div>
  <p class="contact-details">
    Email: <a href="mailto:excemple@gmail.com">excemple@gmail.com</a>
  </p>
</section>
```

- The contact block reuses `.section-header` and exposes the email link so visitors can reach out without filling in a form.  
- `id="contact"` can be used for future navigation or linking.

### 1.6. Footer and back-to-top button

```html
<footer class="page-footer">
  <p>@SINFO FSSM · TEAM KRIBBI_ERRAMI</p>
</footer>
<a href="#top" class="back-to-top" aria-label="Back to top of page">
  ↑
</a>
```

- A simple centered footer for credits that matches the dark palette and now carries the `@SINFO FSSM` branding the page currently uses.  
- The `back-to-top` link is a fixed circular button that always sits at the bottom-right corner and jumps back to the `<body id="top">` anchor when clicked.

---

## 2. CSS explanation

Each rule below is copied from `index style.css`. The comments describe the visual effect and how it ties into the HTML above.

### 2.1. Root and base defaults

```css
:root {
  color-scheme: light;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  color: #f9fbff;
  line-height: 1.5;
  min-height: 100vh;
  background-image: linear-gradient(
      135deg,
      rgba(7, 10, 25, 0.85),
      rgba(7, 10, 44, 0.85)
    ),
    url(img.jpg);
  background-repeat: no-repeat;
  background-size: cover;
  background-attachment: fixed;
}
```

- `:root` tells browsers to treat the site as a light theme.  
- `* { box-sizing: border-box; }` ensures padding/borders stay inside width calculations.  
- `body` removes default spacing, selects the font stack, sets readable text color, and overlays a gradient on top of the background image while fixing it to the viewport.

### 2.2. Hero styling

```css
.hero {
  padding: 2rem clamp(1.5rem, 3vw, 4rem);
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.top-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-weight: 600;
}

.nav-links {
  display: flex;
  gap: 1rem;
}

.nav-links a {
  color: #efefef;
  opacity: 0.9;
  transition: opacity 0.2s;
}

.nav-links a:hover {
  opacity: 1;
}

.hero-content {
  max-width: 700px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 0.5rem;
}

.hero-eyebrow {
  letter-spacing: 0.3em;
  text-transform: uppercase;
  font-size: 0.85rem;
  color: #a5f3e1;
}

.hero-content h1 {
  margin: 0;
  font-size: clamp(2.5rem, 4vw, 3.5rem);
}

.hero-subtitle {
  color: #d9e1ff;
  margin: 0;
}

.hero-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.85rem 1.6rem;
  border-radius: 999px;
  font-weight: 600;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
}

.btn.primary {
  background: #00c2a8;
  color: #021022;
  box-shadow: 0 8px 20px rgba(0, 194, 168, 0.35);
}

.btn.ghost {
  border: 1px solid rgba(255, 255, 255, 0.6);
  color: #fff;
}

.btn:hover {
  transform: translateY(-2px);
}
```

- `.hero` uses responsive padding via `clamp()` and stacks the hero content vertically.  
- `.top-nav` spreads the logo and navigation links; `.nav-links` fade links on hover.  
- `.hero-content` keeps text readable through `max-width` and spacing; `.hero-eyebrow` adds uppercase tracking.  
- `.btn` classes provide the CTA pill styling and gentle hover lift.

### 2.3. Main layout and card styles

```css
main {
  max-width: 1100px;
  margin: 0 auto;
  padding: clamp(1.5rem, 3vw, 3rem);
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.study-block {
  background: rgba(13, 19, 40, 0.7);
  border-radius: 1.25rem;
  padding: clamp(1.5rem, 2.5vw, 2.5rem);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.section-header h5 {
  margin: 0;
  font-size: 1.8rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.section-header p {
  margin: 0.5rem 0 1.25rem;
  color: #b4c9ff;
}

.semester-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.semester-card {
  background: rgba(255, 255, 255, 0.9);
  color: #111;
  border-radius: 0.85rem;
  padding: 1.25rem;
  text-align: center;
  font-weight: 600;
  letter-spacing: 0.05em;
  border: 1px solid transparent;
  transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
  text-transform: capitalize;
  text-decoration: none;
}

.semester-card:hover {
  transform: translateY(-4px);
  border-color: #00c2a8;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.2);
}
```

- `main` centers the content area and spaces sections vertically.  
- `.study-block` gives each section a frosted-glass card with padding, rounded corners, and shadow.  
- `.semester-grid` auto-fits cards while respecting a minimum width.  
-- `.semester-card` ensures anchors look like buttons; the new `text-decoration: none` removes the default underline, so cards read as blocks. Hover adds vertical lift, border color, and shadow for feedback.

### 2.4. Review and contact styling

```css
.review-block {
  background: rgba(7, 10, 25, 0.65);
}

.review-content {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.star-rating {
  display: flex;
  gap: 0.25rem;
  font-size: 1.6rem;
}

.star-rating span {
  cursor: pointer;
  color: rgba(255, 255, 255, 0.45);
  transition: color 0.2s;
}

.star-rating span.hover,
.star-rating span.active {
  color: #facc15;
}

.rating-feedback {
  margin: 0;
  font-size: 0.95rem;
  color: #dff3ff;
}

.review-text {
  margin: 0;
  color: #e0ecff;
}

.review-author {
  margin: 0;
  font-style: italic;
  color: #a7bdff;
}

.contact-block {
  background: rgba(7, 10, 25, 0.65);
}

.contact-details {
  margin: 0;
  font-size: 1.1rem;
  color: #dff3ff;
}

.contact-details a {
  color: #00c2a8;
  text-decoration: none;
}

.contact-details a:hover {
  text-decoration: underline;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}
```

- `.review-block` and `.contact-block` use the same tinted surface while `.review-content` stacks the stars, feedback, and quote.  
- `.star-rating span` defaults to a dimmed white color, then lights up when it has `.hover` (preview) or `.active` (selected) so the JavaScript can animate rating changes without changing the DOM.  
- `.rating-feedback` shows the textual outcome of the current rating thanks to `aria-live`, and `.contact-details a` exposes the mailto link for `excemple@gmail.com` while underlining only on hover.  

### 2.5. Rotating quotes, footer and back-to-top

```css
.quotes-container {
  position: relative;
  margin: 2rem 0 0;
  min-height: 120px;
}

blockquote {
  margin: 0;
  padding: 1.5rem;
  border-left: 4px solid #00c2a8;
  color: #e6f1ff;
  font-size: 1.1rem;
  background: rgba(255, 255, 255, 0.05);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  opacity: 0;
  transition: opacity 0.8s ease-in-out;
}

blockquote.active {
  opacity: 1;
  position: relative;
}

blockquote small {
  display: block;
  margin-top: 0.75rem;
  color: #a7bdff;
}

.page-footer {
  text-align: center;
  padding: 1.5rem 0 2rem;
  font-size: 0.95rem;
  color: #d7e2ff;
}

.back-to-top {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
  width: 2.75rem;
  height: 2.75rem;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  color: #021022;
  background: #00c2a8;
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.35);
  text-decoration: none;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
}

.back-to-top:hover {
  transform: translateY(-3px);
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.45);
  background: #00e0bf;
}
```

- `.quotes-container` is a relative-positioned container with a minimum height to prevent layout shifts when quotes change. It holds all the quote elements stacked on top of each other.  
- Each `blockquote` is absolutely positioned within the container, so they all occupy the same space. By default, they have `opacity: 0` (invisible). The `transition: opacity 0.8s ease-in-out` creates a smooth fade effect when quotes change.  
- `blockquote.active` has `opacity: 1` (fully visible) and `position: relative` so it takes up space in the document flow, preventing the container from collapsing.  
- `blockquote small` spaces and colors the attribution.  
- `.page-footer` centers the text and keeps a muted color, and `.back-to-top` defines the fixed circular button that always stays visible and scrolls the page back to the top anchor.

### 2.6. Responsive adjustments

```css
@media screen and (max-width: 768px) {
  .top-nav {
    flex-direction: column;
    gap: 0.5rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: flex-start;
  }

  .semester-grid {
    grid-template-columns: 1fr;
  }
}
```

- At screen widths below 768px, `.top-nav` stacks vertically, hero buttons become a column for easier taps, and the semester grid collapses to a single column to keep cards large enough to read and tap.

---

## 3. JavaScript functionality

The `Script.js` file contains three main parts:

### 3.1. Loading screen

```javascript
window.addEventListener('load', function() {
  var loadingScreen = document.getElementById('loading-screen');
  if (loadingScreen) {
    setTimeout(function() {
      loadingScreen.style.opacity = '0';
      setTimeout(function() {
        loadingScreen.style.display = 'none';
      }, 500);
    }, 800);
  }
});
```

- `window.addEventListener('load', ...)` waits for the entire page (including images) to finish loading.  
- It finds the loading screen element by its ID.  
- After 800 milliseconds, it fades out the loading screen by setting `opacity` to 0.  
- After another 500 milliseconds (allowing the fade animation to complete), it hides the element completely by setting `display` to 'none'.

### 3.2. Interactive star rating

```javascript
document.addEventListener('DOMContentLoaded', function() {
  var ratingContainer = document.querySelector('.star-rating');
  var feedbackText = document.querySelector('.rating-feedback');
  var allStars = ratingContainer.querySelectorAll('[data-value]');
  var selectedRating = 5;
  
  function updateStarDisplay(rating, isPreview) {
    for (var i = 0; i < allStars.length; i++) {
      var star = allStars[i];
      var starValue = Number(star.getAttribute('data-value'));
      var shouldHighlight = starValue <= rating;
      
      if (isPreview && shouldHighlight) {
        star.classList.add('hover');
      } else if (!isPreview && shouldHighlight) {
        star.classList.add('active');
      } else {
        star.classList.remove('active');
        star.classList.remove('hover');
      }
    }
  }
  
  // Add event listeners for mouse and keyboard interactions
  // ... (full code in Script.js)
});
```

- `document.addEventListener('DOMContentLoaded', ...)` runs when the HTML is ready (before images finish loading).  
- It finds the star rating container, feedback text, and all star elements.  
- `selectedRating` keeps track of the user's chosen rating (starts at 5).  
- `updateStarDisplay()` adds or removes the `.hover` class when previewing, and the `.active` class when selecting.  
- Event listeners handle mouse hover, click, keyboard focus, and keyboard selection (Enter/Space).  
- The feedback text and `aria-label` update to announce the rating to screen readers.

### 3.3. Rotating quotes

```javascript
document.addEventListener('DOMContentLoaded', function() {
  var allQuotes = document.querySelectorAll('.quote');
  var currentQuoteIndex = 0;
  
  function showQuote(index) {
    for (var i = 0; i < allQuotes.length; i++) {
      allQuotes[i].classList.remove('active');
    }
    if (allQuotes[index]) {
      allQuotes[index].classList.add('active');
    }
  }
  
  function nextQuote() {
    currentQuoteIndex = currentQuoteIndex + 1;
    if (currentQuoteIndex >= allQuotes.length) {
      currentQuoteIndex = 0;
    }
    showQuote(currentQuoteIndex);
  }
  
  setInterval(nextQuote, 5000);
  showQuote(0);
});
```

- Finds all elements with the `.quote` class.  
- `currentQuoteIndex` tracks which quote is currently visible (starts at 0, the first quote).  
- `showQuote(index)` removes the `.active` class from all quotes, then adds it to the quote at the specified index. The CSS transition handles the smooth fade effect.  
- `nextQuote()` increments the index, and if it reaches the end, it loops back to 0.  
- `setInterval(nextQuote, 5000)` calls `nextQuote()` every 5000 milliseconds (5 seconds) to automatically rotate through quotes.  
- `showQuote(0)` displays the first quote immediately when the page loads.

## 4. Learning tips

1. Open `index.html` in a browser and inspect each class to see how it matches the CSS selectors above.  
2. Edit the text inside a `.semester-card` and refresh to see the hover transition and border color updates instantly.  
3. Add more paragraphs to `.section-header` to experiment with vertical spacing and text color.  
4. Click, hover or keyboard-navigate the stars to watch the script toggle `.active`/`.hover` classes and update the feedback line.  
5. Watch the quotes section - you'll see quotes automatically change every 5 seconds with a smooth fade transition. Try adding more quotes to the HTML and they'll automatically be included in the rotation.

Keep this document updated for every future change: document the HTML markup, show the CSS rule, explain its visual effect, and point out how you can verify it in the browser.

---

## 5. Semester pages structure

All semester pages (semester1.html through semester4.html for MI Informatique, and sem1M.html through sem4M.html for MI Maths) follow the same structure and reuse the `index style.css` file. This ensures a consistent design across the entire site.

### 5.1. Semester page HTML structure

```html
<body id="top">
  <header class="hero">
    <div class="hero-content">
      <p class="hero-eyebrow">MI Informatique</p>
      <h1>Semester 1</h1>
      <p class="hero-subtitle">
        Découvrez tous les modules et ressources du premier semestre.
      </p>
      <div class="hero-actions">
        <a class="btn" href="index.html">Retour à l'accueil</a>
      </div>
    </div>
  </header>

  <main>
    <section class="study-block">
      <div class="section-header">
        <h5>Modules</h5>
        <p>Cliquez sur un module pour accéder à ses ressources.</p>
      </div>
      <div class="semester-grid">
        <a href="..." class="semester-card">Module Name</a>
        ...
      </div>
    </section>
  </main>

  <footer class="page-footer">
    <p>@SINFO FSSM · TEAM KRIBBI_ERRAMI</p>
  </footer>

  <a href="#top" class="back-to-top" aria-label="Back to top of page">↑</a>
</body>
```

- The hero section displays the track (MI Informatique or MI Maths), semester number, and a back button to return to the index page.
- The main content area contains a single `.study-block` section that lists all modules for that semester.
- Modules are displayed in a `.semester-grid` using `.semester-card` styling, making them visually consistent with the semester cards on the index page.
- Each module card links directly to its resources (Google Drive folders or YouTube playlists).
- The footer and back-to-top button match the index page exactly.

### 5.2. Semester page CSS

All semester pages use the same `index style.css` file, so they automatically inherit:

- The same background gradient and image overlay
- The same hero styling with centered content
- The same `.study-block` card appearance (frosted glass effect)
- The same `.semester-card` styling for module links
- The same footer and back-to-top button styling
- The same responsive behavior on mobile devices

This means any updates to `index style.css` will automatically apply to all semester pages, keeping the entire site consistent.

### 5.3. Differences between pages

The only differences between semester pages are:

- **Hero eyebrow text**: "MI Informatique" for semester1-4.html, "MI Maths" for sem1M-4M.html
- **Hero title**: The semester number (1, 2, 3, or 4)
- **Module links and names**: Each semester has different modules with different Google Drive/YouTube links

All other HTML structure, CSS classes, and styling remain identical across all pages.

