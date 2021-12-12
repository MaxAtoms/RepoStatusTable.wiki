# Configuration Files

RepoStatusTable is configured via a JSON file.
The configuration is merged from two different locations:

1. Higher priority: A file called `rstconfig.json` in the current working directory
2. Lower priority: `$XDG_HOME/.config/RepoStatusTable/config.json`

Any setting declared in the working directory configuration file will override settings declared in the global configuration file.

A minimal configuration file contains at least one reference to a Git repository:

```json
{
    "Repos": {
        "RepoDirs": [ "/Path/To/A/Repo" ]
}
```

# Configuration Sections

## Repo Options

Declares the repos that RepoStatusTable should process

**Properties**

* `ReposRoot` (string array): List of directories that may contain multiple VCS repositories
* `RepoDirs` (string array): List of paths to directories. Each directory must contain a VCS repository

**Example**

```json
"Repos": {
    "ReposRoot": [
        "/Path/To/A/Dir/Containing/Repos/1",
        "/Path/To/A/Dir/Containing/Repos/2",
    ],
    "RepoDirs": [ 
        "/Path/To/A/Repo/1",
        "/Path/To/A/Repo/2"
    ]
}
```

## Headline Options

Allows to optionally display a headline above the table

**Properties**

* `Enable` (bool): Declares whether a headline should be displayed.
* `Text` (string): Text of the headline

**Example**

```json
"Headline": {
    "Enable": true,
    "Text": "My Projects"
}
```
