# Scriptorium Icons Art Direction

Scriptorium icons are custom SVG illuminated initials for PericopeAI and True Vine OS action buttons.

## Visual Language

- Small manuscript folio tile, not a generic app icon.
- One large initial letter as the primary form.
- One action-specific ornament: dawn rays, vine, page rule, speech scroll, sound arcs, seal, or moon.
- Restrained monastic palette: dark parchment, gold line, muted red, blue, and green.
- Legible at 18-22 px beside visible button text.

## Accessibility

Product UIs should render these as decorative icons:

```html
<button class="action-button">
  <img src="https://assets.pericopeai.com/scriptorium-icons/v1/daily-opening.svg" alt="" aria-hidden="true" />
  <span>Daily Opening</span>
</button>
```

The visible text remains the accessible button name.

## Versioning

Do not mutate published versioned assets in place once consumed by production clients. Publish incompatible visual changes under a new path such as `scriptorium-icons/v2/`.
