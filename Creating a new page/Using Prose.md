Prose is a service that adds a layer of sense to GitHub for non-programmers. It gives the feel of blogging software admin—or, in our case, a petitions CMS.

## Icons in Prose

- ![][p0] Edit icon
- ![][p1] Preview icon
- ![][p2] Meta icon
- ![][p3] Save icon (with unsaved changes)
- ![][p4] Insert image icon

## Creating a new petition

Navigate to [the new post page][a1] in Prose to start your new page. The first thing you want to do is give your page a title. To start with the intention was to sort that directory by year for easier long-term maintentance, but really the sky is the limit. An example of a filename would be `site/_petitions/2016/dammit-verizon.md`.

The next step is to add all your metadata. On the right side of the prose window is an icon that will allow you to input information about your page. It's the Meta icon pictured above. Some directories my not have any predetermined meta fields, just a big text box labeled "Raw metadata". You can learn about what you can use that for on the [jekyll front matter docs][01].

Other directores in prose, however, will have loads of fields under meta data. Petitions had 18 last time I checked. These are there to give you as much control as is possible over your page, while still offering the support of a template.

Once all the metadata is collected, you can get to writing! Click the Edit icon (pictured above) and get to work. This field accepts [Markdown][a6] text, which it will parse into HTML. There's a lot one can do with Markdown, and even more with our _version_ of Markdown, called kramdown. Check [the syntax][a6] if you want to reproduce some trick your desktop publishing software does.

As you're typing you may notice that the save icon to the right gains a blue dot in the top right corner. That indicates that you have unsaved changes on the page. You can save your work as often as you choose, but it's important to leave a message for the future every time you do. These messages are called "commit" messages. They should be descriptive and clear, e.g. "Net neutrality Verizon petition, first commit" or "Editing civil liberties section on privacy policy". Ideally a good commit message is fewer than 50 characters.

After committing, check back on your page within Prose to make certain there is a "published" green checkbox like this one: ![][p5]

[00]: http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/2016
[01]: http://jekyllrb.com/docs/frontmatter/
[p0]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-edit.png
[p1]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-preview.png
[p2]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-meta.png
[p3]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-unsaved.png
[p4]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-image.png
[p5]: https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/prose-published.png
[a1]: http://prose.io/#fightforthefuture/fightforthefuture.github.io/new/production/site/_petitions/2016
[a6]: http://kramdown.gettalong.org/syntax.html

***

##### footnotes

1. <a id="fn1"></a>A slug is a part of a URL which identifies a particular page on a website in a form readable by users. The whole thing is lowercased, punctuation and articles are removed, and spaces are turned into hyphens `-`. An example of a title being turned into a slug in this case would be "Joan Q. Public" becoming `joan-q-public`.<a href="#fn1-link">↩</a>
2. <a id="fn2"></a>Your tag, when looking through Mothership, will be `p2p-` folowed by your slug. So, if my title is "Joan", my tag would be `p2p-joan` If you wish to use your tag on pages other than your own, you can do that too. Take a look at the URL you wish to share: If it has a question mark in it, append `&tag=` followed by your tag. If it doesn't have a question mark in it, append `?tag=` followed by your tag.<a href="#fn2-link">↩</a>
