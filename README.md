<!-- vale Canonical.007-Headings-sentence-case = NO -->

# GitHub runner image builder operator

> [!WARNING]
> **Deprecated — development has stopped**
>
> Development of [github-runner-image-builder](https://charmhub.io/github-runner-image-builder) has stopped.
> For the recommended GitHub runner solution, use [github-runner-garm](https://charmhub.io/garm).
> See [canonical/github-runner-operators](https://github.com/canonical/github-runner-operators)
> for its source code.

<!-- vale Canonical.007-Headings-sentence-case = YES -->
<!-- Use this space for badges -->

A Juju charm that provides the GitHub runner workload embedded snapshot image to the
[GitHub runner](https://charmhub.io/github-runner) charm. This charm is deployed as a VM and works
on top of OpenStack infrastructure.

Like any Juju charm, this charm supports one-line deployment, configuration, integration, scaling,
and more. For Charmed GitHub runner image builder, this includes support for configuring:

- Multi-arch
- Multi Ubuntu bases
- Juju/MicroK8s snap channels
- External scripts

For information about how to deploy, integrate, and manage this charm, see the Official
[CharmHub Documentation](https://charmhub.io/github-runner-image-builder).

## Get started

<!--Briefly summarize what the user will achieve in this guide.-->

Deploy GitHub runner image builder with GitHub runners.

<!--Indicate software and hardware prerequisites-->

You'll need a working [OpenStack installation](https://microstack.run/docs/single-node) with
flavors for the builder VM.

Recommended builder VM resources:

<!-- vale Canonical.013-Spell-out-numbers-below-10 = NO -->
- 2 vCPUs
- 8 GiB RAM
- 20 GiB disk

Minimum accepted builder VM resources:

- 2 vCPUs
- 1 GiB RAM
- 20 GiB disk
<!-- vale Canonical.013-Spell-out-numbers-below-10 = YES -->

Using the recommended resources helps avoid failures during image build and initialization.

### Set up

Follow [MicroStack's single-node](https://microstack.run/docs/single-node) starting guide to set
up MicroStack.

Follow the [tutorial on GitHub runner](https://charmhub.io/github-runner) to deploy the GitHub
runner.

### Deploy

Deploy the charm.

```
juju add-secret openstack-password password=<OPENSTACK-PASSWORD>
OPENSTACK_PASSWORD_SECRET=$(juju show-secret openstack-password --format json | jq -r 'keys[0]')

juju deploy github-runner-image-builder \
--config build-network=<OPENSTACK-NETWORK-NAME> \
--config openstack-auth-url=<OPENSTACK-AUTH-URL> \
--config openstack-password-secret=$OPENSTACK_PASSWORD_SECRET \
--config openstack-project-domain-name=<OPENSTACK-PROJECT-DOMAIN-NAME> \
--config openstack-project-name=<OPENSTACK-PROJECT-NAME> \
--config openstack-user-domain-name=<OPENSTACK-USER-DOMAIN-NAME> \
--config openstack-user-name=<OPENSTACK-USER-NAME>

juju integrate github-runner-image-builder github-runner
```

### Basic operations

<!--Brief walkthrough of performing standard configurations or operations-->

After having deployed and integrated the charm with the GitHub runner charm, the image should start
to build and be provided to the GitHub runner automatically. The whole process takes around 10
minutes.

## Integrations

<!-- Information about particularly relevant interfaces, endpoints or libraries related to the charm. For example, peer relation endpoints required by other charms for integration.-->

- image: The image relation provides the OpenStack image ID to the GitHub runners.
- cos-agent: The COS agent subordinate charm provides observability using the Canonical
  Observability Stack (COS).

For a full list of integrations, please refer to the [Charmhub documentation](https://charmhub.io/github-runner-image-builder/integrations).

## Repository structure

This repository contains the charm in the root directory and the `github-runner-image-builder`
application in the `app` directory. Refer to [Contributing](CONTRIBUTING.md) for more information.

## Learn more

- [Read more](https://charmhub.io/github-runner-image-builder) <!--Link to the charm's official documentation-->
- [Developer documentation](https://github.com/canonical/github-runner-image-builder-operator/blob/main/CONTRIBUTING.md) <!--Link to any developer documentation-->
- [Troubleshooting](https://matrix.to/#/#charmhub-charmdev:ubuntu.com)

## Project and community

- [Issues](https://github.com/canonical/github-runner-image-builder-operator/issues) <!--Link to GitHub issues (if applicable)-->
- [Contributing](https://github.com/canonical/github-runner-image-builder-operator/blob/main/CONTRIBUTING.md) <!--Link to any contribution guides-->
- [Matrix](https://matrix.to/#/#charmhub-charmdev:ubuntu.com) <!--Link to contact info (if applicable), e.g. Matrix channel-->
