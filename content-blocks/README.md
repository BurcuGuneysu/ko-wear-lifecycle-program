# Reusable content blocks

Every KO WEAR email is built from the same small set of **universal content blocks** in Klaviyo. Each block is designed once and reused across every flow and campaign.

## Why

- **Faster launches:** a new email is mostly assembling blocks and writing the message, not rebuilding the layout
- **Consistent brand:** every email looks and sounds like KO WEAR
- **One change, everywhere:** when a policy or offer changes (for example, shipping time), I update one block and every email that uses it updates too
- **Fewer mistakes:** the footer, legal text, and unsubscribe link are always correct

## The blocks

| Block | What it does | Used in |
| --- | --- | --- |
| [Header](header.html) | Logo and top navigation | Every email |
| [Benefits bar](benefits-bar.html) | Fast shipping + free exchanges, the two concerns customers raised most in interviews | Welcome series, win-back, campaigns |
| [Coupon box](coupon-box.html) | Shows a discount code in a consistent style | Welcome series, birthday, win-back |
| [CTA button](cta-button.html) | The main button, with UTM tags on the link | Every email |
| [Footer](footer.html) | Social links, address, and unsubscribe | Every email |

## How a flow email is assembled

```
Header
  → Personalized headline and message (unique to each email)
  → Coupon box (if the email has an offer)
  → CTA button
  → Benefits bar
Footer
```
