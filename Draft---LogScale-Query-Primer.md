# LogScale Query Primer

The LogScale query language is both powerful and beautiful. Based largely on open standards and the _language_ of mathematics, it balances simplicity and functionality to help users find what they need, fast.

In this tutorial, we’ll use Falcon LTR data to up-level our LogScale skills. To be clear: the content and concepts we will cover can be adapted and reused with any dataset that LogScale happens to be ingesting (first-party, third-party, or otherwise).

If you want to mess around with LogScale on your own, there is a free Community Edition [available](https://cloud.community.humio.com/).

We will start with the very basics and build on the queries as we go.

Onward.

## Watch out for the hashtag on #event_simpleName and #cid

This is a very minor thing, but definitely something to be cognizant of. LogScale has the ability to apply “tags" to fields. In doing so, it allows LogScale to quickly and efficiently organize, include, or exclude large collections of events as you search. The application of tags to raw telemetry is all done for you transparently when dealing with Falcon LTR data by the parser. The reason we’re mentioning it is: two very important fields, <span style="color:red">event_simpleName</span> event_simpleName and cid, are tagged in LogScale. Because of this, when you specify an event_simpleName or cid value in your LogScale syntax, you need to put a # (hash or pound) in front of that field. That’s it.