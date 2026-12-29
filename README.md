# wedding-site
My wedding website project 
A & A Wedding Website is a simple and elegant wedding website where guests can find event details, venue information and RSVP.

## Colours

The CSS variables at the top of `style.css` are the official style guide for all modules. Use these variables instead of hard-coded colour values.

| Variable | Value | Used for |
|---|---|---|
| `--color-background` | `#F8F5E9` (Ivory) | Page and header background |
| `--color-main` | `#A8B89A` (Soft green) | Main colour: alternate section bands, button fill, skip link |
| `--color-accent` | `#A8803A` (Dark gold) | Meaningful gold: logo frame, logo "&", nav hover underline. 3.3:1 on ivory |
| `--color-accent-light` | `#B08A3E` (Light gold) | Decorative only: header rule. Never carries meaning |
| `--color-text` | `#2D332B` (Dark charcoal) | All text, nav links, logo, button border, focus ring |
| `--color-accent-soft` | Light gold at 35% | Decorative only: nav divider line |
| `--color-text-soft` | Charcoal at 8% | Subtle header shadow |

Text must always use `--color-text` on `--color-background` or `--color-main`. The only gold text is the "&" in the logo, which uses `--color-accent`. Do not use gold for any other text.
