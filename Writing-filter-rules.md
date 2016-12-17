# Fields

Rules can match against the message *sender*, *body*, or *both*. If you enter a pattern for both the sender and body, the message will only be matched if **both** the sender and body match.

# Modes

Currently, NekoSMS supports these matching modes:

- Regex
- Wildcard
- Text contains
- Text starts with
- Text ends with
- Text equals

## Regex mode

Regular expressions are matched in *find* mode - that is, they will match any substring in the text. For example, a pattern of `ABCD` will match `ABCD`, `ABCDEFG`, and `12ABCD34`. If you only want to match `ABCD`, surround your pattern with the appropriate anchors. See [this link](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html) for more information.

Be aware that regular expressions that match combining characters, such as `だ` (which can be composed of `た (\u305F)` + `◌゙ (\u3099)`) **must match against the NFC-normalized form** (`だ (\u3060)`). For example, if you want to match the text `はづき`, your pattern must either be `はづき` or `\u306F\u3065\u304D`, NOT `\u306F\u3064\u3099\u304D`.

## Wildcard mode

Wildcards are essentially a watered-down version of regular expressions. There are 2 special characters in wildcard mode: `*`, which will match any number of characters (including 0), and `?`, which will match exactly 1 character. Unlike regular expressions, wildcard matching is done in *match* mode - that is, a pattern of `ABCD` will only match `ABCD`. To match any text with `ABCD` in the middle, surround the pattern with `*`s.

## Text modes

These are pretty self-explanatory. Note that `ABCD` contains, starts with, and ends with `ABCD`. You can interpret them like wildcards:

- Contains `ABCD` = Wildcard `*ABCD*`
- Starts with `ABCD` = Wildcard `ABCD*`
- Ends with `ABCD` = Wildcard `*ABCD`
- Equals `ABCD` = Wildcard `ABCD`