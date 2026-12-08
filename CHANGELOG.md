# dpkg_autostart Cookbook CHANGELOG

This file is used to list changes made in each version of the dpkg_autostart cookbook.

## [1.0.1](https://github.com/sous-chefs/dpkg_autostart/compare/v1.0.0...v1.0.1) (2026-12-08)


### Bug Fixes

* **ci:** grant PR title validation access ([c3481e3](https://github.com/sous-chefs/dpkg_autostart/commit/c3481e3f5aa116870beb1d4dfad44eaa5cd5fb28))

## [1.0.0](https://github.com/sous-chefs/dpkg_autostart/compare/v0.4.16...v1.0.0) (2026-04-21)

### ⚠ BREAKING CHANGES

* Upgrading from releases that used recipes/default.rb and attributes/default.rb now requires replacing that configuration with dpkg_autostart resources before upgrading.

### Features

* document custom resource migration ([#68](https://github.com/sous-chefs/dpkg_autostart/issues/68)) ([e91384c](https://github.com/sous-chefs/dpkg_autostart/commit/e91384c14b53cad00a3cf1b03e42d6a9af3887f1))
* migrate dpkg_autostart resource ([97cfd57](https://github.com/sous-chefs/dpkg_autostart/commit/97cfd575f59c32b208e59da32d48353e002f1724))

### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#59](https://github.com/sous-chefs/dpkg_autostart/issues/59)) ([276fd92](https://github.com/sous-chefs/dpkg_autostart/commit/276fd92566ef21c25919e822b14321d0813db1dc))
* pass Slack secrets to release workflow ([5cd2327](https://github.com/sous-chefs/dpkg_autostart/commit/5cd232715589eb7e7c1c450cd3f62dc55e28c34a))
* pin cinc installer action ([d0499de](https://github.com/sous-chefs/dpkg_autostart/commit/d0499debb66925efa166d4c802d9a060008a3833))

## [0.4.16](https://github.com/sous-chefs/dpkg_autostart/compare/0.4.15...v0.4.16) (2025-10-15)

### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#59](https://github.com/sous-chefs/dpkg_autostart/issues/59)) ([276fd92](https://github.com/sous-chefs/dpkg_autostart/commit/276fd92566ef21c25919e822b14321d0813db1dc))

## 0.4.11 - *2023-06-08*

Standardise files with files in sous-chefs/repo-management

## 0.4.6 - *2023-03-02*

* Standardise files with files in sous-chefs/repo-management

## 0.4.5 - *2023-02-14*

* Remove delivery folder

## 0.4.4 - *2021-08-31*

* Standardise files with files in sous-chefs/repo-management

## 0.4.3 - *2021-06-01*

* resolved cookstyle error: test/cookbooks/test/metadata.rb:4:25 convention: `Layout/TrailingEmptyLines`

## 0.4.2 - *2020-11-27*

* Fix regression introduced in 0.4.1, of undefined method `action` being received

## 0.4.1 (2020-09-16)

* resolved cookstyle error: libraries/provider.rb:13:7 refactor: `ChefModernize/ActionMethodInResource`
* resolved cookstyle error: libraries/provider.rb:17:7 refactor: `ChefModernize/ActionMethodInResource`

## 0.4.0 (2020-06-18)

* Restore Chef Infra Client < 16 compatibility

## v0.3.1 (2020-06-02)

* resolved cookstyle error: libraries/resource.rb:8:7 warning: `ChefDeprecations/ResourceUsesOnlyResourceName`

## v0.3.0 (2020-05-22)

* Transferred ownership of this cookbook to Sous Chefs
* Updated the resource to define the resource name via the resource DSL
* Updated the resource to define the allowed actions and default action via the resource DSL
* Removed support for Chef 10
* Added source_url / issues_url to the metadata.rb
* Added supports 'debian' and 'ubuntu' the to metadata.rb
* Added chefignore file to limit files uploaded to the Chef Server
* Added testing with GitHub Actions
* Added Delivery local mode configuration for local testing
* Added various documentation files
* Added a Berksfile

## v0.2.0

* NOTE*: Release introduces minor breaking change due to updated interaction with resource collection.

* Fix script syntax in bin file (#7 thanks @hamann!)
* Allow multiple services and actions (#7 thanks @hamann!)
* Use `ResourceCollection#insert` when adding bin resource
  * *NOTE*: This may require updating resource locations or adding the default recipe to the beginning of the run list

## v0.1.12

* Be a noop except on debian family

## v0.1.10

* Add support for upstart services (thanks @bkw)

## v0.1.8

* Add support for Chef 10 (#3)
* Properly update `resource_collection` when unshifting (#4)
  * Thanks @mpasternacki

## v0.1.6

* Fix version number

## v0.1.4

* Use "heavyweight" resource/provider
* Fix execution error on initial runs (#2)

## v0.1.2

* Add explicit `:create` action to template

## v0.1.0

* Initial commit
