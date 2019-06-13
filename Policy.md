This page will help to show you how the CSV file is formatted when used to import and update rules in a policy.

## Exporting

When specifying the `--action export` option, you can export an entire security policy from a device, PANOS or Panorama. The CSV file will have the following fields:


`Name,Type,Description,Tags,SourceZones,SourceAddresses,NegateSource,SourceUsers,HipProfiles,DestinationZones,DestinationAddresses,NegateDestination,Applications,Services,Categories,Action,LogSetting,LogStart,LogEnd,Disabled,Schedule,IcmpUnreachable,DisableServerResponseInspection,Group,Targets,NegateTarget,Virus,Spyware,Vulnerability,UrlFiltering,FileBlocking,WildFireAnalysis,DataFiltering`

Here is an example file of a policy on a firewall that has been exported:

[policy.csv](https://github.com/scottdware/panco-examples/blob/master/policy.csv)

