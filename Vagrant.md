# How Vagrant is used to build and deploy Ardana

Currently, Ardana's CI relies on Vagrant to bring up the VMs that make
a cloud, using details specified in the input model associated with
the specified cloud.

Vagrant is additionally used to bring up the build VMs used to build
venvs, although the SUSEification squad is working to transfer the
build process into IBS.

## Contents

*   [Anatomy of a HOS Vagrant Model](#user-content-anatomy-of-a-hos-vagrant-model)
*   [Logs from Vagrant operations](#user-content-logs-from-vagrant-operations)
*   [SSH'ing to a running cloud](#user-content-sshing-to-a-running-cloud)

## Anatomy of a HOS Vagrant Model

The `Vagrantfile` in a Ardana Vagrant Model directory is based around leveraging
the `ardana-dev-tools/lib/ardana_vagrant_helper.rb` ruby library to do
the actual definition of the `Vagrantfile` content, based upon the
`servers.yml` file specified in the
`ardana-input-model/2.0/ardana-ci/${cloud}/data` directory. The
_**roles**_ assigned to the servers in that file are used to determine
the memory, CPU and disk setup of the VMs created by Vagrant, as per
the hash tables near the top of the `ardana_vagrant_helper.rb`
file. Many of these allocations can be overridden using environment
variables as well.

## Logs from Vagrant operations

Logs for various vagrant operations can be found under
`ardana-dev-tools/logs/vagrant`:

  * `build-vagrant-vagrant-up.log` covers the bring-up and provisioning of the build VMs
  * `cloud-vagrant-up.log` covers the bring up and provisioning of the cloud VMs
  * `astack-ssh-config.log` covers the generation of the astack-ssh-config file, see below.

## SSH'ing to a running cloud

Once a cloud has been deployed, a file called `astack-ssh-config` will
be created in the
`ardana-dev-tools/ardana-vagrant-models/${cloud}-vagrant` which contains
all the relevant SSH config settings extracted from Vagrant. This is
done for 2 reasons:

1.  `ssh -F astack-ssh-config ${node}` is faster that `vagrant ssh ${node}`
1.  If `astack.sh` was run in CI mode, which is specified via the `--ci` option, then the login account name will be `ardanauser` rather than `stack` but if you don't have the necessary environment variable set when you run `vagrant ssh ${node}` then Vagrant will still try to use `stack` and fail.

So with the default setup, you can access the **deployer** node with:

    ssh -F /home/ardana/ardana-dev-tools/ardana-vagrant-models/deployerincloud-lite-vagrant/astack-ssh-config ccn-0001`

Compute nodes are **cpn-0001** and **cpn-0002** in this setup.
