### `{% readmore %}` tag

To be used in situations where some text is hidden with a jump. For example,

![Learn more…](https://raw.githubusercontent.com/fightforthefuture/fightforthefuture.github.io/production/site/img/documentation/readmore.png)

Intended usage:

```liquid
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis a velit nisl. Cras ex velit, semper a bibendum in, suscipit eget sem. Donec maximus enim ut rutrum pellentesque. Morbi ut magna quis dui maximus dignissim in vitae tellus. Fusce id laoreet arcu, eu iaculis dolor. Phasellus augue ex, aliquet vel consectetur et, lacinia at dui. Duis justo nunc, cursus ut lacus nec, rhoncus varius arcu. Duis in pharetra velit.

{% readmore Teaser Text %}
In eget diam varius, sodales turpis vitae, egestas nunc. Cras nec lacus mi. Curabitur in libero ipsum. Curabitur at lorem sed arcu egestas venenatis quis ut purus. Cras pharetra libero at mi rhoncus ultrices. Donec elementum rutrum risus sed vulputate. Aliquam rutrum lectus dolor, at varius ante elementum eu. Praesent tincidunt quam eu orci bibendum sagittis porttitor sed ante.

Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nulla vehicula est quis lectus laoreet, eu egestas libero dignissim. Morbi lacinia fermentum imperdiet. Duis auctor tortor quis diam egestas, eu tempus dolor convallis. Nullam erat metus, lobortis a leo ac, convallis tincidunt ipsum. Sed sed pellentesque quam. {% endreadmore %}
```

`Teaser Text` might be “Read more…” or “Learn More” (no quotation marks necessary) or whatever you wish. The text starting with `In eget diam…` above would be the entirety of the text meant to be hidden after a “read more” link.

