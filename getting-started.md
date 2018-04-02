# Getting started with Ardana

* [Scope](#scope)
* [The basic checklist for getting started](#the-basic-checklist-for-getting-started)
* [Useful Links](#useful-links)
* [Known Issues](#known-issues)
* [Clone the basic repos](#clone-the-basic-repos)
  * [Clone the other repos](#clone-the-other-repos)
* [Setting up your environment](#setting-up-your-environment)
  * [Specifying the site from which to retrieve artifacts and git repos](#specifying-the-site-from-which-to-retrieve-artifacts-and-git-repos)
  * [Using a newer version of Vagrant](#using-a-newer-version-of-vagrant)
  * [May need to workaround locale issues](#may-need-to-workaround-locale-issues)
* [Create your deployerincloud-lite cloud](#create-your-deployerincloud-lite-cloud)
  * [Connecting to your cloud via CLI or Horizon UI](#connecting-to-your-cloud-via-cli-or-horizon-ui)
  * [Creating a different cloud](#creating-a-different-cloud)
  * [Destroying a running cloud](#destroying-a-running-cloud)
* [Re-deploying using same inputs](#re-deploying-using-same-inputs)
* [Where to find logs](#where-to-find-logs)
  * [Ansible logs](#ansible-logs)
* [How astack.sh deploys a Cloud](#how-astacksh-deploys-a-cloud)
* [How Vagrant is used](#how-vagrant-is-used)
* [Working with a deployed cloud](#working-with-a-deployed-cloud)
* [Additional Documentation Sources](#additional-documentation-sources)

## Scope

This document provides a quickstart guide for deploying Ardana using
the "legacy" installation mechanism which works very similar to how it
worked with HLM/HOS.  It's a somewhat moving target, so if you find
errors or omissions here, please fix them!

## Alternative deployment route

As an alternative to the method documented below, there is also a
["SUSEified" installation
mechanism](https://github.com/SUSE-Cloud/automation/blob/master/docs/ardana/testing.md)
developed by the [SUSEification
Squad](https://suse-jira.dyndns.org/secure/RapidBoard.jspa?rapidView=1164)
based on [rpms built in IBS (the Internal Build
Service)](https://build.suse.de/project/show/Devel:Cloud:8).  That is
an even more rapidly moving target, but it is the way that Ardana will
be distributed in SOC8, so it's recommended to try that unless you
have a specific reason to use `astack.sh` (of which there are many and
will probably continue to be for quite a long time).

## Quick comparison of the deployment techniques

| Ardana deployment technique | `astack.sh` | `ardana-job` |
| --------------------------- | ----------- | -------------|
| Documentation | This page (see below) | [doc in `automation` repo](https://github.com/SUSE-Cloud/automation/blob/master/docs/ardana/testing.md) |
| Mode | "Legacy", like HLM if using --c8-hos, "suseified" if using --c8 | "Non-legacy" / "SUSEified" |
| Ease of use | Fairly easy | Very easy (just trigger Jenkins job) |
| Can supply local repositories for testing work in progress before install | Yes | No |
| Can log in and modify cloud | Yes | Yes |
| Flexibility of configuration | Very flexible | Opinionated, not yet flexible |
| Runs on | any `libvirt` hypervisor | [ECP](https://engcloud.prv.suse.net/project/instances/) |
| CI | triggered automatically via Gerrit reviews (gozer) | **none yet** |
| Developer testing | Manually run `astack.sh` | Manually run Jenkins job |
| Input models supported | Several | `deployerincloud-lite` and `std-min` (will increase soon) |
| Build phase | Builds product artifacts and ISO itself | None (relies on IBS to build packages) |
| Productizable artifacts delivered from build phase to deploy/test phase | ISO containing tarballs, specified rpm repos | IBS-built ISO [unpacked](http://provo-clouddata.cloud.suse.de/repos/x86_64/SUSE-OpenStack-Cloud-8-devel-staging/) to clouddata server |
| Installation of venvs | From tarballs or rpms | From rpms built in IBS |
| Source of installation bootstrap script | [`ardana-init.bash.j2` in Gerrit](https://gerrit.suse.provo.cloud/gitweb?p=ardana/ardana-dev-tools.git;a=blob;f=ansible/roles/deployer/templates/ardana-init.bash.j2;hb=HEAD) | [`ardana-init.bash` in `D:C:8:S` ](https://build.suse.de/package/view_file/Devel:Cloud:8:Staging/ardana-ansible/ardana-init.bash?expand=1) |
| `deployer_media_legacy_layout` Ansible variable | `true` | `false` |

We hope to unify these approaches together over the next few months.

## The basic checklist for getting started

* Need an openSUSE Leap 42.2/2 or Ubuntu Trusty/Xenial or SLES 12 SP3 system
* Need passwordless sudo setup for your account on your test system.
  (Described in ardana-dev-tools/README.md)
* Need git installed.
  * Also, if planning to do development and submit reviews, install git-review (available in YaST).
* Need to [install SUSE certificates](http://ca.suse.de/gettingstarted/)
  if you want to resolve the git SSL warning.
* Need python-devel and libopenssl-devel installed (from YaST on SLES).
* Need Ansible installed.  You can get this from
  [the `Cloud:OpenStack:Pike` project in OBS](https://download.opensuse.org/repositories/Cloud:/OpenStack:/Pike/).
  Or `sudo pip install "ansible==1.9.6"` on SLES.
* Need network access to both gerrit.suse.provo.cloud and Provo site
  (see info on the
  [Cisco VPN](https://wiki.microfocus.net/index.php?title=SUSE-Development/OPS/Services/OpenVPN/Novell_Cisco_VPN)
  and [R&D VPN](https://wiki.microfocus.net/index.php/Services_Team/Policies/openVPN)).
* Need your SSH keys and a username setup in your gerrit account.
* On a fresh SLES install, validate vagrant is installed (1.7.4 works) and that
  the user is part of the libvirt group.
  * Run `usermod -a -G libvirt <username>` if needed, and logout/login.
* For some setups, may need to verify
  [nested virtualization](https://docs.openstack.org/devstack/latest/guides/devstack-with-nested-kvm.html)
  is enabled.
* Patience during the initial runs that download large files.

## Useful Links

* Ardana [file system maps](file-system-maps) wiki page should help with navigating the files and directories mentioned in this guide

* [astack.sh README file](http://git.suse.provo.cloud/cgit/ardana/ardana-dev-tools/tree/README.md)

## Known Issues

There are no known issues - Ardana is perfectly working and guaranteed
100% free of bugs.  Let's ship it!

## Clone the basic repos

You should create a new directory and clone the following git repos,
served by the ardana group, to your local system:

* [ardana/ardana-dev-tools.git](https://gerrit.suse.provo.cloud/ardana/ardana-dev-tools.git)
* [ardana/ardana-input-model.git](https://gerrit.suse.provo.cloud/ardana/ardana-input-model)

These git repos contain the necessary changes to allow you to run
the [`astack.sh`](astack.md) command to create a `deployerincloud-lite` model based
cloud. It is a good idea to clone the `ardana-input-model.git` repo, as
that speeds up vagrant commands such as `vagrant status` or `vagrant ssh`.

**NOTE: Additional local clones of Ardana repos must be cloned at the
same level as the ardana-dev-tools.git repo. This is especially useful
for testing WIP, such as a change to a -ansible repo, as these additional
local clones are picked up and used in the deployment.**

## Setting up your environment

At a minimum you shouldn't need to setup anything in your environment
to be able to use `astack.sh`. However there are some options available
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

The default distro is now SLES.

Alternatively try creating a `std-split` cloud which consists of 5 VMs
   * A dedicated deployer
   * 3 single node control planes, with shared Swift object storage
       * 1 node DB/MQ cluster
       * 1 node MML cluster
       * 1 node OpenStack Core cluster
   * 1 compute

There is also a new `dac-min` model which is:

   * 1 controller node, that is also a deployer
   * 1 compute node

### Connecting to your cloud via CLI or Horizon UI

See [Working with a deployed cloud](working-with-a-deployed-cloud).

### Creating a different cloud

If you want to create one of the other clouds, e.g. `minimal`,
`deployerincloud`, `std-min`, or `standard`, then append the cloud name to
the end of the `astack.sh` command line, e.g.:

    % ardana-dev-tools/bin/astack.sh --c8 standard

NOTE: `standard` requires ~90G to setup & run reliably, so probably not
a good idea to play with on a system with only 64G RAM.  `std-min` is
recommended for smaller deployments.

### Destroying a running cloud

You can destroy a running cloud, and cleanup your system by running
the `cleanup-slave` script, e.g.

    % ardana-dev-tools/bin/cleanup-slave

## Re-deploying using same inputs

If you have successfully deployed a cloud, and don't need to update
any of the components then you can quick deploy a new cloud using the
`--tarball` option to `astack.sh`.  Alternately you can use the 
`--no-artifacts` to avoid downloading the ISOs or other inputs if you
have already successfully deployed.

For example if you deployed a `minimal` cloud previously to validate
that all the components build and deploy successfully, with this
command:

    % ardana-dev-tools/bin/astack.sh --c8 dac-min

Then you can re-deploy as a `deployerincloud-lite`, without having to
rebuild anything, as follows:

    % ardana-dev-tools/bin/cleanup-slave
    % mv ardana-dev-tools/scratch-master/deployer_output/ardana-0.9.0-2017*.tar .
    % ardana-dev-tools/bin/astack.sh --no-setup --tarball $(readlink -e ardana-0.9.0-2017*.tar | sort | tail -1)  --c8 deployerincloud-lite


This will re-use the _**deployer tarball**_ from the previous run, and
skip the setup and build phases, and just provision the cloud, and
deploy it.

NOTE: If you need to test with RHEL support, look for the --rhel 
and --rhel-compute options in the README.md.

## Where to find logs

See [the wiki page on logs](logs).

## How `astack.sh` deploys a Cloud

See [the wiki page on `astack.sh`](astack.sh).

## How Vagrant is used

See [the wiki page on Vagrant](Vagrant).

## Working with a deployed cloud

See [Working with a deployed cloud](working-with-a-deployed-cloud).

## Additional Documentation Sources
* [ardana-dev-tools/README.md](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/README.md)

* [Possibly out-dated astack.sh
  docs](http://docs.suse.provo.cloud/ardana-dev-tools/doc/build/html/)

* not maintained recently.
  * [Helion OpenStack 5.0 Docs](https://docs.hpcloud.com/hos-5.x/) - Ardana predecessor
