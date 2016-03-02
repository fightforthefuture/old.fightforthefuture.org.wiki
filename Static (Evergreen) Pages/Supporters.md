Editing the major supporters page is easy! To change the page:

1. Using the Github website, upload any avatar images you need to [this folder](https://github.com/fightforthefuture/fightforthefuture.github.io/tree/production/site/img/page/supporters/avatars). Avatar images should be square-cropped and not too large. Keep in mind that capitalization matters.

2. Using the Github website (or your editor of choice) edit the [markdown file for the Major Supporters page](https://github.com/fightforthefuture/fightforthefuture.github.io/blob/production/site/_static_pages/supporters.md), adding or removing any supporters to any of the sections you want. Keep in mind that the formatting needs to be consistent with the other entries on the page.

3. Wait a few minutes for your changes to deploy!


## Formatting tips

### Foundations, Rebels, Fundraisers, Past Supporters

```markdown
  * [![Proteus Fund](/img/page/supporters/avatars/proteus.png) Proteus Fund](http://www.proteusfund.org/)
```

The above may be a little confusing to someone new to markdown. To explain the first seven characters…

- `  ` two spaces denote that this should be included in the section above
- `* ` an asterisk represents a list item
- `[` the left bracket communicates the beginning of a link
- `![` a left bracket proceeded by an exclamation point (or “bang”) is the beginning of an image

As such, `![Proteus Fund](/img/page/supporters/avatars/proteus.png)]` represents an image with alt text of “Proteus Fund”. It is followed by the text “Proteus Fund” and the link tag is closed.

### Gamechangers, Pioneers, Heroes, Defenders, In-kind Donations

```markdown
  ![Private Internet Access](/img/page/supporters/avatars/pia.jpg)
  : ### [Private Internet Access](https://privateinternetaccess.com)

    PIA offers a affordable, no-log VPN that unblocks censored websites and protects your privacy. We use it ourselves, and we're proud to have their support!

---
```

1. Image
2. Third-level heading, proceeded by a colon and a space `: `
3. Description
4. Horizontal rule `---`

Don’t forget to indent lines 1-2 with two spaces, and the description with four!
