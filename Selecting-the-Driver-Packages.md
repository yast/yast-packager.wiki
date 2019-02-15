# Selecting the Driver Packages Automatically 


## Solver Modes

| ingoreAlreadyRecommended | onlyRequires   |      Description     |
|        :---:             |     :---:      |----------------------|
|         `true`           |     `false`    | Full installation including recommended packages |
|         `true`           |     `true`     | Minimal installation, without recommended packages but with system supporting packages |
|         `false`          |     `false`    | Fill up all recommended packages (for already installed packages) |
|         `false`          |      `true`    | Fill up only missing system supporting packages  |

## Saving the Repository Status

The new driver packages should be only preselected for new repositories to avoid offering them again when user does not want to install them. (Users could taboo the packages to avoid this but that is annoying and not user friendly.)

YaST saves the known repositories to the `/var/lib/YaST2/system_packages_repos.yaml` config file, it contains a list of repository URLs. When starting the YaST package manager in installed system it compares the current repositories with the listed repositories and if there is a new repository found YaST tries selecting the driver packages from that repository. When the package manager is finished the current repositories are saved to the config file for the next run.

It is possible to start the repository manager from the package manager, in that case the new repositories are checked as well.

To force reselecting the driver packages either remove the approriate repository from the file or delete the file completely.

## References

- https://bugzilla.suse.com/show_bug.cgi?id=953522
- https://github.com/yast/yast-packager/pull/401