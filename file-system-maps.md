This page providers "maps" for navigating around Ardana's most
important directory trees and locating where the most important stuff
can be found when deploying Ardana via the [getting
started](getting-started) guide.

## Table of contents

*   [The host filesystem](#the-host-filesystem)
    *   [Directory containing git repos](#directory-containing-git-repos)
        *    [`ardana-dev-tools`](#ardana-dev-tools)
    *   [Cached artifacts used by build](#cached-artifacts-used-by-build)
*   [The deployer node](#the-deployer-node)
    *   [`/home/$ARDANAUSER`](#homeardanauser)
    *   [`/opt`](#opt)
*   [Cloud nodes](#cloud-nodes)

## The host filesystem

(e.g. when deploying Ardana virtualised)

### Directory containing git repos

This section details the contents of `$git`, i.e. whichever directory
you choose to clone the Ardana-Bootstrap git repos into.  It should
contain a minimum of three git repos which are required, and maybe
also three or more optional extras.

#### [`ardana-dev-tools`](https://github.com/ArdanaCLM/ardana-dev-tools)

This is the main control repo where all the action starts

*   [`README.md`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/README.md) - helpful but somewhat out-of-date primer guide
*   [`doc/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/doc) - useful docs, again potentially somewhat out-of-date
*   [`bin/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/bin) - deployment scripts; highlights include:
    *   [`astack.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/astack.sh) - the main deployment script
    *   [`cleanup-slave`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/cleanup-slave) - script to destroy Vagrant VMs and clean up
    *   [`build-venv.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/build-venv.sh) - build venvs
    *   [`update-venv.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/update-venv.sh) - (re)build one or more venvs and upload
        to the deployer; is a wrapper around `build-venv.sh`
    *   [`update-ansible.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/update-ansible.sh) - propagate changes in an ansible repo to the deployer
    *   [`deployer/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/bin/deployer) - scripts to be run on the deployer
        *   [`run-in-scratch.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/deployer/run-in-scratch.sh) - run a playbook
    *   [`build-distro-artifacts`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/build-distro-artifacts) -
        retrieves OS installation ISOs for hlinux/RHEL/SLES,
        Octavia amphora (VM image containing HAproxy); builds
        Vagrant boxes and hLinux `.ova`; stores in
        `~/.cache-ardana/master/images` (where `master` comes from
        the `defaultbranch` config value in
        [`.gitreview`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/.gitreview)
        at the top of this repo)
*   [`ansible/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/ansible) - all the ansible playbooks for bootstrapping deployment
    *   [`dev-env-install.yml`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/dev-env-install.yml) - set up host system environment
    *   [`get-ansible-sources.yml`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/get-ansible-sources.yml) and [`get-venv-sources.yml`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/get-venv-sources.yml) -
        clone/refresh git repos for sources into
        `~/.cache-ardana` directory (see below)
    *   [`venv-build.yml`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/venv-build.yml) - playbook to build venvs
    *   [`library_python/packager/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/ansible/library_python/packager) - defines the `install_package`
        module which the playbooks use to install venvs
    *   [`roles/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/ansible/roles)
        *   [`deployer/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/ansible/roles/deployer)
            *   [`templates/ardana-init.bash.j2`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/roles/deployer/templates/ardana-init.bash.j2) -
                the template for the bash script which is (with
                the traditional build/deployment model used by
                HLM) injected into the product release .iso and
                run by the customer at the beginning of the
                install to unpack things and start setting up the
                deployer node.  [The injection is done by
                `tasks/_create_deployer_tarball.yml` in this same
                `deployer` ansible
                role.](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/roles/deployer/tasks/_create_deployer_tarball.yml#L70)
*   `scratch-*/` (e.g. `scratch-master/`; the name comes from the
    `defaultbranch` config value in
    [`.gitreview`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/.gitreview)
    at the top of this repo) - contains all the build artifacts.
    Dynamically generated at build-time - not in git!
    *   `boxes/` - the Vagrant boxes
    *   `*.tgz` - the venvs
    *   `deployer_build/` - used to construct the product tarball
    *   `deployer_output/` - where the product tarball gets created
    *   `input-model/ardana-input-model` - ***export*** of the `ardana-input-model` git repo, created from either local `ardana-input-model` clone alongside `ardana-dev-tools` or automatically clone created from [`ansible/roles/product-ardana/defaults/deployer.yml`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ansible/roles/product-ardana/defaults/deployer.yml#L148); the local version should exist in these bootstrap environments.
        *   `2.0/ardana-ci/$cloudtype/data/`
            *   `servers.yml` defines servers for this cloud
            *   `control_plane.yml` and lots of other interesting
                files defining this cloud's properties
*   [`ardana-vagrant-models/${cloudtype}-vagrant/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/ardana-vagrant-models/)
    *   [`Vagrantfile`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/ardana-vagrant-models/deployerincloud-lite-vagrant/Vagrantfile) - defines the Vagrant environment for `$cloudtype`.
        `cd` to this directory in order to execute `vagrant` commands.
    *   `astack-ssh-config` - `ssh` config file which can be
        used via `ssh -F` to connect to Vagrant VMs more
        quickly than `vagrant ssh`; also will have correct user account
        even if you haven't set the appropriate env vars.
*   [`build-vagrant/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/build-vagrant) - a lightweight Vagrant environment that sets
    up `build-hlinux` and `build-sles` VMs which are used when
    building venvs
*   [`lib/`](https://github.com/ArdanaCLM/ardana-dev-tools/tree/master/lib)
    *   [`ardana_vagrant_helper.rb`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/lib/ardana_vagrant_helper.rb) - library which does most of the
        heavy lifting in defining the effect of the above `Vagrantfile`
*   `images/` - Vagrant box metadata
*   `logs/`
    *   `configProcessor/` - logs generated by the config processor
    *   `image-build/` - logs generated by the packer command
        when building vagrant box images
    *   `vagrant/` - logs generated by different vagrant based operations
        *   `build-vagrant-vagrant-up.log` covers the bring-up
            and provisioning of the build VMs
        *   `cloud-vagrant-up.log` covers the bring up and
            provisioning of the cloud VMs
        *   `astack-ssh-config.log` covers the generation of
            the `astack-ssh-config` file, see below.
    *   `venv/` - logs associated with the building of the
        venvs for the different platforms.

#### Repositories required during deployment from `astack.sh`

When deploying from git via
[`astack.sh`](https://github.com/ArdanaCLM/ardana-dev-tools/blob/master/bin/astack.sh),
you need to check out the following:

*   `ardana-input-model`
    *   `2.0/` - provides example and CI templates for standard ways to
        deploy the cloud; defines servers, networks, storage, services, etc.
        *   `examples/` - example configs which ship with the product
        *   `ardana-ci/` - configs used for testing via CI / development
*   `logging-ansible`

#### Other repositories

Other Ardana repositories can be cloned to the same directory which
contains `ardana-dev-tools`.  They are listed here, together with the
most interesting highlights of their contents.

*   `osconfig-ansible` (optional)
    *   `_osconfig-base.yml` - amongst other things, calls
        `ardana-ansible/roles/package-consumer/tasks/install.yml`
*   `ardana-ansible` (optional)
    *   `roles/package-consumer/tasks/install.yml` - bootstraps
        non-deployer nodes by unpacking the `packager` venv so that
        the `install_package` module can be used to install other venvs.
*   `nova-ansible` (optional)

### Cached artifacts used by build

These all live under `~/.cache-ardana/`:

*   `master/` (name comes from `defaultbranch` in
    `ardana-dev-tools/.gitreview` as for scratch directory above)
    *   `images/` - ISOs and VM disk images for hLinux, SLES etc.
*   `sources/` - git repos for all the sources of individual service components
    (ansible, UI, etc.)
    *   `bare/` - bare repos (no working trees)
    *   `master/` - working trees checked out at `master` or whatever
        the chosen branch is

## The deployer node

### `/home/$ARDANAUSER`

This is typically `/home/stack`, or `/home/ardanauser` in CI runs -
should be flexible since playbooks set

    ardanauser : "{{ ansible_env['USER'] }}"

*   `*.osrc` - files generated during deployment which can be `source`d to set OpenStack
    credentials (`OS_AUTH_URL` etc.)
*   `.ansible.cfg` - ansible config file
*   `.ansible/ansible.log` - log file for ansible run on this node
    (set by `.ansible.cfg`)
*   `openstack/` - git repo which tracks the entire configuration (and
    history thereof) of the deployed cloud's configuration. Meant to
    be altered by the customer (cloud operator).  Created by
    `git-00-initialise.yml` which is called from `ardana-init.bash`
    (see above).  Has 4 primary branches: `ardana`, `site` based on
    `ardana`, `cp-persistent`, and `ansible`.
    *   `examples` - example cloud definition templates that can be used by customer
    *   `ardana/` - product deployment code & configuration
        *   `services/` - definition of the services that can be used in the Ardana cloud
        *   **`ansible/` - Ansible code used during installation
            to set up the deployer.**  N.B. not all of this Ansible code is
            actually *run* during installation - much of it is simply copied to
            `~/scratch` (see below).
    *   `ardana-extensions/` - 3rd party extensions that are available to use when deploying a Ardana cloud
    *   `my_cloud/` - for a DevEnv/CI run this will be a copy of the corresponding `$CLOUD` under `~/ardana-ci/`
        *   `definition/` - contains the data for the input model.  It
            is the directory where you copy an example model (see HOS5.0 PDF doc
            page 272).
            *   `cloudConfig.yml` - high-level cloud settings, e.g. naming, auditing, dns & ntp config
            *   `data` - possibly structured YAML describing the cloud
        *   `html/` - generated static web pages showing more user-friendly
            view of deployed cloud's configuration
        *   `info/` - generated YAML showing more user-friendly
            description of deployed cloud's configuration
*   `ardana-ci/` - cloud definitions used for DevEnv/CI virtual clouds - _**NOT PART OF PRODUCT INSTALL**_
*   `scratch/` - staging area used by the deployment management
    tooling, created from err... scratch, by
    `roles/git-operations/tasks/_assemble-working-directory.yml` every
    time `ready-deployment.yml` is run.  **Not** tracked in git, and
    **not** supposed to be edited manually!
    *   `ansible/` - staging area for the `ansible` branch content
        *   `last/` - previous version of the configuration
        *   `next/` - "rendered" version of current (not next?!) version of the configuration
            in `~/openstack`
            *   `ardana/` - corresponds to the `openstack/ardana/` contents with following content added
                *   **`ansible/` - all the playbooks for deploying OpenStack**
                    *   **`site.yml` - the top-level playbook for deploying
                        and starting up the cloud** (skipped if `astack.sh`
                        was run with `--no-site`)
                    *   **`ardana-deploy.yml`,
                        `ardana-start.yml`,
                        `ardana-status.yml`,
                        `ardana-stop.yml`,
                        `ardana-reconfigure.yml`** etc. - top-level playbooks
                        created by `roles/deployer-setup/tasks/ardana-hooks-configure.yml`
                        (which is called from `ready-deployment.yml`)
                        from `roles/deployer-setup/files/{{ verb }}.list`
                        and `templates/ardana-{{ verb }}.yml.j2` by
                        `templates/hooks.yml.j2`, where `verb` is a lifecycle
                        operation like `deploy`, `start`, `stop`, `status` etc.
                        Some of these top-level playbooks are called by `site.yml`.
                    *   **`hosts/verb_hosts` - defines groupings of hosts to be
                        consumed by the playbooks**
                    *   **`host_vars` - per-host variables generated by the config processor**
                    *   **`group_vars` - per-group variables generated by the config processor**
            *   `my_cloud/` - corresponds to the `~/openstack/my_cloud` with following content added
                *   `stage/` - staging area for **rendered** configuration processor content such as content included in `ardana/ansible/`
    *   `.ansible/` - scratch dir used when constructing/updating the `ansible/` staging area
    *   `cp/` - staging area for the `cp-persistent` branch
    *   `.cp/` - scratch dir used when constructing/updating the `cp/` staging area
    *   `ardana/` - staging area for the `ardana` branch

### `/opt`

*   `/opt/ardana` - not used!
    *   For a short time, our new rpms were installing here, but
        we scrapped that idea in favour of `/usr/share/ardana`
*   `/opt/ardana_packager` rebranded from `/opt/hlm_packager`
    (`PACKAGE_CONSTANTS.REPO_DIR`)
    *   `/opt/ardana_packager/ardana` rebranded from `/opt/hlm_packager/hlm`
        *   in HLM, contains things like OS ISOs and repos
    *   `/opt/ardana_packager/ardana-0.9.0` rebranded from `/opt/hlm_packager/hos-5.0.0`
        *   this is where the unpacked venvs are stored, e.g.
        *   `/opt/ardana_packager/ardana-0.9.0/sles_venv`
            *   packages - text file indexing all the venvs

## Cloud nodes

(N.B. The deployer will often also be a cloud node, e.g. with the
`deployerincloud*` models.)

*   `/opt/stack` - keep the same for now? -- `/opt/stack` is not
    really FHS compliant though, but it's hardcoded in a bunch of
    places - probably easy to fix, but let's pick our battles
    carefully for now.
    *   `/opt/stack/venv` (`PACKAGE_CONSTANTS.INSTALL_DIR`)
        *   where the actual code lives (eg. `nova-20171129T110043Z` which is a venv dir)
    *   `/opt/stack/service` (`PACKAGE_CONSTANTS.SERVICE_DIR`)
        *   `/opt/stack/service/neutron` - symlink to currently used version of service
        *   `/opt/stack/service/neutron-2017blahblah`
            *   `etc/` - config
            *   `venv` - symlink to `/opt/stack/venv/neutron-2017blahblah`
