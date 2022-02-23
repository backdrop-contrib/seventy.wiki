Open the file `css/skin-seventy.css`, and add your CSS definitions.

## Examples from README

### Override Seven's gray header background color with a light blue

```
.l-header::before {
  background-color: #e3f2fd;
}
```

### Add some margin for a content form field

```
.field-type-text-with-summary {
  margin-bottom: 2em;
}
```

## More examples

### Make modal dialog in Layouts more usable

[First idea](https://github.com/backdrop-contrib/seventy/issues/1):

In the Seven theme, the layout-dialog is set at 600px. If you find this limiting when editing CKEditor content, you could use the following styles:

```
.layout-dialog {
	max-width: 75%;
}
```

Alternatives / adjustments:

```
@media (min-width: 768px) {
  .layout-dialog {
    max-width: 75%;
  }
}
```

and / or:

```
@media (max-width: 767px) {
  .layout-dialog {
    max-width: 100%;
  }
}
```
