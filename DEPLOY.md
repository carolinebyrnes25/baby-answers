# Running Baby Answers

The reading and search features run in the browser. Serve the repository root over a local web server, open the home page and search for a topic. After the first visit, check a saved guide with the browser offline.

## Optional question answering

The Ask feature requires a separately configured server and a signed-in account. Use your own project if you adapt this code. Keep member addresses, provider keys and deployment credentials out of the repository and the browser bundle.

Before deploying the server, set the private `APPROVED_EMAILS` secret in your own Firebase project to a comma-separated list of permitted accounts. The server checks the signed-in identity against this list. The reading guides work independently of this feature.

For the product walkthrough, see the [project overview](README.md).
