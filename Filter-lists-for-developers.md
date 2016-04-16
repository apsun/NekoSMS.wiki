# Filter lists for developers

So you want to write a filter list for NekoSMS? You've come to the right
place! Here's an example filter list:

```text
######## NekoSMS filter list v1 ########
# @id         com.crossbowffs.myfilterlist
# @name       My Filter List
# @version    14
# @author     Andrew Sun
# @url        https://apsun.xyz/
# @updated    2016-04-15
#########################################

# Block messages containg "spam" (case insensitive)
:(?i)spam

# Block messages containing variants of the phrase "Hello, world!"
:Hello,?\s*[Ww]orld[!.]?

# Block messages containing "Your #2 appointment is at 12:00~"
:Your \#2 appointment is at 12\:00\~

# Block messages from sender "+13125555555"
^\+13125555555$:

# Allow messages from senders beginning with "+123" and body containing "blah"
~^\+123:blah

```

## How to write filter lists

### General file syntax

Comments are denoted by lines starting with `#`. Inline comments are not
supported.

On all lines, trailing (but not leading) whitespace is ignored. If you
want to match trailing whitespace, use `\s` instead.

### File header

The file must start with **exactly** the following line (8 x `#` x 2):

`######## NekoSMS filter list v1 ########`

You must then include some minimal metadata about your file:

- `id`: A globally unique ID for your filter list. Used to perform list updates.
- `name`: A user-friendly name to display within the app.
- `version`: An integer representing the current filter list version.

All other keys are optional, but may be used to display additional info within NekoSMS:

- `author`: The author of the filter list. Your name, Twitter handle, whatever.
- `url`: A web URL for the filter list. Recommended to link to the list, not the author.
- `updated`: A date in the format "yyyy-mm-dd" when the list was last updated.

The header must be closed with **exactly** the following line (40 x `#`):

`#########################################`

### Filter patterns

All rules are expressed in the format `[~]<sender pattern>:<body pattern>`.
Patterns are expressed in regular expression form using
[Java syntax](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html).
There must always be exactly one unescaped `:` per rule, which is the pattern
separator.

The `~` at the beginning of the filter denotes an exception rule (whitelist
mode). By default, blacklist mode is used.

A blank pattern is equivalent to `.*` (matches anything). For example,
`:blah` matches messages from any sender containing `blah`, and
`10001:` matches messages from `10001` containing any text.

The following characters are handled specially by the filter preprocessor
and must be escaped using a single backslash: `#`, `:`, and `~`. These never
need to be escaped in normal regular expressions, so there is no ambiguity.
