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

## Adding to featured press on homepage

The home page has two different categories of link under the `featuredpress:` section of `site/_data/homepage.yml`. `detail:` refers to the pull-quote-like coverage we have singled out. The page itself is only set up for three different quotes, so please make sure to remove one when you’re editing. Those sections require the quote itself and the title of the publication.

```yml
    - quote: This movement started from somewhere. The group behind the largest online protest in history is Fight for the Future, which began in October.
      publication: San Francisco Chronicle
      link: http://www.sfgate.com/news/article/The-Largest-Online-Protest-In-History-Started-Here-2629811.php
```

```yml
    - url: http://edition.cnn.com/2012/05/29/tech/web/internet-defense-league/
      publication: CNN
```
