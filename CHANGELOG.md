# v1.0.5
## 11/04/2026

1. [](#bugfix)
    * The skeleton shipped a `config/security.yaml` holding a generated `salt`, so every site installed from it started with the same private key. It's removed, and Grav generates a key of its own for each site on install

# v1.0.4
## 10/24/2026

1. [](#improved)
    * Updated for **Grav 2**: the package now includes Admin2 and installs the released version of every plugin and theme
1. [](#bugfix)
    * Added the missing `accounts` folder, without which a fresh install stopped on a Grav Problems page
    * Fixed the package build so it attaches to the right release and no longer makes a Grav 1 admin package

# v1.0.3
## 09/16/2015

1. [](#improved)
    * Updated for new version of simple_form (Pereira Ricardo)

# v1.0.2
## 09/16/2015

1. [](#improved)
    * Moved images displayed on homepage from theme to page
    * Updated forms to work better with latest simple_form release

# v1.0.1
## 06/16/2015

1. [](#bugfix)
    * Site.yaml configuration updates

# v1.0.0
## 04/22/2015

1. [](#new)
    * ChangeLog started...
