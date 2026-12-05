# USC Product Challenge: splash page

A one-page site for recruiting industry partners (kickoff panelists, mentors, judges) for
the Greif Center's Spring 2027 USC Product Challenge. It's static, with no build step and no dependencies.

```
index.html          The whole site: full-screen splash plus a "Details" panel (<dialog>)
assets/img/         hero.jpg, table.jpg (Unsplash, free license), USC Marshall + Greif logos
```

`index.html#details` opens the page with the details panel already open. It's handy for emails.

## Editing

- **Contact address.** Set `CONTACT` near the bottom of `index.html`. Every "Get involved" button
  becomes a mailto with the subject prefilled. If it's empty, the buttons just open the details panel.
- **Source of truth for content.** Dan's one-pager (`USC_Product_Challenge_One_Pager.pdf`). Kept off
  the page on purpose: gift amounts and donor terms, and everything the one-pager marks TBC (team size,
  participant numbers, venue, panelist names, prize amounts).
- **Design brief.** Incredibly simple and chic. Big, bold imagery, very little on the landing view,
  and everything else behind "Details". USC Marshall and Greif branding. Don't add sections to the splash.

## Preview

```
python3 -m http.server 8898    # then open http://localhost:8898
```
