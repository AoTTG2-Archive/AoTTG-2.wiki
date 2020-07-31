# Checklist

This is a handy checklist to assure that your Pull-Request can be finished as soon as possible. You should comply with every step on this checklist, as it prevents common mistakes from occurring, which requires a rework.

* Merge the `development` branch into your PR. Always assure that the pull request you make, is based off the latest version of development. If you do not merge development into your issue branch, chances might be very high that the PR cannot be completed due to merge conflicts.
* Assure that you have formatted any modified files correctly. (Edit > Advanced > Format Document). Default Keybinding is Ctrl-E + D
* If you have code which modifies RPCs, assure that any modified RPC is replaced with `nameof(Method)` instead of the string `"MethodName"`
* Do not include Debug.Log, Warning, Error messages
* Remove any unused methods from your code