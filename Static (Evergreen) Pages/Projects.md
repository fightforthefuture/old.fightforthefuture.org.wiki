Projects live both on their own page (<https://fightforthefuture.org/projects/>) as well as the homepage.

![Sample project](https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/sanmpe-project.png)  
_an example of a project “tile”_

## Adding new projects

Adding new content to the homepage can be done by editing the `site/_data/homepage.yml` file. To add a project, find `fftf:` or `fftfef:`, whichever is applicable. A new project should look like this does below:

```yaml
  - id: faxbigbrother
    fire: true
    url: https://wwwfaxbigbrother.com/
    image: 'homepage/images/projects/fax.png'
    title: '#FaxBigBrother to stop CISA'
    description: 'Congress is stuck in 1984, so we helped Internet users generate 6 million faxes to stop the worst spying bill yet.'
```

| Option      | Type   |                                                    |
| :---------: | :----: | :------------------------------------------------- |
| id          | string | should be one word, no spaces                      |
| fire        | boolean| optional. true if it gets the little fire graphic. |
| url         | string | link to project.                                   |
| image       | string | path, without domain, to image                     |
| title       | string |                                                    |
| description | string | should be kept to one paragraph                    |

## Adding to “Other Links”

Under the `otherLinks:` section for Fight for the Future links, and `otherLinksc3:` for Center for Rights, links require the url, as well as the text of the link itself.

```yml
  - text: Defund the NSA
    url: http://DefundTheNsa.com
```
