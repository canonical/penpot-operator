# How-to guides

Run and maintain Penpot on Kubernetes with Juju. These tasks assume the charm is already deployed.

## Configure and integrate

Penpot stores design assets in S3-compatible object storage, sends email notifications through an SMTP server, and can delegate user authentication to an OpenID Connect provider. It can also send metrics, logs, and dashboards to the Canonical Observability Stack (COS).

- [Configure S3](configure-s3.md)
- [Configure SMTP](configure-smtp.md)
- [Configure Single Sign-On (SSO)](configure-sso.md)
- [Integrate with COS](integrate-with-cos.md)

## Operate and develop

Manage Penpot user accounts, keep the charm current with backups and upgrades, move from Redis to Valkey, and contribute improvements to the project.

- [Manage Penpot users](manage-users.md)
- [Upgrade](upgrade.md)
- [Migrate from Redis to Valkey](migrate-to-valkey.md)
- [Contribute](contribute.md)
