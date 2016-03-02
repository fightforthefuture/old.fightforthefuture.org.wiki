## Adding press coverage

The press page is automatically generated from a list in `sites/_data/press.yml`. All the links are sorted by campaign first—i.e. Net Neutrality, SOPA, etc. Once you’ve found your campaign, you can create a new link by duplicating the sample below (or any sample in the document really) and replacing the `title:`, `date:`, `publication:`, and `link:` lines.

```yml
    - title: 'Not Everyone Thinks T-Mobile’s ‘Binge On’ Streaming Is a Good Idea'
      date: 2015-11-13
      publication: NBC News
      link: http://www.nbcnews.com/tech/mobile/not-everyone-thinks-t-mobiles-binge-streaming-good-idea-n461066
```

**If you wish to add a new campaign to the press page**, you’ll be adding a whole new section at the top of the document. The line labeled `campaign:` should be all lower-case, with no spaces. A sort of identifier for it. `pretty:` will be the actual heading on the press page. Under `coverage:` is where you’ll add the rest of your links. Attempting to add a new campaign without any links to go with it will break the page, so please avoid that.

```yml
- campaign: 'nn'
  pretty: 'Net Neutrality'
  coverage:
    - title: 'Not Everyone Thinks T-Mobile’s ‘Binge On’ Streaming Is a Good Idea'
      date: 2015-11-13
      publication: NBC News
      link: http://www.nbcnews.com/tech/mobile/not-everyone-thinks-t-mobiles-binge-streaming-good-idea-n461066
```
