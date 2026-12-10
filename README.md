# Nuxt Font Size Types

Quite the mouthful of a name. Small module that just converts css font declarations (css custom properties)
into a union type, to use for things like props on components

## Options

Options key is `fontSizeTypes`

| Option            | Type     | Required | Default                      |
| ----------------- | -------- | -------- | ---------------------------- |
| typeFile          | string   | N        | types/font-sizes.d.ts        |
| file              | string   | N        | assets/css/fonts.css         |
| skipPrefix        | string[] | N        | ["family", "size", "weight"] |
| skipSuffix        | string[] | N        | ["leading"]                  |
| typeName          | string   | N        | TextSize                     |
| cssPropertyPrefix | string   | N        | --font-                      |

## Examples

Given this declaration, using these options:

```js
fontSizeTypes: {
  cssPropertyPrefix: '--text-'
},
```

```css
@theme {
  /* FONTS ================ */
  --text-heading-x-large: calc((56 / 16) * 1rem);
  --text-heading-x-large--line-height: 0.98;
  --tracking-heading-x-large: -4%;

  --text-heading-1: calc((44 / 16) * 1rem);
  --text-heading-1--line-height: 0.98;
  --tracking-heading-1: -4%;

  --text-heading-2: calc((40 / 16) * 1rem);
  --text-heading-2--line-height: 0.98;
  --tracking-heading-1: -3%;

  --text-heading-3: calc((28 / 16) * 1rem);
  --text-heading-3--line-height: 0.98;
  --tracking-heading-3: -4%;

  --text-heading-4: calc((20 / 16) * 1rem);
  --text-heading-4--line-height: 1.06;
  --tracking-heading-4: -2%;
  --font-weight-heading-4: 300;

  --text-heading-5: calc((18 / 16) * 1rem);
  --text-heading-5--line-height: 1.06;
  --tracking-heading-5: -2%;
  --font-weight-heading-5: 400;

  --text-heading-6: calc((16 / 16) * 1rem);
  --text-heading-6--line-height: 1.1;
  --tracking-heading-6: -2%;
  --font-weight-heading-6: 300;

  --text-body-1: calc((16 / 16) * 1rem);
  --text-body-1--line-height: 1.3;
  --tracking-body-1: -1%;
  --font-weight-body-1: 300;

  --text-body-2: calc((14 / 16) * 1rem);
  --text-body-2--line-height: 1.3;
  --font-weight-body-2: 300;

  --text-body-3: calc((12 / 16) * 1rem);
  --text-body-3--line-height: 1.3;

  --text-input: calc((16 / 16) * 1rem);
  --text-input--line-height: 1;
  --font-weight-input: 500;

  --text-button-1: calc((12 / 16) * 1rem);
  --text-button-1--line-height: 1;
  --font-weight-button-1: 500;

  --text-button-2: calc((10 / 16) * 1rem);
  --text-button-2--line-height: 1;
  --font-weight-button-2: 500;

  --text-caption: calc((10 / 16) * 1rem);
  --text-caption--line-height: 1;
  --font-weight-caption: 500;

  --text-highlight: calc((20 / 16) * 1rem);
  --text-highlight--line-height: 1.2;
  --font-weight-highlight: 300;

  --font-sans: "Angus", ui-sans-serif, system-ui, sans-serif;
}
```

It will produce this union

```ts
type TextSize =
  | "heading-x-large"
  | "heading-1"
  | "heading-2"
  | "heading-3"
  | "heading-4"
  | "heading-5"
  | "heading-6"
  | "body-1"
  | "body-2"
  | "body-3"
  | "input"
  | "button-1"
  | "button-2"
  | "caption"
  | "highlight";
```
