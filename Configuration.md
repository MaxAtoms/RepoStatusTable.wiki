RepoStatusTable is configured via a JSON file.
The configuration is merged from two different locations:

1. Higher priority: A file called `rstconfig.json` in the current working directory
2. Lower priority: `$XDG_HOME/.config/RepoStatusTable/config.json`

Any setting declared in the working directory configuration file will override settings declared in the global configuration file.

A minimal configuration file contains at least one reference to a Git repository:

```JSON
{
    "Repos": {
        "RepoDirs": [ "/Path/To/A/Repo" ]
}
```