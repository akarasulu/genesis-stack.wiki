# Let's Talk Phases First

It is important to differentiate between different phases in the process.

## Configuration Phase

This is when we generate the needed configuration files. Values are extracted from different places depending on the mode of operation.

### Files Generated

The environment.yml configuration file and each machine definition's YAML configuration files govern how these target files are generated for environments and machine definitions. Before machine configuration files are generated environment configurations are generated and used to drive machine configuration file generation.

For each environment these files are generate or modified if already present:

- environment
- hosts
- ssh_config
- authorized_keys

For each machine definition in the environment these files are generated:

- preseed.cfg
- postinst
- postinst-in-target

## Packaging Phase

This phase builds the ISO installers and virtual machine images. It depends on the environment and machine definition **configuration** files. So this phase starts after the configuration phase has completed. This generates the following files for each machine definition:

- installer.iso

Virtual machine definitions will **ALSO** have the following files generated:

- image.qcow
- vagrant.box

## Testing Phase

This is an optional phase where the images and ISO installers are tested to see if they operate correctly. This may be conducted in the target environment, or in a separate development environment.

# Development, Testing, and Production Modes

Environment settings, images, and ISO installer configurations **SHOULD NOT** be changed without some testing process. They **SHOULD** be developed in a development environment then confirmed to operate in a staging area before being deployed to a live production environment.

## Development Mode

In development mode, developers will **MAY NOT** have access to the full infrastructure in production. If access is available then these services should leveraged. What are we talking about here?

- **images** builder host
- **approx** caching proxy service host
- **acng** (apt-cacher-ng), caching proxy service host
- **configs** web server host (for serving configurations)
- **ntp** server host
- **cdn** local Subutai CDN cache node host (includes all permutations for regions)
- **ansible** the Ansible server host (coupled with configs host) 
- **jump** the ssh jump server host
- **jenkins** the jenkins server host

A production environment will always provide these services and should have them in DNS. If you're developing inside the production environment you should be able to use some of these services: ntp, acng, cdn, approx, and acng. You'll need your development environment to provide the others. Settings for testing generated images and ISO installers will be different for your development environment.

> When in development mode, the dev branch is used for your environment and machine definitions. This is merged into your master branch and tested in a staging area before being released to live production environments.

To facilitate development a Vagrantfile is included to launch a virtual machine with all the required services installed. It's what actually builds the images and ISO installers. 

### Overrides and Substitutions

We realized early that environments need be version controlled on their own separate from genesis-stack. Users will store their environment and machine definitions in their own version control projects. No one wants to be constantly changing settings while switching from development to production and having the version control system have to constantly churn between values. Even a dev branch will be shared by multiple users so there needs to be additional customization. 

Over all settings in the settings.yml and environment settings in the environment.yml for each environment can be overridden using personal environment settings in the user's home directory under the root: `$HOME/.genesis-stack/`. `$HOME/.genesis-stack/settings.yml`, provides overrides for genesis-stack itself. A parallel hierarchy is used so just start this off by just copying your environments into the `$HOME/.genesis-stack/environments` directory and make modifications to personalize in there.

Sometimes these overrides don't help either especially while roaming. Then you have to change your settings from place to place. We added substitution variables to take the place of hardwired values that can be used in the environment.yml: although you can use these in your main environment settings file, they're mainly meant for personalized overrides. The mock environment uses them in the main environment configuration because its not meant for production. The substitution variables are:

- **$local** use the local machine's value for this field
- **$vm** use the virtual machine's value for this field

With substitutions and personal overrides you don't have to keep changing your environment configurations to keep developing and testing changes and adding new machine types into your stack. 

# QA Mode

Here the dev branch is merged into the master, and an identical to production environment **SHOULD** be used to test the images. 

# Production Mode


