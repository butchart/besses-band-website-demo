# Besses o’ th’ Barn Band website

A lightweight, static, seven-page website. No JavaScript, framework, build step or backend required.

## Preview locally
Open `index.html` in your browser. Use the top navigation to move between pages.

## Publish on GitHub Pages
1. Create a **public** GitHub repository, for example `besses-band-website`.
2. Upload **all the files and the images folder contents** from this website folder into the repository root. Do not upload only the ZIP file.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**. Select **main** and **/(root)**, then **Save**.
5. GitHub will show the published URL when deployment completes. You can add a custom domain later.

GitHub documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Update events
Edit `events.html`. Find the `<div class="empty-state">` block and replace it with one or more event rows like this:

    <article class="event-row">
      <div class="event-date">15 MAY</div>
      <div><h3>Concert title</h3><p>Venue · 7:30pm</p></div>
      <a class="text-link" href="https://example.com/tickets">Tickets ↗</a>
    </article>

Change the date, concert title, venue, time and ticket URL. Copy the whole row for additional events. In `index.html`, replace the same coming-soon block with the first few confirmed events. Do not publish placeholder dates or example ticket URLs.

## Update vacancies
Edit `vacancies.html` and `index.html`. Find the `<article class="card">` blocks in the vacancies section. Change the heading and section text, or copy/remove a card. Keep both pages in sync.

## Add band members
Edit `band.html`. Each instrument section has a `<div class="profiles">` containing a sample profile. Replace the name and position. Copy the entire `<article class="profile">` block for additional people.

To add a photograph, save it to `images/` (for example `jane-smith.jpg`) and replace:

    <div class="portrait">Photo to add</div>

with:

    <div class="portrait"><img src="images/jane-smith.jpg" alt="Jane Smith"></div>

Repeat in `committee.html` for committee members. The same person can appear on both pages. Only publish member photographs with permission.

## Logo
The supplied low-resolution crest has been cleaned and saved as `images/logo.png` with a transparent background. The original was small, so fine details may look soft at large sizes. Replace this file with a higher-resolution transparent version later if one becomes available.

## Update contact details
Search for `enquiries@bessesothbarnband1818.com` or the Facebook URL in the HTML files. Tony Rodgers is named as the playing-vacancy contact. The email address is a mailto link, not a form, so it works without a server.

## Design
All shared colours, spacing and typography are in `style.css`. Black #111111, red #a52c37 and gold #d4b579.

## Before going live
- Confirm current vacancies and committee roles.
- Add the official transparent logo.
- Add member names and consented photographs.
- Replace the events coming-soon message once dates are confirmed.
- Test all email and ticket links.

## Rehearsal room and map
The address is 2 Moss Lane, Whitefield, Manchester M45 6HG. The directions buttons use the supplied Google Maps share link: https://share.google/igmXgqVEaNYDyaEfh . Update that URL in `index.html`, `contact.html` and the other page footers if it changes.
