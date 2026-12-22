## Update to work with ponyc 0.79.0

We've updated web_link to work with ponyc 0.79.0. You'll need to update your ponyc to at least 0.79.0 to use this version of web_link.

## Reject control characters in link headers

Previously, `ParseLinkHeader` accepted raw ASCII control characters, such as CR, LF, and NUL, in link targets and quoted parameter values. The characters ended up in the `WebLink` values you got back. If your program then wrote one of those values into another header, a CR and LF could end that header early and start a new one.

Now, `ParseLinkHeader` returns `InvalidLinkHeader` if a link target or a quoted parameter value contains an ASCII control character. As with any other malformed input, the whole header is rejected, not only the link with the control character. A tab is still allowed in a quoted parameter value, but not in a link target.

