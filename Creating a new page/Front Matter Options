### All posts/pages

| Option      | Type    |  Possible values                | Notes                                                    |
| :---------: | :-----: | :------------------------------ | :------------------------------------------------------- |
| layout      | string  | any filename in `site/_layouts` | _required_ remove `.html` from value                     |
| title       | string  |                                 | If absent, uses title-cased file name less date          |
| description | string  |                                 | Important—used by search engines, twitter, facebook      |
| permalink   | string  |                                 | If page URL should be anything other than its file name  |
| date        | string  |                                 | CSS class added to classlist on body element             |
| class       | string  |                                 | CSS class added to classlist on body element             |
| evergreen   | boolean | true or false                   | True if this is a page that will be referenced long-term |
| share       | object  | See [share][21] table below     |                                                          |
| categories  | array   |                                 | Use 'disallowed' to hide from search engines             |
| changefreq  | string  | See [sitemap changefreq][20]    | Use 'never' for archived pages. Don't use 'always'.      |

### Using “default” layout

Boolean options are assumed to be false when excluded.

| Option        | Type    | Values        | Note                                                             |
| :-----------: | :-----: | :------------ | :--------------------------------------------------------------- |
| header        | boolean | true or false | Determines presence of 160px fftf logo in addition to donate ask |
| footer-topper | boolean | true or false | Determines presence of additional links above footer             |

### Share object

| Option |  Type   | Notes                                                                     |
| :----: | :-----: | :------------------------------------------------------------------------ |
| title  | string  | Can differ from page title. Shows up for twitter & facebook shares.       |
| image  | string  | Filename of a share image that exists in `site/img/share/`                |
| width  | integer | Width of share image. Should be ≥ 1200                                    |
| height | integer | Height of share image. Should be ≥ 630                                    |
| tweet  | string  | Text for default tweet. Should be ≤ 115 characters (url will be appended) |


#### Example `share` object

```yml
share:
  title: "Enjoying your internet freedom? Say thanks by donating today."
  image: fftf-share.jpg
  width: 1400
  height: 553
  tweet: "I just donated to @fightfortheftr, and you should too. Do your part to keep the internet free & open for all."
```

[20]: http://www.sitemaps.org/protocol.html#xmlTagDefinitions
[21]: #share-object
