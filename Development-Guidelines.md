### Style Tips

We adhere to PEP8 and enforce proper formatting of source files using [black](https://github.com/psf/black) so you should not worry about formatting that much.

### Language

All source code comments and git commit messages should adhere to U.S. English conventions.

### File Format Correctness

We want to strike the right balance between false positive reduction and a totally loose implementation. We tend not to validate checksums in order to still be able to extract corrupted content. However, if the lack of checksum validation gets in the way by leaving the handler generating a large amount of false positive, then it's time to revisit the handler and implement stronger header checks.

### Common unblob Handler Mistakes
This is a collection of all the bad code we've seen during the unblob development.

Learn from us so you can avoid them in the future :)

- Use `seek` rather than `read` whenever possible, it's [faster](https://github.com/onekey-sec/unblob/pulls?q=is%3Apr+is%3Aclose+%22seek+rather+%22).
- You should always keep in mind to seek to the position the header starts or make sure you are at the correct offset at all times.  
  For example we made the mistake multiple times that read 4 bytes for file magic and didn't seek back.
- Watch out for [negative seeking](https://github.com/onekey-sec/unblob/pull/280)
- Make sure you get your types right ! signedness can [get in the way](https://github.com/onekey-sec/unblob/pull/130)

