The Email node provides both input and output of emails.  The node is available on NPM at:

* [node-red-node-email](http://flows.nodered.org/node/node-red-node-email)

As of 2016-03-06, the node has dependencies on:

* [nodemailer](https://www.npmjs.com/package/nodemailer)
* [imap](https://www.npmjs.com/package/imap)

## Reading emails
The current implementation uses the [IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol) protocol to interact with a back-end IMAP provider.  The very last email seen is received and the message added to an emitted event.