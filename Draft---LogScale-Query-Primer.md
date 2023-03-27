# LogScale Query Primer

The LogScale query language is both powerful and beautiful. Based largely on open standards and the _language_ of mathematics, it balances simplicity and functionality to help users find what they need, fast.

In this tutorial, we’ll use Falcon LTR data to up-level our LogScale skills. To be clear: the content and concepts we will cover can be adapted and reused with any dataset that LogScale happens to be ingesting (first-party, third-party, or otherwise).

If you want to mess around with LogScale on your own, there is a free Community Edition [available](https://cloud.community.humio.com/).

We will start with the very basics and build on the queries as we go.

Onward.

## Watch out for the hashtag on #event_simpleName and #cid

This is a very minor thing, but definitely something to be cognizant of. LogScale has the ability to apply “tags" to fields. In doing so, it allows LogScale to quickly and efficiently organize, include, or exclude large collections of events as you search. The application of tags to raw telemetry is all done for you transparently when dealing with Falcon LTR data by the parser. The reason we’re mentioning it is: two very important fields, **event_simpleName** and **cid**, are _tagged_ in LogScale. Because of this, when you specify an **event_simpleName** or **cid** value in your LogScale syntax, you need to put a # (hash or pound) in front of that field. That’s it.

`#event_simpleName=ProcessRollup2 #cid=123456789012345678901234`

If you forget, or want to know what other fields are tagged, you can just look in the LogScale sidebar:

![image_tagged_fields_230327](https://user-images.githubusercontent.com/53878381/227951069-053c42ff-d32e-4d7f-9b4d-3872d5f60ddd.png)
Fields that are tagged

# Capitalization Matters

LogScale is case sensitive when specifying fields and values. In a later section, we’ll cover how to override this with regex, for now just know that you will want to pay attention to the capitalization of commonly used fields like **event_platform**.

`event_platform=Lin`

It’s a small thing, but as you’re starting with LogScale it could trip you up. Just remember to check capitalization in your searches.

![image_capitalization_230327](https://user-images.githubusercontent.com/53878381/227951813-32d105ec-8678-4210-b938-326f32aff434.png)
Capitalization matters

## Say goodbye to _decimal and _readable

When viewing Falcon data in Event Search, many fields end with the string **_decimal** and **_readable**. Examples would be **ProcessStartTime_decimal**, **TargetProcessId_decimal**, **UserSid_readable**, etc. Did you know that the sensor doesn’t actually send this data? It was a design decision made over 10 years ago. These strings are appended to the target field after the event reaches the CrowdStrike Security Cloud. In an attempt to fend off carpal tunnel, and keep things tidy, we do away with these now-extraneous bits in LTR. If you have searches that include **_decimal** or **_readable** field names in Event Search, you can just omit those dangling modifiers when using LogScale.

`#event_simpleName=ProcessRollup2 UserSid="S-1-5-18" TargetProcessId=8619187594`

## Tab to complete syntax

One of my favorite features in LogScale is the ability to use tab-to-complete when invoking query functions. There are hundreds of query functions available to you. They are [documented here](https://library.humio.com/falcon-logscale/syntax.html).

The tab-to-complete feature works automatically as you start typing in LogScale. When you see what you want, you can use the arrow keys and tab to leverage autocomplete.

![image_tab_to_complete_syntax_230327](https://user-images.githubusercontent.com/53878381/227954629-78a16281-f82f-4dfd-9705-b107fde2e6b6.png)
Tab to complete syntax












