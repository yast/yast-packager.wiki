# Selecting the Driver Packages Automatically 

## Summary

The driver packages (esp. the 3rd party driver packages provided by external repositories) should be automatically selected to install. That is done during installation automatically by the solver.

In installed system we need to enable this explicitly as it needs some special solver setting to allow selecting the driver packages.

## Solver Modes

The [package solver](https://github.com/openSUSE/libsolv) provides several solving modes:

| ingoreAlreadyRecommended | onlyRequires   |      Description     |
|        :---:             |     :---:      |----------------------|
|         `true`           |     `false`    | Full installation including recommended packages |
|         `true`           |     `true`     | Minimal installation, without recommended packages but with system supporting packages |
|         `false`          |     `false`    | Fill up all recommended packages (for already installed packages) |
|         `false`          |      `true`    | Fill up only missing system supporting packages  |

For selecting the driver packages in the installed system we need to set the very last settings.

## YaST 

The new driver packages should be only pre-selected for new repositories to avoid offering them again when user does not want to install them. Users could taboo the packages to avoid this but that is annoying and not user friendly. So YaST needs to somehow track the repositories for which the driver packages have already been automatically selected.

It is also possible to start the repository manager directly from the package manager, in that case the new repositories need to be checked as well.

## Saving the Repository Status

YaST saves the known repositories to the `/var/lib/YaST2/system_packages_repos.yaml` config file, it contains a list of repository URLs.

When starting the YaST package manager in installed system it compares the current repositories with the listed repositories and if there is a new repository found YaST tries selecting the driver packages from that repository. When the package manager is finished the current repositories are saved to the config file for the next run.

To force re-selecting the driver packages either remove the appropriate repository from the file or delete the file completely.

## Notes

- Implemented in SLE15-SP1, openSUSE Leap 15.1
- Requires libzypp >= 17.10.2 (included in the products above)

## References

- https://bugzilla.suse.com/show_bug.cgi?id=953522
- https://github.com/yast/yast-packager/pull/401
- https://github.com/yast/yast-installation/pull/774