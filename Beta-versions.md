In order to test the beta versions of Husky, you have to take the following into
considerations:

- The icon has a green background.
- It has another package name: `su.xash.husky.beta`.
- It is signed with a different key than the self-release builds and the F-Droid
  builds.
- It has the debug mode **enabled**, so there is a possibility of leaking
  information when attaching logs into issues.

  Please, review the logs and delete tokens and any other information you may
  consider sensible before submiting it to an issue.

  Logs are for development purposes.I am **not** responsible for the information
  you leak, nor is any Husky contributor.

- Because it is a **debug** compilation, you might find that, for example,
  uploading media does not work.

  Before reporting any kind of bug because of the testing, verify that the same
  feature works on the self-release or F-Droid version. Otherwise the issue you
  report will be closed.

If you want to test Husky Beta and report issues until the stable release
happens, please, download any of the APKs attached to the tags
`[version]-beta[beta version]` (i.e. 1.6.0-beta1).

The first beta version released with this scheme is the
[1.6.0-beta1][1.6.0-beta1].

## What to install

There are two APKs: debug and release. You **must install the APK** over the previous beta version, or like a new APK, otherwise you will not be able to test the application.

[1.6.0-beta1]: https://github.com/captainepoch/husky/releases/tag/1.6.0-beta1
