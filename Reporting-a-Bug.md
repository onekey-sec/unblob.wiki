Do not hesitate to use our issue tracker to report the following:
- bug reports
- feature requests
- questions about unblob API, odd errors or behavior

For everything else like basic support requests or questions on how to use unblob, you should find an answer within this [wiki](https://github.com/onekey-sec/unblob/wiki).

**In absolutely no way should you open an issue in our issue tracker if you found a security issue within unblob. If you found a security issue, please follow our [security policy](https://github.com/onekey-sec/unblob/SECURITY.md) guidelines.**

## General Rules

- Ensure the platform you're reporting the issue for is supported. We do not, for instance, support Windows or OSX.
- When possible, it helps if you are running the latest stable version of unblob.
- Review our [code of conduct](https://github.com/onekey-sec/unblob/CODE_OF_CONDUCT.md) before submitting issues.
- Use a specific title so we can understand immediately which part of unblob is causing the unexpected behavior. "gzip extraction fails with extra padding at the end" is a great title. "Problem with unblob format" is not.
- Redact any private or sensitive data, such as target IPs or URLs, passwords, or personally identifying information.
- Please don't comment on closed issues; instead, open a new issue and link to any previous relevant issues.
- Avoid duplicates by searching through the open issues if anyone else already reported it.

## Information to Include

For issues on bugs, your report should contain the information below.

### Steps to reproduce

unblob being a file parser, we'll usually need a sample to reproduce the observed behavior. Either provide a script to generate a minimized test case, or provide a link to the sample that triggers the bug. Make sure not to disclose sensitive information by submitting NDA'ed samples !

### Expected behavior

What should happen when running unblob with this sample ? Which format should trigger ? What should be the size and format of carved out chunks ?

### Current behavior

What happens now ? Please give as many technical details as possible. You can do that by attaching a full trace of unblob running in debug mode (`unblob -vvv`). 

### unblob version

Which version of unblob are you using ?
