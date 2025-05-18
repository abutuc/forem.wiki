## Issue 1 - Editor Auto-Saving Draft Should Clear After Save as Draft or Publish is Performed

- Issue: [#18775](https://github.com/forem/forem/issues/18775)

The bug is still happening, as we were able to replicate it. The solution seems to not be complex, and it is likely related to clearing the place where the auto-save data is being stored after clicking on the "Publish" or "Save draft" buttons.

## Issue 2 - "Image description" is default alt text

- Issue: [#21680](https://github.com/forem/forem/issues/21680)

This issue describes a problem associated with the usability of the app, specifically for users that have a disability and can't interpret or visualize a posted image. Each image has an associated alternative description which can be helpful for browsers to support disability tools; however, currently when attaching an image, the Forem markdown renderer adds a default text for the image alternative description, which in most cases is not being changed by the author.

## Issue 3 - Sign out modal re-appearing after logging in

- Issue: [#21753](https://github.com/forem/forem/issues/21753)

This issue describes a bug where the sign-out confirmation modal ("Are you sure you want to sign out?") unexpectedly reappears immediately after a user signs out and logs back in. The problem occurs because the last visited path (/signout_confirm) is preserved and reused after login, causing the modal to display again even though the user has just authenticated.

## Issue 4 - Draft Appearing for Another User when Logging Out and Signing In in Another Account 

- Issue: [#21767](https://github.com/forem/forem/issues/21767)

This issue was opened by our colleague José, that found a similar problem to Issue 1; however, it was closely related to a security and privacy problem.

The issue described the following scenario:
1. A user writes a post draft, does not save it, clicks on the 'X' in the top right corner and then signs out to let another person use the Website.
2. When this other user logs into his account and wants to create a new post, the previous user's post will appear as if its his own post draft.
