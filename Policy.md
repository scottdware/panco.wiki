This page will help to show you how the CSV file is formatted when used to import and update rules in a policy.

## CSV Structure

When importing a CSV to create rules or modify them, the file **_MUST_** have the following fields in this order:


`Name,Type,Description,Tags,SourceZones,SourceAddresses,NegateSource,SourceUsers,HipProfiles,DestinationZones,DestinationAddresses,NegateDestination,Applications,Services,Categories,Action,LogSetting,LogStart,LogEnd,Disabled,Schedule,IcmpUnreachable,DisableServerResponseInspection,Group,Targets,NegateTarget,Virus,Spyware,Vulnerability,UrlFiltering,FileBlocking,WildFireAnalysis,DataFiltering`

The easiest way to make the modifications all while adhering to this order, is to export the policy first (using the `--action export`), and then modifying that file.

Here is an example CSV file of a policy that has been exported:

[policy.csv](https://github.com/scottdware/panco-examples/blob/master/policy.csv)

And here is a screenshot of this policy:

![alt-text](https://raw.githubusercontent.com/scottdware/panco-examples/master/pa_policy.png, "Policy")

## Importing and Modifying Rules

When you import (create) rules, or want to modify existing values of a rule, you **_DO NOT_** need to have every column that is listed above filled out with a value.  You still **_NEED_** them to be defined/listed, but they can be empty.

Any field that you want to add or modify you need to have a value there, but at the very least, you **_MUST_** have values in the following fields:

`Name`, `Type`, `Action`

