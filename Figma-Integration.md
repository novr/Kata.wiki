# Figma Integration

Convert Figma Design Tokens to Kata Theme using AI (Cursor, Claude, ChatGPT, etc.).

## Figma Tokens JSON Example

```json
{
  "colors": {
    "primary": { "value": "#6200EE" },
    "secondary": { "value": "#03DAC6" }
  },
  "spacing": {
    "sm": { "value": "8" },
    "md": { "value": "16" }
  }
}
```

## AI Prompt

```
Convert this Figma Design Tokens JSON to Kata Theme:
[paste JSON]

Output format:
let theme = Theme.standard.modified { ... }
Use Color(hex:) for colors.
```

## Generated Code Example

```swift
let figmaTheme = Theme.standard.modified {
    $0.lightColors.primary = Color(hex: "#6200EE")
    $0.lightColors.secondary = Color(hex: "#03DAC6")
    $0.spacing.sm = 8
    $0.spacing.md = 16
}

// Apply to your app
ContentView()
    .kata(theme: figmaTheme)
```

## Tips

- Export tokens from Figma using [Tokens Studio](https://tokens.studio/) plugin
- Use `Color(hex:)` extension provided by Kata for hex color values
- Verify generated code compiles before using in production
