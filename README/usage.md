Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-clipboard
```

and have the pages render `head/css` of [module-css-bundler](https://github.com/faetools/module-css-bundler) and `footer/js` of [module-js-bundler](https://github.com/faetools/module-js-bundler), as the [example site](exampleSite/layouts/_default/baseof.html) does. The buttons then appear by themselves.

- Code of up to five characters gets no button.
- A `$ ` at the start of a line is left out of what is copied, so that a visitor can paste a command as it is.
