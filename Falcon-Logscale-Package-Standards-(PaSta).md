
Package Standards (PaSta)

This document describes our first package standards. This version of the standard is considered a minimum viable product that we can move forward with. Other revisions will follow in time. There is a section at the bottom with things which are out of scope for now.

Prior to this standard, LogScale did not utilize a schema or data model of any kind. This approach allows great freedom in ingesting arbitrary data, but makes it very difficult to combine data across different data sources. In order to build a more coherent package ecosystem, we needed a common standard to move towards, where customers can combine their data in sensible ways without building something custom all the time.

**Version 0.2.0**
We want our packages going forward to follow the Elastic Common Schema (ECS), with the only exceptions noted below. Our parsers will normalize the data and fit it into the ECS data model on a best effort basis. We use the latest 8.x version of ECS (which is the current major version at the time of writing). We are free to upgrade to minor and patch revisions without updating this standard, but going to a new major version requires a new PaSta revision.

Rules

1. Parsers
> 1. Parsers shall come with test cases which exercise all logic in them.
> 2. Parser test cases shall not contain personally identifiable information (PII).

> > 1. PII in this scenario is at least:
> > > * IP addresses
> > > * URLs
> > > * User names/email addresses

> > 2. To replace PII in test cases, please use valid test data instead. See the [Asset Guidelines documentation](https://library.humio.com/integrations/packages-developer-guidelines-assets.html) for more.

> 3. Parsers shall have comments describing the logic that goes on in them.

> > 1. An example can be seen in the [Ansible parser](https://bitbucket.cicd.dc/projects/HMP/repos/redhat-ansible/browse/parsers/ansible.yaml?until=58f5b5e69d94ea1ee4bcc34c56aaab3fc9e91cd3&untilPath=parsers%2Fansible.yaml#101-143).

> 4. Parsers shall tag the field **event.outcome**
> 5. Parsers shall put the following tags on all events:
> >1.  **#Vendor**
> > > 1. The vendor name used here must match the vendor name used in the package scope (e.g. "amazon" for "amazon/cloudtrail").
> > > 2. If a parser sets any of the following fields, those must be consistent with vendor names used in other PaSta parsers:
> > > > * **observer.vendor**
> > > > * **vulnerability.scanner.vendor**
> > > > * **device.manufacturer**
> > > 3. See [Vendor guidelines](https://bitbucket.cicd.dc/projects/HMP/repos/community/browse/vendors.md) for guidelines on which vendor name to use.

> 6. Parsers shall always set the following fields for all events, unless otherwise noted:
> > 1. **@timestamp**
> > >  * Only if events contain a timestamp that describes the time of the actual event

> > 2. Event [categorization fields](https://www.elastic.co/guide/en/ecs/current/ecs-category-field-values-reference.html) ([kind](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-kind.html), [type](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-type.html), [category](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-category.html), [outcome](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-outcome.html))
> > > * **event.outcome** shall only be assigned when an event can logically contain an outcome.
> > 3. **ecs.version**
> > > * This field shall contain the version of ECS that is being followed by the parser
> > 4. **Parser_version**
> > > 1. This field shall contain a **MAJOR.MINOR.PATCH** version number ala Semantic Versioning.
> > > 1. This version number is independant of the package version.
> > > 1. The rules for updating the version number are:
> > > > * Any change to an existing field (large or small) is a breaking change, and requires a new major version.
> > > > * If new fields are added, then a new minor version is sufficient.
> > > > * Patch versions are for parser changes that do not affect which fields are output by it (performance optimization, etc.)
> > 5. **Product**
> > > * This field is the name of the product that produced the event.

> 7. For any given data source, the author of the parser shall determine, on a best-effort basis, which domain specific fields are applicable to the data.
> > 1. The most important fields to include are [core level](https://www.elastic.co/guide/en/ecs/current/ecs-guidelines.html#_ecs_field_levels) fields. Extension fields are secondary for now.
> > 2. As we have not garnered a lot of experience with this work yet, we leave a fair amount of leeway for choosing wrong here. When we find out that we are either using a field wrongly, or missing a field, we can go back and fix it. Once we have more experience, we will introduce more rigor around this process.

> 8. The only fields in the ECS which parsers shall deviate from are:
> > 1. Fields which we use as tags have their names prefixed with **#**.
> > 1. The field **message** shall not be present, since we use **@rawstring** instead.
> > 1. The field **event.ingested** shall not be present, since we use **@ingesttimestamp** instead.

> 9. Parsers shall strive to make all fields in a log event available as actual LogScale fields, even if they don’t match a field in ECS. Any field which is made available like this, and is not an ECS field, should have its name prefixed with the string literal **“Vendor.”**

> > 1. This gives the ECS fields the “root” namespace, while vendor specific fields can always be found with the “Vendor.” prefix. Should a user want the vendor specific fields, they can search for a given **#Vendor** and **#Product** to see only the data for those fields.

> 10. Parsers shall assume they receive one event at a time.

> > 1. That is, events should not be in bulk by the time they reach the parser.
> > 2. We have previously seen examples where a group of logs would be ingested by the parser, so the parser had to split them out into separate events.
> > 3. This leaves it up to the implementer, who is sending events to a LogScale endpoint where a PaSta parser is applied, to get the events to the parser in such a state.
> > 4. Any transport we explicitly support in the package should also target this way of working.

> 11. Parsers shall assume they receive events with no transport data wrapping.

> > 1. This has been a problem in some cases previously, where parsers need to deal with logs which are wrapped in some custom data (e.g. a layer of JSON), and the parser had to be customized for that specific scenario.
> > 2. This leaves it up to the implementer, who is sending events to a LogScale endpoint where a PaSta parser is applied, to get the events to the parser in such a state.
> > 3. Any transport we explicitly support in the package should also target this way of working.

> 12. Any non-ECS fields shall start with a capital letter to guarantee these fields won't conflict with a future ECS version.

> > 1. Using capital letters for field names follows [the guidance from ECS](https://www.elastic.co/guide/en/ecs/current/ecs-custom-fields-in-ecs.html) on how to add event fields outside the schema.
> > 2. Example of fully custom field: Vendor, Vendor.type
> > 3. Example of extending ECS with custom field: **observer.Sub_type**

**2. Documentation**

> 1. A package shall have documentation in the LogScale library, which describes at least:

>> 1. What problem(s) the package can help users solve.
>> 2. How to set up the package in LogScale.
>> 3. How to get data into LogScale with product instructions or links to vendor documentation. Including any dependencies or external tools/packages required.
>> 4. An overview of the package contents.
>> 5. For packages which have dashboards, include some screenshots of them in action.
>> 6. How the original data maps to which ECS fields.
>> 7. See the [Apache docs](https://library.humio.com/falcon-logscale/integrations-apache-http-server.html) for a good example.

**Out of scope**

> * General dashboard standards
> * Standards around data exploration dashboards
> * Query standards
> * Data source health monitoring

**Appendix**

**Appendix A - Reasoning behind PaSta v0.1.0**

These are the reasons we settled on using ECS as our schema, and the deviations we make from it. The decision was made May 31st 2023.

There were several options in play initially:

> * We could decide on not having a data model now, but just normalizing field names, so we could apply a data model later via field aliasing.

> > * This was not deemed good enough to move forward. The main concern is that we will break compatibility with data when we make any move, so instead of making half a move now and half a move later when decide on a data model, we should just make the full leap.

> * The OCSF project is decided against, as there is low confidence in its viability in the long run.
> * XDR is not considered broad enough of a model to cover all the general purpose logging that LogScale covers
> * We also do not want to create yet another custom data model, as that’s quite a slog to get started on and do right
> * Elastic Common Schema (ECS) is the only candidate which seems viable

> > * It covers a broad range of topics, making it applicable across different log sources
> > * It can be implemented in a piece-meal fashion
> > * It has been formally donated to OpenTelemetry (OTel), so we can hopefully refer to it via them, instead of via Elastic (a competitor)

> * Where we have decided to deviate from ECS:

> > * We want to have the original fields of the log available next to the ECS fields. In order to avoid name conflicts between those fields and the ECS fields, all the original fields will be available with the “vendor.” prefix. Additionally, users can filter on fields which allow them to find only the logs for the product and vendor they care about. With those logs in hand, they can search using the “vendor.” fields for that product.
> > * We need to decide up front which fields across all ECS event types need to be tagged. That’s because these tags must be consistent across data sources for the search experience to be coherent.