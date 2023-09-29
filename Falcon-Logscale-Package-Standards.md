
Package Standards (PaSta)

This document describes our first package standards. This version of the standard is considered a minimum viable product that we can move forward with. Other revisions will follow in time. There is a section at the bottom with things which are out of scope for now.

Prior to this standard, LogScale did not utilize a schema or data model of any kind. This approach allows great freedom in ingesting arbitrary data, but makes it very difficult to combine data across different data sources. In order to build a more coherent package ecosystem, we needed a common standard to move towards, where customers can combine their data in sensible ways without building something custom all the time.

**Version 0.2.0**
We want our packages going forward to follow the Elastic Common Schema (ECS), with the only exceptions noted below. Our parsers will normalize the data and fit it into the ECS data model on a best effort basis. We use the latest 8.x version of ECS (which is the current major version at the time of writing). We are free to upgrade to minor and patch revisions without updating this standard, but going to a new major version requires a new PaSta revision.

# Rules

## Parsers

### 1. Parsers shall come with test cases which exercise all logic in them

### 2. Parser test cases shall not contain personally identifiable information (PII)

PII in this scenario is considered to be the following:
* IP addresses
* URLs
* User names/email addresses

To replace PII in test cases, please use valid test data instead. See the [Asset Guidelines documentation](https://library.humio.com/integrations/packages-developer-guidelines-assets.html) for more.

### 3. Parsers shall have comments describing the logic that goes on in them

Comments are added by prefacing the line with two `//` characters. For example:

```
// The next step names the value for consistency.
| field1:=rename(field2)
```

### 4. Parsers shall tag the field `event.outcome`

### 5. Parsers shall put the following tags on all events

`#Vendor`: The vendor name used here must match the vendor name used in the package scope (e.g. "amazon" for "amazon/cloudtrail").

If a parser sets any of the following fields, those must be consistent with vendor names used in other PaSta parsers:
* `observer.vendor`
* `vulnerability.scanner.vendor`
* `device.manufacturer`

Parsers shall always set the following fields for all events, unless otherwise noted:
* `@timestamp` if events contain a timestamp that describes the time of the actual event.
* Event [categorization fields](https://www.elastic.co/guide/en/ecs/current/ecs-category-field-values-reference.html) ([kind](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-kind.html), [type](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-type.html), [category](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-category.html), [outcome](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-outcome.html)). The `event.outcome` shall only be assigned when an event can logically contain an outcome.
* `ecs.version` shall contain the version of ECS that is being followed by the parser.
* `Parser_version`:
  * This field shall contain a **MAJOR.MINOR.PATCH** version number ala Semantic Versioning.
  * This version number is independent of the package version.
  * The rules for updating the version number are:
    * Any change to an existing field (large or small) is a breaking change, and requires a new major version.
    * If new fields are added, then a new minor version is sufficient.
    * Patch versions are for parser changes that do not affect which fields are output by it (performance optimization, etc.)
* `Product` is the name of the product that produced the event.

### 6. For any given data source, the author of the parser shall determine, on a best-effort basis, which domain specific fields are applicable to the data

* The most important fields to include are [core level](https://www.elastic.co/guide/en/ecs/current/ecs-guidelines.html#_ecs_field_levels) fields. Extension fields are secondary for now.
* As we have not garnered a lot of experience with this work yet, we leave a fair amount of leeway for choosing wrong here. When we find out that we are either using a field wrongly, or missing a field, we can go back and fix it. Once we have more experience, we will introduce more rigor around this process.

### 7. The only fields in the ECS which parsers shall deviate from are the following

* Fields which we use as tags have their names prefixed with `#`.
* The field `message` shall not be present, since we use `@rawstring` instead.
* The field `event.ingested` shall not be present, since we use `@ingesttimestamp` instead.

### 8. Parsers shall strive to make all fields in a log event available as actual LogScale fields, even if they don’t match a field in ECS

Any field which is made available like this, and is not an ECS field, should have its name prefixed with the string literal `Vendor.` in the field name, e.g. `Vendor.threatname`. This gives the ECS fields the "root" namespace, while vendor specific fields can always be found with the `Vendor.` prefix. Should a user want the vendor specific fields, they can search for a given `#Vendor` and `#Product` to see only the data for those fields.

### 9. Parsers shall assume they receive one event at a time

That is, events should not be in bulk by the time they reach the parser. We have previously seen examples where a group of logs would be ingested by the parser, so the parser had to split them out into separate events. This leaves it up to the implementer, who is sending events to a LogScale endpoint where a PaSta parser is applied, to get the events to the parser in such a state. Any transport we explicitly support in the package should also target this way of working.

### 10. Parsers shall assume they receive events with no transport data wrapping.

> > 1. This has been a problem in some cases previously, where parsers need to deal with logs which are wrapped in some custom data (e.g. a layer of JSON), and the parser had to be customized for that specific scenario.
> > 2. This leaves it up to the implementer, who is sending events to a LogScale endpoint where a PaSta parser is applied, to get the events to the parser in such a state.
> > 3. Any transport we explicitly support in the package should also target this way of working.

> 12. Any non-ECS fields shall start with a capital letter to guarantee these fields won't conflict with a future ECS version.

> > 1. Using capital letters for field names follows [the guidance from ECS](https://www.elastic.co/guide/en/ecs/current/ecs-custom-fields-in-ecs.html) on how to add event fields outside the schema.
> > 2. Example of fully custom field: Vendor, Vendor.type
> > 3. Example of extending ECS with custom field: **observer.Sub_type**

# Documentation

A package shall have documentation in the LogScale library, which describes at least:

* What problem(s) the package can help users solve.
* How to set up the package in LogScale.
* How to get data into LogScale with product instructions or links to vendor documentation. Including any dependencies or external tools/packages required.
* An overview of the package contents.
* For packages which have dashboards, include some screenshots of them in action.
* How the original data maps to which ECS fields.
* See the [Apache docs](https://library.humio.com/falcon-logscale/integrations-apache-http-server.html) for a good example.

# Out of scope

* General dashboard standards
* Standards around data exploration dashboards
* Query standards
* Data source health monitoring