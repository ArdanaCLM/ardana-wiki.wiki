# Getting started with Ardana

* [Scope](#scope)
* [The basic checklist for getting started](#user-content-the-basic-checklist-for-getting-started)
* [Useful Links](#user-content-useful-links)
* [Known Issues](#user-content-known-issues)
* [Clone the basic repos](#user-content-clone-the-basic-repos)
  * [Clone the other repos](#user-content-clone-the-other-repos)
* [Setting up your environment](#user-content-setting-up-your-environment)
  * [Specifying the site from which to retrieve artifacts and git repos](#user-content-specifying-the-site-from-which-to-retrieve-artifacts-and-git-repos)
  * [Using a newer version of Vagrant](#user-content-using-a-newer-version-of-vagrant)
  * [May need to workaround locale issues](#user-content-may-need-to-workaround-locale-issues)
* [Create your deployerincloud-lite cloud](#user-content-create-your-deployerincloud-lite-cloud)
  * [Connecting to your cloud via CLI or Horizon UI](#user-content-connecting-to-your-cloud-via-cli-or-horizon-ui)
  * [Creating a different cloud](#user-content-creating-a-different-cloud)
  * [Destroying a running cloud](#user-content-destroying-a-running-cloud)
* [Re-deploying using same inputs](#user-content-re-deploying-using-same-inputs)
* [Where to find logs](#user-content-where-to-find-logs)
  * [Ansible logs](#user-content-ansible-logs)
* [How astack.sh deploys a Cloud](#user-content-how-astacksh-deploys-a-cloud)
* [How Vagrant is used](#user-content-how-vagrant-is-used)
  * [Anatomy of a HOS Vagrant Model](#user-content-anatomy-of-a-hos-vagrant-model)
    * [Logs from Vagrant operations](#user-content-logs-from-vagrant-operations)
    * [SSH'ing to a running cloud](#user-content-sshing-to-a-running-cloud)
* [Working with a deployed cloud](#user-content-working-with-a-deployed-cloud)
  * [Updating ansible source in a deployed developer cloud](#user-content-updating-ansible-source-in-a-deployed-developer-cloud)
  * [Updating a venv in a deployed developer cloud](#user-content-updating-a-venv-in-a-deployed-developer-cloud)
  * [Find Horizon URL](#user-content-find-horizon-url)
  * [Recovering from crashed services](#user-content-recovering-from-crashed-services)
* [Additional Documentation Sources](#user-content-additional-documentation-sources)

## Scope

This document provides a quickstart guide for deploying Ardana using
the "legacy" installation mechanism which works very similar to how it
worked with HLM/HOS.  It's a rapidly moving target, so if you find
errors or omissions here, please fix them!

([We are also developing a "SUSE-ified" installation
mechanism](https://suse-jira.dyndns.org/secure/RapidBoard.jspa?rapidView=1164)
based on [rpms built in IBS (the Internal Build
Service)](https://build.suse.de/project/show/Devel:Cloud:8), but that
is an even more rapidly moving target.)

## The basic checklist for getting started

* Need an openSUSE Leap 42.2/2 or Ubuntu Trusty/Xenial system
* Need passwordless sudo setup for your account on your test system.
* Need git installed.
* Need to install SUSE certificates if you want to resolve the git SSL warning.
* Need ansible installed.
* Need network access to both gerrit.suse.provo.cloud and Provo site.
* Need your SSH keys and a username setup in your gerrit account.
* Patience during the initial runs that download large files.

## Useful Links

* Ardana [file system maps](file-system-maps) wiki page should help with navigating the files and directories mentioned in this guide
* Install SUSE certificates - http://ca.suse.de/gettingstarted/
* Cisco VPN - https://wiki.microfocus.net/index.php?title=SUSE-Development/OPS/Services/OpenVPN/Novell_Cisco_VPN
* R&D VPN - https://wiki.microfocus.net/index.php/Services_Team/Policies/openVPN

## Known Issues


## Clone the basic repos

You should create a new directory and clone the following git repos,
served by the ardana group, to your local system:

* [ardana/ardana-dev-tools.git](https://gerrit.suse.provo.cloud/ardana/ardana-dev-tools.git)
* [ardana/ardana-input-model.git](https://gerrit.suse.provo.cloud/ardana/ardana-input-model)

These git repos contain the necessary changes to allow you to run
the `astack.sh` command to create a `deployerincloud-lite` model based
cloud. It is a good idea to clone the ardana-input-model.git repo as
that speeds up vagrant commands such as `vagrant status` or `vagrant ssh`.

**NOTE: Additional local clones of Ardana repos must be cloned at the same level as the ardana-dev-tools.git repo.**

## Setting up your environment

At a minimum you shouldn't need to setup anything in your environment
to be able to use astack.sh. However there are some options available
to fine tune your workflow.

### Specifying the site from which to retrieve artifacts and git repos

Currently we only have one site, `provo` defined, and it is the default,
so you don't need to set a site. However for completeness you may want
to use the following:

    export ARDANA_SITE=provo

This sets Ansible's `site` variable which is used to look up a bunch
of per-site configuration defined in
`ardana-dev-tools/ansible/roles/dev-env/defaults/site-configs.yml`.

### Using a newer version of Vagrant

The default version of Vagrant (1.7.2) is quite old, and is dictated
by a need to maintain backwards compatibility with older HOS builds.

You can opt to use a newer one by setting up two environment variables
as follows:

    export ARDANA_DEVELOPER=true
    export ARDANA_VAGRANT_VERSION=1.8.7

NOTE: If you have previously built your vagrant plugins with Vagrant
1.7.x you will need to delete the vagrant gems area under
`~/.vagrant.d` or just delete the directory entirely if you have no
local state you wish to maintain.

NOTE: Version 1.9.8 can be used but seems to have issues with RHEL
computes if you enable them.

### May need to workaround locale issues

@jsuchome reported that `astack.sh` may not be happy with some locales
and you may need to set the LANG environment variable to overcome
this, e.g.

    export LANG=C

## Create your deployerincloud-lite cloud

Run this script:

    % ardana-dev-tools/bin/astack.sh deployerincloud-lite

This will create a three node cloud:

  * A single controller VM node that also acts as the deployer
  * 2 x compute VMs

NOTE: The default distro is still hLinux, so if you want SLES VMs you
will need to include `--sles-deployer --sles-control --sles-compute`;
this should be changed soon.

Alternatively try creating a `std-split` cloud which consists of 5 VMs
   * A dedicated deployer
   * 3 single node control planes, with shared Swift object storage
   ** 1 node DB/MQ cluster
   ** 1 node MML cluster
   ** 1 node OpenStack Core cluster
   ** 1 compute

There is also a new `dac-min` model support for which should merge soon
which is:
   * 1 controller node, that is also a deployer
   * 1 compute node

### Connecting to your cloud via CLI or Horizon UI

Once you have deployed your cloud you will need to log in to the
deployer node (`ccn-0001` in the case of `deployerincloud-lite`) to
obtain the basic admin credentials, e.g. `service.osrc` or
`keystone.osrc`, which can be used to manage relevant resources, or
create additional accounts.

Additionally if you look at the `OS_AUTH_URL` entry in those creds
files, you will see the IP address at which the Horizon UI can be
accessed, from the host system.

NOTE: You may need to retrieve the _**ardana**_ cert from the
deployer, and install it on the system where you are running your web
browser, similarly to the documented Debian/Ubuntu instructions [here
in the
README.md](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/README.md#installing-the-ca-certificate-for-the-tls-endpoints-into-the-deployer).

### Creating a different cloud

If you want to create one of the other clouds, e.g. `minimal`,
`deployerincloud`, or `standard`, then append the cloud name to the end
of the `astack.sh` command line, e.g.:

    % ardana-dev-tools/bin/astack.sh --sles-compute standard

NOTE: `standard` requires ~90G to setup & run reliably, so probably not
a good idea to play with on a system with only 64G RAM.

### Destroying a running cloud

You can destroy a running cloud, and cleanup your system by running
the `cleanup-slave` script, e.g.

    % ardana-dev-tools/bin/cleanup-slave

## Re-deploying using same inputs

If you have successfully deployed a cloud, and don't need to update
any of the components then you can quick deploy a new cloud using the
`--tarball` option to `astack.sh`.

For example if you deployed a `minimal` cloud previously to validate
that all the components build and deploy successfully, with this
command:

    % ardana-dev-tools/bin/astack.sh --sles minimal

Then you can re-deploy as a `deployerincloud-lite`, without having to
rebuild anything, as follows:

    % ardana-dev-tools/bin/cleanup-slave
    % mv ardana-dev-tools/scratch-master/deployer_output/ardana-0.9.0-2017*.tar .
    % ardana-dev-tools/bin/astack.sh --no-setup --tarball $(readlink -e ardana-0.9.0-2017*.tar | sort | tail -1)  --sles-compute deployerincloud-lite


This will re-use the _**deployer tarball**_ from the previous run, and
skip the setup and build phases, and just provision the cloud, and
deploy it.

NOTE: If you previously did not specify either `--sles` or
`--sles-compute` the existing tarball won't contain SLES venvs, and
cannot be used to deploy SLES computes.

---

## Where to find logs

The `ardana-dev-tools` tooling creates logs under the
`ardana-dev-tools/logs` directory:

* `image-build` - logs generated by the packer command when building vagrant box images
* `vagrant` - logs generated by different vagrant based operations
* `venv` - logs associated with the building of the venvs for the different platforms.

### Ansible logs

The logs associated with _**ansible**_ operations run on the deployer
node can be found in the `~/.ansible/logs` on the deployer node.

---

## How `astack.sh` deploys a Cloud

The `astack.sh` script drives a number of other scripts to setup the
specified cloud, i.e. the following phases:

  * Setup
      * NOTE: This phase can be skipped on subsequent runs using the `--no-setup` option to `astack.sh`
      * Sets up system environment (by running `ardana-dev-tools/ansible/dev-env-install.yml` playbook).
          * Installs Vagrant
          * Installs & sets up kvm & libvirt
          * Creates an ansible 1.9 based venv to use when running `ansible-playbook` operations
            (make sure to run `source ardana-dev-tools/tools/venvs/ansible/bin/activate`
            if you are running playbooks directly)
  * Build
      * NOTE: This phase can be skipped on subsequent runs using the `--no-build` option to `astack.sh`
      * Implemented in the `ardana-dev-tools/bin/build-venv.sh` script
      * Will trigger some of setup operations if needed, on first run
          * Ensures most required artifacts have been downloaded
              * Some may be downloaded later if needed
          * Creates Vagrant boxes for specified platforms
      * Clones (or refreshes) the git repos for the sources backing the venvs
          * Implemented in the `ardana-dev-tools/ansible/get-venv-sources.yml` playbook
          * Uses a `git` server corresponding to `ARDANA_SITE` (see above)
          * NOTE: Can be skipped by setting `ARDANA_GIT_UPDATE=no` in environment, or by specifying `--no-checkout` when running `build-venv.sh` directly.
      * Brings up, using Vagrant, required build VMs to build the venvs needed to deploy a cloud
      * Runs the `ardana-dev-tools/ansible/venv-build.yml` playbook to build venvs.
  * Cloud Provision
      * Bring up the specified cloud, using Vagrant
          * Uses the `servers.yml` file in the associated cloud definition (e.g. `./scratch-master/input-model/ardana-input-model/2.0/hp-ci/deployerincloud-lite/data/servers.yml`) to specify the VMs in the cloud
      * During provisioning of the _**deployer**_ VM (which may not be called `deployer`) will trigger the creation of the product tarball (FIXME: this isn't part of the Build phase for historical reasons; that technical debt will probably have to be addressed as we move the Build phase into OBS)
          * Contains ansible sources
              * Clones (or refreshes) the ansible sources git repos using `ardana-dev-tools/ansible/get-ansible-sources.yml` playbook
              * Can be skipped by setting `ARDANA_GET_UPDATE=no` in environment
          * Contains venv repos for each platform, including manifests descripting venvs
          * Contains generated `hos-init.bash` script used to install product tarball bits and setup deployer environment
          * NOTE: Can be skipped by specifying `--tarball ${absolute_path_to_deployer_tarball}` when running astack.sh
      * Uploads the product tarball to the deployer node and unpacks it to `/home/$ARDANAUSER`
      * Runs the `hos-init.bash` script from the unpacked product tarball
          * Sets up venv repos
          * Sets up `~/helion` git repo and other product areas under the deployment account on the deployer
          * Deletes itself and the other artifacts from the unpacking
  * Cloud Configure
      * NOTE: This phase can be skipped on subsequent runs using the `--no-config` option to `astack.sh`
      * Copies specified cloud model from `ardana-input-model/2.0/hp-ci` to `~/helion/my_cloud/definition` on deployer and commits it into the `~/openstack` git repo.
      * Configures the specified cloud by running the `config-processor-run.yml` playbook from the `~/openstack/ardana/ansible` directory on the deployer to compile the specified cloud definition
      * Sets up deployment scratch area by running the `ready-deployment.yml` playbook from the `~/openstack/ardana/ansible` directory on the deployer to construct `~/scratch/ansible/next/ardana/ansible`.
          * The scratch area consists of the ansible sources found under `~/openstack/ardana/ansible` and the configuration processor generated `hosts/verb_hosts` file and  `host_vars` and `group_vars` hierarchies.
  * Cloud Deploy
      * NOTE: This phase can be skipped on subsequent runs using the `--no-site` option to `astack.sh`
      * Runs the `site.yml` playbook from the `~/scratch/ansible/next/ardana/ansible` area to deploy the specified cloud.

---

## How Vagrant is used

Vagrant is used to bring up the VMs that make a cloud, using details
specified in the input model associated with the specified cloud.

Additionally Vagrant is used to bring up the build VMs used to build venvs.

### Anatomy of a HOS Vagrant Model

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

#### Logs from Vagrant operations

Logs for various vagrant operations can be found under
`ardana-dev-tools/logs/vagrant`:

  * `build-vagrant-vagrant-up.log` covers the bring-up and provisioning of the build VMs
  * `cloud-vagrant-up.log` covers the bring up and provisioning of the cloud VMs
  * `astack-ssh-config.log` covers the generation of the astack-ssh-config file, see below.

#### SSH'ing to a running cloud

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

---

## Working with a deployed cloud

When you run `astack.sh`, and either specify a cloud, or use the
default one, which should be `deployerincloud-lite` for the Bootstrap
work, this means you will use the Vagrant "model" as specified in the
`ardana-dev-tools/ardana-vagrant-models/${cloud}-vagrant` directory.

### Updating ansible source in a deployed developer cloud

A utility script has been provided to allow you to update the ansible
sources in a deployed developer cloud, and can be used as followed:

1. Update your ansible sources appropriately, e.g. clone & edit
   appropriate sources repo such as `nova-ansible`.
1. Change to the `ardana-dev-tools/ardana-vagrant-models/${cloud}-vagrant` directory
1. Run `../../bin/update-ansible.sh ${ansible_repo_name}`
   * If you want to run a specific playbook to deploy the updating the
     ansible sources, you can specify it on the end of the command line,
     e.g. `../../bin/update-ansible.sh nova-ansible nova-deploy.yml`

### Updating a venv in a deployed developer cloud

A utility script has been provided to allow you to update a venv in a
deployed developer cloud, and can be used as followed:

1. Update your venv sources appropriately, e.g. clone & edit appropriate sources repos
1. Change to the `ardana-dev-tools/ardana-vagrant-models/${cloud}-vagrant` directory
1. Run `../../bin/update-venv.sh ${venv}`
   * If you want to run a specific playbook to deploy the updated
     venv, you can specify it on the end of the command line,
     e.g. `../../bin/update-venv.sh nova nova-deploy.yml`
   * If you want to update the venv for a platform other than the
     default hlinux, i.e. update `nova` venv used on SLES computes,
     remember to include the `--sles` option when running
     `update-venv.sh`.

### Find Horizon URL

1. SSH into the deployer (`ssh -F ./astack-ssh-config ccn-0001`), and
   search in the `service.osrc` for the `OS_AUTH_URL` and
   `OS_PASSWORD`
1. In your local host create a tunnel: `ssh -N -L 8443:IP_AUTH_URL:443
   ardana@IP_YOUR_SLOT`
1. Point your browser to https://localhost:8443
1. Use the triplet (default/admin/OS_PASSWORD) to login

### Recovering from crashed services

Due to `deployerincloud-lite` running with a minimal RAM profile, you
may find that services on your controller get killed by the kernel
OOM-killer if running for a long time.  You can restart them with
something like:

    cd ~/scratch/ansible/next/ardana/ansible
    ansible-playbook -i hosts/verb_hosts keystone-start.yml

However, if `mysqld` crashed, it might be trickier to recover.  In
this case, do:

    cd ~/scratch/ansible/next/ardana/ansible
    ansible-playbook -i hosts/verb_hosts percona-bootstrap.yml

and carefully follow the instructions.  Usually this translates to
needing to do:

    sudo service mysql stop
    sudo /etc/init.d/mysql bootstrap-pxc
    sudo service mysql restart
    cd ~/scratch/ansible/next/ardana/ansible
    ansible-playbook -i hosts/verb_hosts percona-start.yml

You should also ensure that
[`rabbitmq`](https://git.suse.provo.cloud/cgit/ardana/mq-ansible/tree/rabbitmq-start.yml?h=hp/opensource),
`haproxy` and `keepalived` (controlled by [`FND-CLU-*`
roles](https://git.suse.provo.cloud/cgit/ardana/cluster-ansible/tree/FND-CLU-start.yml?h=hp/opensource)
which refer to the cluster foundation),
[`apache`](https://git.suse.provo.cloud/cgit/ardana/cluster-ansible/tree/FND-AP2-start.yml?h=hp/opensource),
and
[`keystone`](https://git.suse.provo.cloud/cgit/ardana/keystone-ansible/tree/keystone-start.yml?h=hp/opensource)
are all running, since without them nothing else will work:

    cd ~/scratch/ansible/next/ardana/ansible
    ansible-playbook -i hosts/verb_hosts \
        rabbitmq-start.yml \
        FND-CLU-start.yml \
        FND-AP2-start.yml \
        keystone-start.yml

You can see the full ordered list of services in
`~/scratch/ansible/next/ardana/ansible/ardana-start.yml` which is
dynamically generated from `ardana-start.yml.j2` in the
`ardana-ansible` repo.

---

## Additional Documentation Sources
[ardana-dev-tools/README.md](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/README.md)
[Possibly out-dated astack.sh
docs](http://docs.suse.provo.cloud/ardana-dev-tools/doc/build/html/)
- not maintained recently.
[Helion OpenStack 5.0 Docs](https://docs.hpcloud.com/hos-5.x/) - Ardana predecessor