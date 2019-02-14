# Selecting the Driver Packages Automatically 


## Solver Modes

| ingoreAlreadyRecommended | onlyRequires   |      Description     |
|        :---:             |     :---:      |----------------------|
|         `true`           |     `false`    | Full installation including recommended packages |
|         `true`           |     `true`     | Minimal installation, without recommended packages but with system supporting packages |
|         `false`          |     `false`    | Fill up all recommended packages (for already installed packages) |
|         `false`          |      `true`    | Fill up only missing system supporting packages  |



## References

- https://bugzilla.suse.com/show_bug.cgi?id=953522
- https://github.com/yast/yast-packager/pull/401