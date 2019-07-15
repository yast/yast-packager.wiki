# :warning: WIP!

## Evaluating the Product Dependencies for the Offline Media

### The Problem

When adding the Packages DVD in SLE15 the user originally had to know the dependencies between the extensions and modules and was required to select the dependent modules manually. That was error prone and user unfriendly.

### The Solution

### The Technical Details

For evaluating the product dependencies we directly use the [libsolv](https://github.com/openSUSE/libsolv) solver via the [ruby](https://github.com/openSUSE/libsolv/tree/master/bindings) bindings.

We do not use libzypp because it has big overhead and is slow for this purpose.

#### The Pull Request

The change has been implemented in yast2-packager-4.2.17 ([PR](https://github.com/yast/yast-packager/pull/459)) and is available in SLE15-SP2 (and newer).

### Screenshots

#### Graphical (dark SLE installation theme)

![offline_addons](https://user-images.githubusercontent.com/907998/61030379-865e8a80-a3bd-11e9-942a-5e06e4ee271e.png)

#### Text Mode

![new_addon_ncurses](https://user-images.githubusercontent.com/907998/61036935-6386a300-a3ca-11e9-8f30-aec4dba5fc55.png)
