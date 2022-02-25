Setting up to do releases
-------------------------

Signing Key
-----------

You need [a GPG key to sign releases](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work) with. We've been using https://keybase.io/ to store/verify our public keys.

In order to sign the release tags, you will need to set this also: `npm config set sign-git-tag true`
