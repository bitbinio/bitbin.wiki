All Bitbin specific configuration should reside in `bitbin.json` at the root of the project where assets will be managed.

### adapter

Specify which adapter will be used by Bitbin to sync files. This can be a separate `npm` module, but must be available in the scope of Bitbin's run path. If running Bitbin globally, the adapter must be installed globally as well.

### adapter_options

Options that are specific to the adapter being used. This is adapter meta-data that will be defined on each adapter.

### paths

Define one or more "glob" paths that Bitbin will use locally to install files from the remote adapter or to publish new files to the outbound adapter.