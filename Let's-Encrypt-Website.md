# Let's Encrypt Website Wiki

## Want to submit an ACME client for consideration to be listed on our website? Follow these steps:

First, make sure your client is compliant with our trademark policy.

https://letsencrypt.org/trademarks/

If your client uses the words "Let's Encrypt" in any form in the name (e.g. "letsencrypt") it will not be accepted and we will ask you to change the name.

Create a pull request adding your client to the bottom of the list in the appropriate section in the `[content/en/docs/client-options.md](https://github.com/letsencrypt/website/blob/master/content/en/docs/client-options.md)` document. If you put your client anywhere except the bottom of the list your PR will be rejected.

Make sure your client has a unique user agent string and include it in the PR description.

Understand that we do not guarantee acceptance. We may provide reasons, we may not. If your client does not get accepted, please keep developing your client and resubmit at a later time.