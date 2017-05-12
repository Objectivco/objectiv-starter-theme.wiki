We have some custom macros for working with common elements in the theme.
## Responsive Images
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
