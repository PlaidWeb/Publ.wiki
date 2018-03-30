## Image renditions

### Markdown tags

What tags do we support? Obvious ones are:

* `{image}` - render a single image with a `src` and `srcset` attribute; per-image attributes should have overrides for target size, cropping, etc.
* `{lightbox}` - render multiple image thumbnails with `src`, `srcset`, and the necessary scaffolding for [lightbox](http://lokeshdhakar.com/projects/lightbox2/); lightbox-level and per-image attributes for sizing as well (and maybe grid positioning stuff?)
* `{image_src}`, `{image_srcset}` - provide just the `src` and `srcset` attributes for the `{image}` tag, for use in CSS or whatever

### Markdown configuration 

How do we pass the default configuration into the template? This gets messier; do we want to make the Markdown filter part of the template itself? If so we can pass configuration through that. This also lets us make better choices about when to do the Markdown conversion, as well as allowing multiple renditions per template for whatever reason (not that I see a need for it but who knows!)

For example, a template could look like:

```
<div class="content" id="entry{{entry.id}}">
{% if entry.body %}
{{ entry.body(minWidth=480,maxWidth=960) | safe }}
{% endif %}
{% if entry.more %}
{{ entry.more(minWidth=480,maxWidth=960) | safe }}
{% endif %}
```

and then the 'body' and 'more' properties would be functions that do the formatting appropriate to the underlying markup (so plain HTML would just return the actual text, Markdown would return the Markdown-formatted text, etc.).

The Jinja2 `safe` filter still remains external because for some templates it still makes sense to escape out characters (for example, Atom feeds prefer that over CDATA segments).