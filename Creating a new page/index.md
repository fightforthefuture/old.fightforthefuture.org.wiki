To create a new page, create a new file in the `_posts` with a filename in the following format: `YYYY-MM-DD-my-desired-url.md`. You can create HTML or Markdown format files. In order to be processed into a web page, the software requires some content at the top of the page known as “front matter”. In its simplest form, front matter looks like this:

```yml
---
layout: none
---
```

It’s made up of a line with three hyphens `---`, followed by a list of options and values for those options, one on each line, followed by another line with three hyphens. The front matter above will generate the code on the page without any additional template.

An example of more complex front matter can be seen on the Go Daddy page:

```yml
---
layout: core-only
title: Boycott GoDaddy Over Their Support of SOPA & PIPA
description: Pledge to transfer your domains from GoDaddy in response to their support of SOPA & PIPA.
share:
  title: "GoDaddy Supports SOPA & PIPA. I Won't Support Them."
  image: godaddy.png
  width: 428
  height: 397
  tweet: "GoDaddy supports #SOPA & #PIPA, so I'm not supporting them. I'm transferring my domains. So should you. #BoycottGoDaddy"
class: no-doctype envelope-petition
---
```

For more information on creating new posts, check out the [Jekyll documentation](http://jekyllrb.com/docs/posts/)

