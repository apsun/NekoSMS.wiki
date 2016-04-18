Welcome to NekoSMS! This page is for help on *using* rules. If you are looking for a tutorial on writing filter lists, see [here](https://github.com/apsun/NekoSMS/wiki/Writing-filter-lists).

# Creating a filter rule

If you can't figure this out on your own, I suggest that you uninstall the app. Seriously.

# Filter rule ordering

1. User rules have higher precedence than filter list rules
2. Whitelist rules have higher precedence than blacklist rules
3. Otherwise, all rules are unordered

In other words, rules will be checked in the following order:

1. User whitelist
2. User blacklist
3. Filter list whitelist
4. Filter list blacklist

The order of the filters displayed in the app has no effect on the order in which messages are matched. All filter list rules have the same precedence (i.e. you can think of two filter lists as a single large filter list).

# Matching by sender

When matching against the sender field, **you must use the unformatted sender string**, as it appears in the raw SMS data. For most normal numbers (as far as I know of), this will be in [E.164](https://en.wikipedia.org/wiki/E.164) format; however, _this is not guaranteed_, so you must find this out for yourself.

The procedure may vary by SMS app, so I will only provide instructions for [Google Messenger](https://play.google.com/store/apps/details?id=com.google.android.apps.messaging):

((TODO))

I will not provide any assistance in finding this value. You are using an advanced tool; I expect you to know what you are doing!

# Matching by sender and body

A rule containing both sender and body patterns will only match a message if **both** the sender and the body match. If you want to match on **either** the sender or the body, create two separate rules.