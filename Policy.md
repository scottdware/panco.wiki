This page will help to show you how the CSV file is formatted when used to import and update rules in a policy.

* [Usage](https://github.com/scottdware/panco/wiki/Policy#usage)
* [CSV Structure](https://github.com/scottdware/panco/wiki/Policy#csv-structure)
* [Examples](https://github.com/scottdware/panco/wiki/Policy#examples)

## Usage

```
This command will allow you to import and export an entire security policy. When
importing, this allows you to create new rules, or modify existing values in rules.

See https://github.com/scottdware/panco/Wiki for more information

Usage:
  panco policy [flags]

Flags:
  -a, --action string        Action to perform; import or export
  -d, --device string        Firewall or Panorama device to connect to
  -g, --devicegroup string   Device Group name; only needed when ran against Panorama
  -f, --file string          Name of the CSV file to import/export to
  -h, --help                 help for policy
  -l, --location string      Rule location; pre or post when ran against Panorama (default "post")
  -u, --user string          User to connect to the device as
  -v, --vsys string          Vsys name when ran against a firewall (default "vsys1")
```

## CSV Structure

When importing a CSV to create rules or modify them, the file **_MUST_** have the following fields in this order:


`Name,Type,Description,Tags,SourceZones,SourceAddresses,NegateSource,SourceUsers,HipProfiles,DestinationZones,DestinationAddresses,NegateDestination,Applications,Services,Categories,Action,LogSetting,LogStart,LogEnd,Disabled,Schedule,IcmpUnreachable,DisableServerResponseInspection,Group,Targets,NegateTarget,Virus,Spyware,Vulnerability,UrlFiltering,FileBlocking,WildFireAnalysis,DataFiltering`

The easiest way to make the modifications all while adhering to this order, is to export the policy first (using the `--action export`), and then modifying that file.

Here is an example CSV file of a policy that has been exported:

[policy.csv](https://github.com/scottdware/panco-examples/blob/master/policy.csv)

And here is a screenshot of this policy:

[Screenshot: Policy](https://github.com/scottdware/panco-examples/blob/master/pa_policy.png)

## Importing and Modifying Rules

When you import (create) rules, or want to modify existing values of a rule, you **_DO NOT_** need to have every column that is listed above filled out with a value.  You still **_NEED_** them to be defined/listed, but they can be empty.

Any field that you want to add or modify you need to have a value there, but at the very least, you **_MUST_** have values in the following fields:

`Name`, `Type`, `Action`

## Examples

Based on the policy above, none of our rules have any security profiles configured. Let's say we want to add some (AV, Vulnerability, Wildfire, etc.), along with add a security profile to a couple of rules. Here is a CSV file that we will use to accomplise this:

[policy_add_profiles.csv](https://github.com/scottdware/panco-examples/blob/master/policy_add_profiles.csv)

As you can see in the file, we only have the `Name`, `Type`, `Action` and profile/group fields defined with the values we want to add. Once `panco` has imported this file, our policy should now reflect the security profiles that we defined:

[Screenshot: Policy with profiles](https://github.com/scottdware/panco-examples/blob/master/pa_policy_profiles.png)

---

Now let's add a couple of rules to our policy, and then add tags to a couple of existing ones. Here is the CSV file we will be using for this task:

[policy_add_rules.csv](https://github.com/scottdware/panco-examples/blob/master/policy_add_rules.csv)

As you can see in this file, we are doing the following:

* Add a rule that will deny traffic to gaming sites, as well as the `Gaming_Apps` application filter we have defined.
* Add a rule that will deny access to Reddit.
* Add a rule that will allow access to the `social-networking` URL category.
* Add the `Internet` tag to two existing rules: `Web_Browsing-APP` and `Web_Browsing-SVC`

Once we import this using `panco`, our policy will now reflect all of the changes we have done:

[Screenshot: Policy with all changes](https://github.com/scottdware/panco-examples/blob/master/pa_policy_final.png)