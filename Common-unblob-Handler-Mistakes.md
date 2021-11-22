This is a collection of all the bad code we've seen during the unblob development.

Learn from us so you can avoid them in the future :)

1. Use `seek` rather than `read` whenever possible, it's [faster](https://github.com/onekey-sec/unblob/pulls?q=is%3Apr+is%3Aclose+%22seek+rather+%22).
2. Watch out for [negative seeking](https://github.com/onekey-sec/unblob/pull/280)
3. Make sure you get your types right ! signedness can [get in the way](https://github.com/onekey-sec/unblob/pull/130)
