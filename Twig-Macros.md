We have some custom macros for working with common elements in the theme.
## Class Attr
```twig
{% import '_macros/_classAttr.twig' as m_classAttr %}
{{m_classAttr.classAttr('className')}}
```

## Responsive Images
**Fixed Width**
```twig
{% import '_macros/_img.twig' as m_img %}
{{m_img.fixed(imageId, {alt: 'post thumbnail', class: 'fixed'})}}
```

**Responsive Width**
```twig
{% import '_macros/_img.twig' as m_img %}
{{m_img.responsive(imageId, {alt: 'post thumbnail', class: 'responsive'})}}
```

## SVG Icons
```twig
{% import '_macros/_svg.twig' as m_svg %}
{{m_svg.svg({icon: 'facebook-square', title: 'Facebook', desc: 'Facebook Icon'})}}
```

**Output**
```html
<svg class="icon icon-facebook-square" aria-hidden="true" role="img">
    <title>Facebook</title>
    <desc>Facebook Icon</desc>
    <use xlink:href="#icon-facebook-square"></use>
</svg>
```
