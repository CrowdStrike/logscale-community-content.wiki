# LogScale Query Primer

The LogScale query language is both powerful and beautiful. Based largely on open standards and the _language_ of mathematics, it balances simplicity and functionality to help users find what they need, fast.

In this tutorial, we’ll use Falcon LTR data to up-level our LogScale skills. To be clear: the content and concepts we will cover can be adapted and reused with any dataset that LogScale happens to be ingesting (first-party, third-party, or otherwise).

If you want to mess around with LogScale on your own, there is a free Community Edition [available](https://cloud.community.humio.com/).

We will start with the very basics and build on the queries as we go.

Onward.

## Watch out for the hashtag on #event_simpleName and #cid

This is a very minor thing, but definitely something to be cognizant of. LogScale has the ability to apply “tags" to fields. In doing so, it allows LogScale to quickly and efficiently organize, include, or exclude large collections of events as you search. The application of tags to raw telemetry is all done for you transparently when dealing with Falcon LTR data by the parser. The reason we’re mentioning it is: two very important fields, `event_simpleName` and `cid`, are _tagged_ in LogScale. Because of this, when you specify an `event_simpleName` or `cid` value in your LogScale syntax, you need to put a # (hash or pound) in front of that field. That’s it.

`#event_simpleName=ProcessRollup2 #cid=123456789012345678901234`

If you forget, or want to know what other fields are tagged, you can just look in the LogScale sidebar:

![image_tagged_fields_230327](https://user-images.githubusercontent.com/53878381/227951069-053c42ff-d32e-4d7f-9b4d-3872d5f60ddd.png)
<div align="center">Fields that are tagged</div>
<br/>

## Capitalization Matters

LogScale is case sensitive when specifying fields and values. In a later section, we’ll cover how to override this with regex, for now just know that you will want to pay attention to the capitalization of commonly used fields like `event_platform`.

`event_platform=Lin`

It’s a small thing, but as you’re starting with LogScale it could trip you up. Just remember to check capitalization in your searches.

![image_capitalization_230327](https://user-images.githubusercontent.com/53878381/227951813-32d105ec-8678-4210-b938-326f32aff434.png)
<div align="center">Capitalization matters</div>
<br/>

## Say goodbye to _decimal and _readable

When viewing Falcon data in Event Search, many fields end with the string `_decimal` and `_readable`. Examples would be `ProcessStartTime_decimal`, `TargetProcessId_decimal`, `UserSid_readable`, etc. Did you know that the sensor doesn’t actually send this data? It was a design decision made over 10 years ago. These strings are appended to the target field after the event reaches the CrowdStrike Security Cloud. In an attempt to fend off carpal tunnel, and keep things tidy, we do away with these now-extraneous bits in LTR. If you have searches that include `_decimal` or `_readable` field names in Event Search, you can just omit those dangling modifiers when using LogScale.

`#event_simpleName=ProcessRollup2 UserSid="S-1-5-18" TargetProcessId=8619187594`

## Tab to complete syntax

One of my favorite features in LogScale is the ability to use tab-to-complete when invoking query functions. There are hundreds of query functions available to you. They are [documented here](https://library.humio.com/falcon-logscale/syntax.html).

The tab-to-complete feature works automatically as you start typing in LogScale. When you see what you want, you can use the arrow keys and tab to leverage autocomplete.

![image_tab_to_complete_syntax_230327](https://user-images.githubusercontent.com/53878381/227954629-78a16281-f82f-4dfd-9705-b107fde2e6b6.png)
<div align="center">Tab to complete syntax</div>
<br/>

## Adding comments in query syntax

Adding comments to query syntax in-line is extremely useful and simple. Comments can be created by typing two forward slashes ( `//` ) in the LogScale search query bar. The comment will highlight in green. You can add as many comments as you’d like as you search. Here is a quick example:

`// Get all ProcessRollup2 events` <br/>
`#event_simpleName=ProcessRollup2` <br/>
`// Search for system User SID` <br/>
`| UserSid="S-1-5-18"` <br/>
`// Count total executions` <br/>
`| count(aid, as=totalExecutions)` <br/>

![image_commented_query_230327](https://user-images.githubusercontent.com/53878381/227955422-62165cc6-854b-4a88-9aee-312d38f491d9.png)
<div align="center">Example of commented query</div>
<br/>

Adding comments to your syntax is a great way to facilitate knowledge transfer and make query triage much easier.

## Handling timestamps
One very important thing to note is that LogScale functions expect epoch timestamps that include milliseconds and DO NOT account for them with a decimal point (ISO-8601). As an example, the following is a valid epoch timestamp in LogScale:

`1674233057235`

An easy rule is: epoch time stamps should have 13 digits and no decimal places. If they have only 10 digits, or contain 10 digits before the decimal point, you can simply multiply the target timestamp field by 1000.

`// Account for microseconds or remove decimal point in timestamp`  <br/>
`| myTimeStamp := myTimeStamp * 1000`

Once in the appropriate epoch format, timestamps can be converted using `formatTime` following [the instructions here](https://library.humio.com/falcon-logscale/functions-formattime.html). A quick example would be:

`#event_simpleName=ProcessRollup2`  <br/>
`// Convert ProcessStartTime to proper epoch format`  <br/>
`| ProcessStartTime := ProcessStartTime * 1000`  <br/>
`// Convert epoch Time to Human Time`  <br/>
`| HumanTime := formatTime("%Y-%m-%d %H:%M:%S.%L", field=ProcessStartTime, locale=en_US, timezone=Z)`  <br/>
`| select([ProcessStartTime, HumanTime, aid, ImageFileName])`  <br/>

![image_converting_time_230327](https://user-images.githubusercontent.com/53878381/227956019-559fa23e-2d77-4b63-9ff7-694257ced22f.png)
<div align="center">Converting time</div>
<br/>

**Important**: as you can see highlighted above, LogScale will automatically convert displayed timestamps to match your browsers default timezone. This default can be changed in your LogScale profile or you can change it ad hoc by using the dropdown selector. All timestamps are stored in UTC.

## Using the assignment operator

A very handy capability in LogScale is the use of the assignment operator. That’s this thing…

`:=`

In Event Search, we would typically use eval in places where the assignment operator is used in LogScale. Here is a quick example:

`| timeDelta := now() - (ProcessStartTime*1000)`

What this says is: assign the value of the field `timeDelta` the product of the current time minus the value or `ProcessStartTime` multiplied by `1000`.

## Simple aggregations using field list shortcuts

You can perform simple aggregations functions with the help of shortcuts located in the fields list on the left side of the screen. As an example, gather all user logon events for macOS:

`#event_simpleName=UserLogon event_platform=Mac`

On the left side of the screen, will be a list of the first 200 fields seen by LogScale. Let’s use the shortcuts — demarcated by three dots — to perform some aggregations. If we wanted to see the top UserName values, we could use the following:

![image_aggregation_shortcuts_230327](https://user-images.githubusercontent.com/53878381/227956593-ccde2a5d-7dfc-4798-9634-1cb3c191fa88.png)
<div align="center">Aggregation shortcuts</div>
<br/>

Any of the other available aggregates or shortcuts can be used on the results. Note that if you click an aggregation it auto-searches, however, you can SHIFT+click to append the aggregation to the bottom of any query you already have in the search bar.

## Regular Expressions (regex)

If you love regular expressions, you’re going to really love LogScale. Regular expressions can be invoked almost anywhere by encasing your regex in forward slashes. A quick example might be:

`#event_simpleName=ProcessRollup2 event_platform=Win ImageFileName=/\\(System32|SysWow64)\\/i`

The following looks for process execution events with an `ImageFileName` field that includes one of the following two values (with case insensitivity enabled): `\System32\` or `\SysWow64\`

A few important things to note:

A starting and trailing wildcard is assumed. You don’t need to add `.*` to the beginning or or the end of your regex. If you want a literal string-beginning or string-ending, you can anchor your regex with a `^` or `$` respectively (e.g. `/^powershell\.exe$/i`).

You can make your regex case insensitive by adding an `i` at the end of the statement outside of the trailing forward slash.

You’re free to include field extractions in-line as well. Example:

`#event_simpleName=ProcessRollup2 event_platform=Win ImageFileName=/\\(?<systemFolder>(System32|SysWow64))\\/i`  <br/>
`| groupBy([systemFolder, ImageFileName])`

## Using case statements

On occasion, you may want to leverage case statements to complete string substitutions within given fields. While there are several ways to accomplish this in LogScale, easiest and most common ways is below:

`| case {`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`UserIsAdmin=1 | UserIsAdmin := "True" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`UserIsAdmin=0 | UserIsAdmin := "False" ;`  <br/>
`* }`  <br/>

This is what we call a _destructive_ case statement. The statement looks at the field `UserIsAdmin` and, if the value of that field is “1,” it overwrites it with the string “True.” If the value of that field is “0,” it overwrites that value with “False.”

Non-destructive case statements can also be used:

`| case {`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`UserIsAdmin=1 | UserIsAdmin_Readable := "True" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`UserIsAdmin=0 | UserIsAdmin_Readable := "False" ;`  <br/>
`* }`  <br/>

Now, the statement looks at the field `UserIsAdmin` and, if the value of that field is “1,” it sets the value of a new string `UserIsAdmin_Readable` to “True.” If the value of that field is “0,” it sets the value of the new string `UserIsAdmin_Readable` to “False.”

![image_non_destructive_case_230327](https://user-images.githubusercontent.com/53878381/227958074-647f84ff-a53a-4946-ab80-37eae0e53b09.png)
<div align="center">Non-destructive case statement</div>
<br/>

A large list of case statement transforms, for those interested, can be found on CrowdStrike’s GitHub page [here](https://github.com/CrowdStrike/falcon-query-assets/tree/main/LogScale-and-FLTR/Queries/Falcon-Telemetry/Transforms).

## Leveraging saved queries as functions

In LogScale, users have the ability to save queries for fast and easy future reference. One extremely powerful capability LogScale also has is the ability to use saved queries as functions in new queries. Let’s use the example case statement from above.

We will run that case statement by itself and save it as a “Saved Query” with the name “ConvertUserIsAdmin.”

![image_saving_case_statement_query_230327](https://user-images.githubusercontent.com/53878381/227981022-e303aa4f-eaaa-4075-8a46-b2a0b6b0945e.png)
<div align="center">Saving case statement query</div>
<br/>

We can then invoke it in line:

`#event_simpleName=UserLogon`  <br/>
`| $UserIsAdmin()`  <br/>
`| select([aid, UserName, UserSid, UserIsAdmin, UserIsAdmin_Readable])`  <br/>

![image_invoking_saved_query_230327](https://user-images.githubusercontent.com/53878381/227981546-dcf26429-3434-48ed-b653-19c14f96f826.png)
<div align="center">Invoking saved query as a function</div>
<br/>

To be clear, Saved Queries can be complete queries with formatted output that you want to reference or parts of queries that you wish to invoke as functions. They are extremely flexible and powerful.

A large list of case statement transforms, for those interested, can be found on CrowdStrike’s GitHub page [here](https://github.com/CrowdStrike/falcon-query-assets/tree/main/LogScale-and-FLTR/Queries/Falcon-Telemetry/Transforms).

## Formatting query output with select

In LogScale, using the ``select`` function is akin to using `table` in Event Search. After you have a fully formed query, and want to organize output into a tabular format, an example is below:

`// Get all user logon events for User SID S-1-5-21-*`  <br/>
`#event_simpleName=UserLogon event_platform=Win UserSid="S-1-5-21-*"`  <br/>
`// Invoke saved query to enrich UserIsAdmin field`  <br/>
`| $ConvertUserIsAdmin()`  <br/>
`// Use select to output in tabular format`  <br/>
`| select([@timestamp, aid, ClientComputerName, UserName, LogonType, UserIsAdmin_Readable])`  <br/>

![image_output_select_aggregaation_230327](https://user-images.githubusercontent.com/53878381/227958811-1769c6df-a1f6-47f4-98df-be71ff966a6d.png)
<div align="center">Output of select aggregation</div>
<br/>

The function `table` still exists in LogScale, however, `select` is more efficient.

## Format query output with groupBy

One of the more powerful aggregate functions in LogScale is the use of `groupBy`. The function `groupBy` is akin to `stats` in Event Search. One thing to keep in mind when using `groupBy` is the use of parentheticals and square brackets. To invoke an aggregate function, you _open_ with parentheses. To perform that aggregation on multiple fields, you encase your fields or conditions in square brackets.

`#event_simpleName=ProcessRollup2 event_platform=Win ImageFileName=/\\powershell\.exe/i`  <br/>
`| groupBy(SHA256HashData, function=([count(aid, distinct=true, as=uniqueEndpoints), count(aid, as=totalExecutions), collect(CommandLine)]))`  <br/>

![image_groupby_aggregation_230327](https://user-images.githubusercontent.com/53878381/227959580-4a0a81ef-1616-4146-a98b-7b89f816bb46.png)
<div align="center">Use of groupBy aggregation</div>
<br/>

If we were to isolate the `groupBy` statement above to make the clustering a little easier to understand, it would look like this:

`| groupBy(SHA256HashData, function=([count(aid, distinct=true, as=uniqueEndpoints), count(aid, as=totalExecutions), collect(CommandLine)]))`

Note the use of the square brackets after invoking `function`. This is because we want to use multiple aggregations in this `groupBy`.

If you wanted to `groupBy` multiple fields, you would also use square brackets. As an example:

`| groupBy([SHA256HashData, FileName], function=([count(aid, distinct=true, as=uniqueEndpoints), count(aid, as=totalExecutions), collect(CommandLine)]))`

Note the first two fields specified immediately after `groupBy`.

The same principle would be applied if we wanted to collect multiple fields.

`| groupBy([SHA256HashData, FileName], function=([count(aid, distinct=true, as=uniqueEndpoints), count(aid, as=totalExecutions), collect([CommandLine, UserSid])]))`

Note how:

`collect(CommandLine)`

Becomes:

`collect([CommandLine, UserSid])`

This takes a little practice, but once mastered the syntax is logical and very easy to interpret. To assist, LogScale will insert a closing parenthesis or closing square bracket when you open one.

## Creating dynamic text boxes in queries

Another unique feature of LogScale is the ability to include editable text boxes in query syntax. When combined with Saved Queries, this becomes a quick and easy way to reuse queries when the target of a search — like usernames, hostnames, or Agent ID values — change, but the query needs to stay the same. Here is an example:

`// Get all DNS Request events`  <br/>
`#event_simpleName=DnsRequest`  <br/>
`// Use regex to determine top level domain`  <br/>
`| DomainName=/\.?(?<topLevelDomain>\w+\.\w+$)/i`  <br/>
`// Create search box for top level domain`  <br/>
`| topLevelDomain=?topLevelDomain`  <br/>
`// Count number of domain variations by top level domain`  <br/>
`| groupBy(topLevelDomain, function=(count(DomainName, distinct=true, as=domainVariations)))`  <br/>

As you can see, there is now an editable text box that will modify the search. It will default to a wild card, but analysts can enter criteria in here that will dynamically modify the search.

![image_dynamic_search_box_230327](https://user-images.githubusercontent.com/53878381/227960750-eb4f2c7d-7f8c-42d6-9eed-7f4575389738.png)
<div align="center">Dynamic search box with entry</div>
<br/>

Multiple dynamic search boxes can be added to queries as desired. The format is:

`FieldToSearch=?nameOfTextBox`

Note that `nameOfTextBox` can be changed to any string, but can not include spaces in this view (they can be edited in Dashboards).

## Using widget visualizations

Visualizing aggregated data with widgets can add additional context and assist in the creation of custom dashboards. When running a simple query, like this:

`#event_simpleName=OsVersionInfo`  <br/>
`| groupBy("ProductName")`

Selecting the desired widget from the drop down is all that’s required.

![image_bar_chart_widget_230327](https://user-images.githubusercontent.com/53878381/227961225-5ac6e1b5-92a8-4810-8afe-388972e96773.png)
<div align="center">Bar chart widget</div>
<br/>

LogScale will only allow you to select compatible widgets.

The desired visualization widget can also be specified in the query itself. As an example:

`EventType = "Event_ExternalApiEvent" ExternalApiType = "Event_DetectionSummaryEvent"`  <br/>
`| sankey(source="Tactic",target="Technique", weight=count(AgentIdString))`

![image_sankey_widget_230327](https://user-images.githubusercontent.com/53878381/227961615-c3188c4a-37cb-49a7-bf83-92e6a9846dc5.png)
<div align="center">Sankey widget</div>
<br/>

The “Save” button can be leveraged to add any query or widget to a custom dashboard.

## Customizing visualizations using the format pane

After creating a visualization, you can customize its appearance using the format pane on the right hand side of the screen. It’s identified by a paintbrush icon.

Let’s create a quick pie chart:

`EventType="Event_ExternalApiEvent" ExternalApiType="Event_DetectionSummaryEvent"`  <br/>
`| groupBy(Severity)`

![image_pie_chart_widget_230327](https://user-images.githubusercontent.com/53878381/227962030-fabdb159-075e-4aec-aa07-afac3d576d97.png)
<div align="center">Pie Chart widget</div>
<br/>

By clicking the paintbrush in the middle left, we can change view, color, and series options for our chart…

![image_format_pane_usage_230327](https://user-images.githubusercontent.com/53878381/227962320-9afc3801-c547-424f-8180-3d35680c3e96.png)
<div align="center">Format pane usage</div>
<br/>

When you select a visualization, the format pane will automatically adjust to include all available options. Please pick better colors than I did.

## Using match statements

Using the `match` function can be interchangeable with the `case` function. A good rule of thumb is: if you know the target field you want to transform exists, there are some performance advantages with using `match`. An example query using match might look like this:

`#event_simpleName=UserLogon event_platform=Lin`  <br/>
`| UserIsAdmin match {`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`1 => UserIsAdmin := "True" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`0 => UserIsAdmin := "False" ;`  <br/>
`}`  <br/>
`| select([@timestamp, UserName, UID, LogonType, UserIsAdmin])`  <br/>

Since the field `UserIsAdmin` will always be in the event `UserLogon`, using `match` can help improve the performance of large queries.

The format is:

`| targetField match {`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`value1 => targetField := "substitution1" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`value2 => targetField := "substitution2" ;`  <br/>
`}`  <br/>

## Using regular expression field extractions and matching

Regular expressions are an EXTREMELY powerful search tool and a core capability of LogScale. As mentioned in a previous section, regex can be invoked almost anywhere in LogScale using the query language. Below is a quick example of how to use a regular expression field extraction, combined with a case statement, to evaluate an application version. We’re looking for Chrome versions below 109.5414.

`// Get InstalledApplication events for Google Chrome`  <br/>
`#event_simpleName=InstalledApplication AppName="Google Chrome"`  <br/>
`// Get latest AppVersion for each system`  <br/>
`| groupBy(aid, function=([selectLast([AppVendor, AppName, AppVersion, InstallDate])]))`  <br/>
`// Use regex to break AppVersion field into components`  <br/>
`| AppVersion = /(?<majorVersion>\d+)\.(?<minorVersion>\d+)\.(?<buildNumber>\d+)\.(?<subBuildNumber>\d+)$/i`  <br/>
`// Evaluate builds that need to be patched`  <br/>
`| case {`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`majorVersion>=110 | needsPatch := "No" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`majorVersion>=109 AND buildNumber >= 5414 | needsPatch := "No" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`majorVersion<=109 AND buildNumber < 5414 | needsPatch := "Yes" ;`  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`majorVersion<=108 | needsPatch := "Yes" ;`  <br/>
`* }`  <br/>
`// Check for needed update  and Organize Output`  <br/>
`| needsPatch = "Yes"`  <br/>
`| select([aid, InstallDate, needsPatch, AppVendor, AppName, AppVersion, InstallDate])`  <br/>
`// Convert timestamp`  <br/>
`| InstallDate := InstallDate *1000`  <br/>
`| InstallDate := formatTime("%Y-%m-%d", field=InstallDate, locale=en_US, timezone=Z)`  <br/>

![image_evaluations_with_case_statements_230327](https://user-images.githubusercontent.com/53878381/227963566-f129ceca-e5f5-4a95-a825-f67b6f5374e4.png)
<div align="center">Evaluations with case statements</div>
<br/>

By default, when using regular expression extractions, they are strict. Meaning if the data being searched does not match, it will be omitted. A quick example would be:

`#event_simpleName=ProcessRollup2 ImageFileName=/\\(?<fileName>\w{3}\.\w{3}$)/i`

What this looks for is a file with a name that is three characters long and has an extension that is three characters long. If that condition is not matched, data is not returned:

![image_exclusionary_regex_230327](https://user-images.githubusercontent.com/53878381/227963907-9a7b62b0-6ca8-4f76-b505-6de37644671e.png)
<div align="center">Exclusionary regex</div>
<br/>

We can also use non-strict field extractions like so:

`#event_simpleName=ProcessRollup2 ImageFileName=/\\(?<fileName>\w+\.\w+$)/i`  <br/>
`| regex("(?<fourLetterFileName>^\w{4})\.exe", field=fileName, strict=false)`  <br/>
`| groupBy([fileName, fourLetterFileName])`  <br/>

The above looks for file names that contain four characters. If that does not match, that field is left as null.

![image_non_exclusionary_regex_230327](https://user-images.githubusercontent.com/53878381/227964207-7f45b120-44da-4481-bd4e-54ba9e996214.png)
<div align="center">Non-exclusionary regex</div>
<br/>

# Query Building 101

Now that we have documented some useful capabilities, let’s go over the basics of building a query.

First rule, if you can start you query using any field that is tagged (demarcated with a pound sign), do it! This allows LogScale to efficiently and ruthlessly discard large swaths of events that you are not interested in. The field used most often is `#event_simpleName`.

In the example below, we’ll look for any PowerShell execution on a Windows system that includes flags for an encoded command line and is being run by the system user.

Okay, so the first step is we need all Windows process execution events. The easiest and quickest way to get all those events and narrow the dataset is as follows:

`#event_simpleName=ProcessRollup2 event_platform=Win`

Next, we’ll look for all PowerShell executions:

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\powershell(_ise)?.exe/i`

In this instance, we're using a regex function on the field `ImageFileName` to look for the strings `powershell.exe` or `powershell_ise.exe`. The letter `i` outside of the trailing forward slash indicates that it should ignore case sensitivity.

Now, we want to find command line flags that are indicative of an encoded command being run. Since there are a few options, we’ll use regex to account for the different permutations of the target flag.

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-e(nc|ncodedcommand|ncoded)?\s+/i`

We need to capture the following flags (no pun intended):

* -e
* -enc
* -encodedcommand
* -encoded

Using regex, we can make a single statement that accounts for all of these.

If we wanted to get really fancy, we could pair this regex search with a string extraction to put the encoded command flag that was used in its own field. As an example:
 
`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-(?<encodedFlagUsed>e(nc|ncodedcommand|ncoded)?)\s+/i`  <br/>

This performs the same search previously used, however, it now stores the flag value in a field named `encodedFlagUsed`.

Per our search requirements, next is making sure this is being run by the system user:

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-(?<encodedFlagUsed>e(nc|ncodedcommand|ncoded)?)\s+/i`  <br/>
`| UserSid="S-1-5-18"`  <br/>

Finally, we will organize the output using groupBy to look for the least common command line variations and put them in ascending order of that count:

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-(?<encodedFlagUsed>e(nc|ncodedcommand|ncoded)?)\s+/i`  <br/>
`| UserSid="S-1-5-18"`  <br/>
`| groupBy([encodedFlagUsed, CommandLine], function=(count(aid, as=executionCount)))`  <br/>
`| sort(executionCount, order=asc)`  <br/>

Note, if you wanted to expand this to all users — not just the system user — you could delete or comment out the fourth line in the query like so:

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-(?<encodedFlagUsed>e(nc|ncodedcommand|ncoded)?)\s+/i`  <br/>
`// | UserSid="S-1-5-18"`  <br/>
`| groupBy([encodedFlagUsed, CommandLine], function=(count(aid, as=executionCount)))`  <br/>
`| sort(executionCount, order=asc)`  <br/>

You could also add a threshold, if desired with the test command:

`#event_simpleName=ProcessRollup2 event_platform=Win`  <br/>
`| ImageFileName=/\\powershell(_ise)?\.exe/i`  <br/>
`| CommandLine=/\-(?<encodedFlagUsed>e(nc|ncodedcommand|ncoded)?)\s+/i`  <br/>
`//| UserSid="S-1-5-18"`  <br/>
`| groupBy([encodedFlagUsed, CommandLine], function=(count(aid, as=executionCount)))`  <br/>
`| test(executionCount < 10)`  <br/>
`| sort(executionCount, order=asc)`  <br/>

We could trim the `CommandLine` string using `format` to only include the first 100 characters to make things more readable. We would add this before our final aggregation:

`| format("%,.100s", field=CommandLine, as=CommandLine)`

And now we have a complete query!

If we wanted to do some visualization, we could change our parameters a bit to look for outliers:

![image_final_output_trimmed_230327](https://user-images.githubusercontent.com/53878381/227965823-1e688083-691d-46b7-9bbf-1896a8bf7c2c.png)
<div align="center">Final output with trimmed CommandLine string</div>
<br/>

Based on this data, the use of the flags `enc` and `encodedCommand` (with that spelling) are not common in my environment. A hunting query, scheduled alert, or Custom IOA could be beneficial.

### Conclusion

Okay, so that's a pretty solid foundation. You can play around with the queries and concepts above as you're starting on your LogScale journey. Next week, we'll publish Part II of "The Basics" and include a few additional advanced concepts.

As always, happy hunting!




