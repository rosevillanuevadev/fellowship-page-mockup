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

`wordpress-code-editor.html` is the WordPress version: one Custom HTML block, ready for the page's Code editor. It leaves out the mockup's top bar, footer menu, ribbon, and `noindex`, since the site's own header and footer already show on the page.

1. Pages > Empire Development Fellowship > Edit.
2. Options (three dots, top right) > Code editor.
3. Select everything, delete it, and paste the whole file.
4. Exit the code editor and Save. The old version stays in Revisions if it's ever needed.

Notes:
- Paste it while signed in as an administrator. Other roles can have the styles and the structured data stripped out on save.
- The block hides the template's page title on this page only, so the hero title is the one H1.
- It stretches itself to full width inside the theme's 800px content column.
- Text edits happen in the code. Rebuilding it in native blocks would make it editable visually, but less exact.
- The page title, meta description, and social preview can't go in page content. They need an SEO plugin (none is installed now):
  - Title: Empire Development Fellowship | Learn Real Estate Development
  - Description: 8-week live virtual fellowship led by Camille Allen, Mom the Builder®. Learn land, zoning, permitting, and construction. Founding Cohort starts March 2027.

## Open items

- A social preview image (1200 x 630). The logo is the placeholder.
- The application form says the fellowship is "designed for women." The page doesn't say that. Worth deciding which is right, since it changes who the page is written for.
- seemombuild.com/fellowship shows "page not found." A redirect to this page would help anyone typing the short link.
