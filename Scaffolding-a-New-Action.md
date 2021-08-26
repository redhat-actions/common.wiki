New actions should use the resources available in https://github.com/redhat-actions/common.

## CI Checks and Git Hooks
All JavaScript/TypeScript actions should use the `action-io-generator` and `bundle-verifier` from that repository, and should have a `CI Checks` workflow that runs on **Push** and **Pull Request**. 

See the action repositories (such as [buildah-build](https://github.com/redhat-actions/buildah-build/blob/main/.github/workflows/ci.yml)) for practical examples of the CI checks.

Add a pre-commit hook which runs the `action-io-generator` and the bundle script, so that these checks will pass when code is committed and pushed. When cloning, copy the script out into `.git/hooks/` and accept overwrites. 

Again, see an example in [buildah-build](https://github.com/redhat-actions/buildah-build/blob/main/git-hooks/pre-commit).

## Configuration Files

It is recommended to also use the TSConfig and ESLint config from the common repository. However, since these are so subjective, authors may choose to use different configuration files if they prefer, or extend ours and modify some rules.

## Other Notes

Please also make sure to read the brief page on [Naming Guidelines](https://github.com/redhat-actions/common/wiki/Naming-Guidelines) in this wiki.