# tc4mobile OAuth redirect

A one-file static page. Box's OAuth console accepts only `https://` (or
localhost) redirect URIs, not an app's custom URL scheme. Box is registered to
redirect to this page; the page instantly forwards the authorization result to
`tc4mobile://oauth/box`, which the tc4mobile iOS app receives through
ASWebAuthenticationSession.

It holds no secret. The single-use, short-lived authorization `code` passes
through the visitor's own browser only. Served at
`https://lagueux.github.io/tc4mobile-oauth/`.
