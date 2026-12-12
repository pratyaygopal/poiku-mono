# Poiku Mono

Poiku Mono is a custom build of Iosevka 34.9.2 with 6% wider glyphs and spacing. A standard character occupies 530 units in a 1,000-unit em. The letter heights and line spacing follow the original.

The family includes regular, italic, bold, and bold italic. It uses the character subset from [pratyay.org](https://pratyay.org), including Latin text, punctuation, and terminal box-drawing characters.

## Desktop

Download the [TrueType files](fonts/ttf) and install the styles you want. Select **Poiku Mono** in your editor or terminal.

## Web

Copy [poiku-mono.css](poiku-mono.css) and the [fonts/woff2](fonts/woff2) directory into your site, keeping their relative paths. Load the stylesheet and select the family in your CSS.

```html
<link rel="stylesheet" href="/poiku-mono.css">
```

```css
body {
  font-family: "Poiku Mono", monospace;
}
```

## License

Poiku Mono is derived from [Iosevka](https://github.com/be5invis/Iosevka/tree/v34.9.2) and distributed under the [SIL Open Font License 1.1](LICENSE.txt).
