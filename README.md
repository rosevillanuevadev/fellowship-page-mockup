# Empire Development Fellowship: page mockup

Redesign mockup of https://www.seemombuild.com/empire-development-fellowship/ for review. Not the live page.

Preview: https://rosevillanuevadev.github.io/fellowship-page-mockup/

Uses the page's current content, prices, and dates, in the site's brand (Mom the Builder green, Merriweather and Poppins).

## What changed, and why

For people deciding whether to apply:
- Dates, the deadline, the format, and the price now sit at the top. Before, they were spread down the page.
- "Apply now" appears in the header, the hero, under each payment option, after the steps, and at the end. On phones it stays pinned to the bottom of the screen.
- "Free to apply. You pay only if you're accepted." removes the biggest worry before someone clicks Apply.
- Tuition is shown as two side-by-side choices: pay in full ($2,197, save $300) or the payment plan ($300 deposit, then 3 payments of $733). The shared benefits are listed once below them.
- A "From land to livable" path shows what the fellowship covers at a glance.
- A short FAQ answers the common questions (dates, cost, deposit, experience, format, contact).
- The site's main menu (Home, Become, Build, Beyond, Lock In) sits in the footer, so the top of the page stays focused on applying.
- The instructor section shows Camille's photo (the garden photo already on the seemombuild.com homepage, DSC_2828, so it's in the WordPress media library).

For search:
- A title and meta description that use the words people search for (real estate development, land, zoning, permitting, construction).
- A social preview (what shows when the link is shared on Facebook, LinkedIn, or in a text).
- Structured data that tells Google this is an 8-week online program, with its start date, application deadline, tuition, and FAQ.
- One H1, with clear section headings below it.

## Moving it into WordPress

`wordpress-code-editor.html` is the WordPress version: one Custom HTML block for a page-specific template in the Site Editor. It's the whole page, slim header and footer menu included, without the mockup ribbon and `noindex`. The template holds nothing else (no theme header, title, or footer block).

1. Site Editor > Templates > the template for this page.
2. Options (three dots, top right) > Code editor.
3. Select everything, delete it, and paste the whole file.
4. Exit the code editor and Save.

Using the Custom HTML block's tabs instead:
- HTML tab: `wp-tab-html.html` (the page, plus the Google data at the bottom, which is data, not code to run)
- CSS tab: `wp-tab-css.css`
- JS tab: leave empty

Notes:
- Paste it while signed in as an administrator. Other roles can have the styles and the structured data stripped out on save.
- The page shows the template, not the page's own content, so text edits happen in the template.
- The fonts load from Google Fonts, because the theme's own font files don't load (broken path in the theme).
- The footer menu links are typed in. If the site menu changes, update them here too.
- Text edits happen in the code. Rebuilding it in native blocks would make it editable visually, but less exact.
- The page title, meta description, and social preview can't go in page content. They need an SEO plugin (none is installed now):
  - Title: Empire Development Fellowship | Learn Real Estate Development
  - Description: 8-week live virtual fellowship led by Camille Allen, Mom the Builder®. Learn land, zoning, permitting, and construction. Founding Cohort starts March 2027.

## Open items

- A social preview image (1200 x 630). The logo is the placeholder.
- The application form says the fellowship is "designed for women." The page doesn't say that. Worth deciding which is right, since it changes who the page is written for.
- seemombuild.com/fellowship shows "page not found." A redirect to this page would help anyone typing the short link.
