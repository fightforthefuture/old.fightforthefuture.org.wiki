The homepage has several moving parts, and you _may_ need to request the help of a programmer to make changes. The good news is that there are two pretty straightforward sets of changes open to anyone.

## Adding, removing, and changing projects

Any additions or changes to the projects on either the home page or the projects page are described in detail at [[Projects]].

## Adding to featured press on homepage

The home page has two different categories of link under the `featuredpress:` section of `_data/homepage.yml`.

### Pull quotes

`detail:` refers to the pull-quote-like coverage we have singled out. The page itself is only set up for three different quotes, so make sure to remove one when you’re editing. Those sections require the quote itself and the title of the publication.

```yml
    - quote: This movement started from somewhere. The group behind the largest online protest in history is Fight for the Future, which began in October.
      publication: San Francisco Chronicle
      link: http://www.sfgate.com/news/article/The-Largest-Online-Protest-In-History-Started-Here-2629811.php
```

### Logos

`list:` refers to the grid of logos which all link back to specific pieces about Fight for the Future. When adding a new publication, you also must add a `.png` file of the same name (no spaces, all lowercase) in [the `img/page/homepage/publications` folder](https://github.com/fightforthefuture/fightforthefuture.github.io/upload/site/img/page/homepage/publications).

```yml
    - url: http://edition.cnn.com/2012/05/29/tech/web/internet-defense-league/
      publication: CNN
```
