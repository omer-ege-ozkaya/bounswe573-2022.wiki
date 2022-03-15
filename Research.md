# HW#1 | Assignment: Project Repository Setup

## GIT

Git is a version control system that is based on Directed Acyclic Graph. This graph has its direction from the most recent commit(s) to the oldest. `git log` with `--graph` option draws this graph really prettily. `--all` option includes not only the commit history you are on but also the others.

There are 3 areas in git: working directory, staging area (index), and commit history.
* Your files on the disk are on the working directory.
* `git add` adds those changes to the staging area or index.
* `git commit` stamps those changes with a hash that is derived from the author, log, date, previous commit and content. This structure is called a commit. A commit is immutable.

Remote operations (e.g. `git push`, `git pull`) and other related are working really efficient thanks to this hash mechanism. This hash is universally unique, and it ensures its history, content, everything is the same up to that point. Thus, after finding the recent common ancestor, just the remaining commits are transferred over the network.

`git rebase` shall never be used on remote repositories as it will deviate all the contributors' commit history.

Commits are referenced by tags and branches. If a commit is not referenced by a tag or it is not a part of a branch, then it will be pruned by an automatic garbage collection mechanism within 2 weeks, unless otherwise forced.

A remote git repository can be created anywhere, even on your plain filesystem.

Git fast-forwards the reference during a merge if it is applicable. Otherwise it uses a merge commit to reflect the changes.

A local repository can point to multiple remote repositories.


## Wikidata API

There are several ways to get data from Wikidata. The most crude one is getting the data as dumps. Another option is getting the data per item.

Each item or property on Wikidata has a persistent URI with an entity ID. By extending the data URL with a certain format suffix, the data can be gathered in formatted state.

For instance:

> Standard URL:
> 
> https://www.wikidata.org/wiki/Special:EntityData/Q42
> 
> URL to get in .json format:
> 
> https://www.wikidata.org/wiki/Special:EntityData/Q42.json

Formats that can be exported are:
* `.json`
* `.rdf`
* `.ttl`
* `.nt`
* `.jsonId`

Other options of fetching data are:
* Using MediaWiki API
* Using SPARQL endpoints
* Utilizing Bots

# HW#2 | Basic Web Application Creation

## Github

Projects host project boards. Project boards can be considered as Kanban boards. There are various templates. There is also automation on those boards.

Issues allow for discussion. Can be made related to a pull request or branch. Can be attached to projects and milestones.

# Django

Python based framework for web development. Has a broad range of database support like MySQL, PostgreSQL, Oracle; the default is SQLite. Works on a template based structure embedded into HTML documents.

Comes with prebuilt features such as admin panel. Developer does not deal with database management, everything is dealt with under the hood.