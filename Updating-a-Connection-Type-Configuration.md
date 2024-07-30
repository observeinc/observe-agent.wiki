Due to some outstanding tech debt, its actually quite painful to modify the schema for a given Connection Type in the top level `observe-agent.yaml`. This document lists out the various steps that are all required when modifying the schema.


## Adding to the default `observe-agent.yaml` for each target OS

When installing the `observe-agent` the installer will grab the default config and put it in the right place on the target machine. If you're adding a new config field you'll need to add new default values for the fields in these default config files. 

[Linux](https://github.com/observeinc/observe-agent/blob/main/packaging/linux/config/observe-agent.yaml)

[Windows](https://github.com/observeinc/observe-agent/blob/main/packaging/windows/observe-agent.yaml)

## Adding to the `init-config` command + template

When running `init-config` the command will read out any existing values in the currently present config that is listed in the typing and schema and override them with any flags before inserting them into the template. All 3 of these components need to be updated with any new fields that need to be configurable through `init-config` (which is used by the integration tests and to generate the default config in various instructions). You also need to register the new config as a flag for the CLI to read in. 

[schema](https://github.com/observeinc/observe-agent/blob/55df2976e901e82664d099cd091096552f7e64c9/cmd/commands/initconfig/configschema.go)

[struct type](https://github.com/observeinc/observe-agent/blob/55df2976e901e82664d099cd091096552f7e64c9/cmd/commands/initconfig/initconfig.go#L31)

[command flags](https://github.com/observeinc/observe-agent/blob/55df2976e901e82664d099cd091096552f7e64c9/cmd/commands/initconfig/initconfig.go#L84)

[template](https://github.com/observeinc/observe-agent/blob/55df2976e901e82664d099cd091096552f7e64c9/cmd/commands/initconfig/observe-agent.tmpl)



 

