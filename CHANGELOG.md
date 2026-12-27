# Unreleased

# 3.0.0

* Upgrading to OE Pixelfed Pattern 3.0.0 (Pixelfed v0.15.2, was v0.12.12; Debian 13 with PHP 8.4). See the pattern CHANGELOG: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-pixelfed/blob/main/CHANGELOG.md
* Update `template_url` to the Marketplace-hosted 3.0.0 template
* **Upgrading an existing stack: plan a 30-minute maintenance window and take a manual snapshot of the Aurora cluster first** (RDS console, or `aws rds create-db-cluster-snapshot`). The database migrations can't be rolled back, so the snapshot is the only way back to v0.12.12. The site is offline while the instance is replaced; the migrations and the home, local and network timeline rebuild run automatically on the new instance's first boot
* The base image is now Debian 13 instead of Ubuntu 24.04; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`). Session Manager access is unchanged
* The ASG system log group now keeps logs for 90 days instead of 2 years (the app log group keeps 2 years)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv300`, which the module leaves at its default)

# 2.2.1

* Update to Pixelfed on AWS by FOSSonCloud pattern 2.2.1.

# 2.1.0

* Upgrading to OE Pixelfed Pattern 2.1.0 (Pixelfed v0.12.7)
* Add `asg_data_volume_backup_retention_period`, `asg_data_volume_backup_vault_arn`, and `asg_disk_usage_alarm_threshold` variables for the new CFN parameters in 2.1.0
* Add `asg_data_volume_backup_vault_arn_output` output
* Fix `mastodon_login_max_uses_limit` variable type from `bool` to `number` (the CFN parameter is numeric)
* Refresh test cert ARN to the unexpired one used by the other terraform modules

# 2.0.0

* upgrade to OE Pixelfed Pattern 2.0.0 (Pixelfed v0.12.4)
* add testing

# 1.1.0

* upgrade to OE Pixelfed Pattern 1.1.0

# 0.1.2

* use bool for variables

# 0.1.1

* Fix duplicate variable

# 0.1.0

* Initial module development
