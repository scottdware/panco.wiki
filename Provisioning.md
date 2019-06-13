Using the `provision` command allows you to use default, best practice configuration templates to load into a device. These templates were created by Palo Alto Networks and are a part of their [IronSkillet](https://github.com/PaloAltoNetworks/iron-skillet) repository. You can also use a local file on your machine, or fetch a remote one using HTTP.

When using [IronSkillet](https://github.com/PaloAltoNetworks/iron-skillet) configs to provision a device, currently only the pre-built [`loadable_configs`](https://github.com/PaloAltoNetworks/iron-skillet/tree/panos_v8.0/loadable_configs) are an option at this time. Defining custom values will have to be done manually, but are coming in a future release of `panco`.

* [Usage](https://github.com/scottdware/panco/wiki/Provisioning#usage)

## Usage

```
This command will allow you to configure your device with best practice templates that have
been setup by Palo Alto Networks, in their IronSkillet Github repository. You can also choose to load a
config file locally, or from a remote source using HTTP. Only the pre-built "loadable_configs" are an
option at this time.

When using IronSkillet as the source (--source ironskillet), you will need to specifcy a couple of options:

'--os' must be either "panos" or "panorama"
'--config' can be one of: "aws", "azure", "gcp", "dhcp" or "static"

If you do not specify the --load flag, the the configuration will only be transferred to the device, where you
will have to load it manually. If you specify the --load flag, then the configuration will be loaded automatically,
but will still need to be manually committed.

See https://github.com/scottdware/panco/Wiki for more information

Usage:
  panco provision [flags]

Flags:
  -c, --config string   IronSkillet config to use - aws|azure|gcp|dhcp|static (default "static")
  -d, --device string   Device to connect to
  -f, --file string     Name of the XML config file to use - only used when source is local or remote
  -h, --help            help for provision
  -l, --load            Load the file into the running-config - use with caution
  -o, --os string       Device OS - only used when source is ironskillet; panos or panorama
  -s, --source string   Source of config - ironskillet, local or remote
  -u, --user string     User to connect to the device as
```