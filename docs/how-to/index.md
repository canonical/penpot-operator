# How-to guides

Configure, operate, and maintain the Penpot charm, assuming you've already deployed it with Juju.

## Configure and integrate
<!--
Themes: object storage, email delivery, authentication, observability
Justification: external services wired to the charm through relations or configuration
User journey context: initial setup, configuration, integration
Juju ecosystem scope: cross-charm (s3-integrator, smtp-integrator, COS, identity platform)
-->

Connect Penpot to the storage, email, authentication, and observability services your deployment relies on.

- [Configure S3](configure-s3.md)
- [Configure SMTP](configure-smtp.md)
- [Configure Single Sign-On (SSO)](configure-sso.md)
- [Integrate with COS](integrate-with-cos.md)

## Operate and develop
<!--
Themes: user administration, upgrades, data service migration, project contribution
Justification: day-two tasks on a running deployment; contribute kept here to avoid an orphan section
User journey context: post-deployment, maintenance
Juju ecosystem scope: charm-specific (actions, refresh), cross-charm (PostgreSQL, Valkey)
Strategic notes: migrate-to-valkey only applies to deployments on revision 95 or earlier
-->

Look after a running deployment, keep it up to date, and contribute improvements back to the project.

- [Manage Penpot users](manage-users.md)
- [Upgrade](upgrade.md)
- [Migrate from Redis to Valkey](migrate-to-valkey.md)
- [Contribute](contribute.md)
