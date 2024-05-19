In order to test the beta versions of Husky, you have to take the following into
considerations:

- It has another package name: `su.xash.husky.beta`.
- It is signed with a different key than the self-release builds and the F-Droid
  builds.
- It has the debug mode **enabled**, so there is a possibility of leaking
  information when attaching logs into issues.

  Please, review the logs and delete tokens and any other information you may
  consider sensible before submiting it to an issue.

  Logs are for development purposes.I am **not** responsible for the information
  you leak, nor is any Husky contributor. 

If you want to test Husky Beta and report issues until the stable release
happens, please, download any of the APKs attached to the tags
`[version]-beta[beta version]` (i.e. 1.6.0-beta1).

The first beta version released with this scheme is the
[1.6.0-beta1][1.6.0-beta1].

[1.6.0-beta1]: https://github.com/captainepoch/husky/releases/tag/1.6.0-beta1