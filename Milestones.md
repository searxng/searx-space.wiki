## Milestones for searx-stats2

### Milestone 3.1 - collect statistics into a database

- Replace the huge YAML file by a database.
- Keep track of the reliable instances ( https://searx.neocities.org/instancescores.html )
- Display the results, and sort the instances according to the result.
- See [#17#issuecomment-610358388](https://github.com/searx/searx-stats2/issues/17#issuecomment-610358388)
- [measure response time with more details. #477](https://github.com/asciimoo/searx/pull/477)
- Display which engine errors are common among the different instances.


### Milestone 3.2 - Manage searx fork (~5 - 10 days)

[external\_ressources.py: add supported for GIT\_URL in /config #34](https://github.com/searx/searx-stats2/issues/34)


### Milestone 3.3 - engine tab

- Collect and store data about the engines (% of error, which error, custom engine or not).
- Display the results:
  - filter by category / custom / working engine
  - display the errors per engine


### Milestone 3.4 - More metrics

- [Check DNSSec #19](https://github.com/searx/searx-stats2/issues/19) check DNSSec support
- [CSP grade: use the http-observatory project instead of https://observatory.mozilla.org #44](https://github.com/searx/searx-stats2/issues/44)
- [basic.py: use .../config URL to check searx version #33](https://github.com/searx/searx-stats2/issues/33)


### Milestone 3.5 - noscript HTML version

- [Issue #9 :](https://github.com/searx/searx-stats2/issues/9)JavaScript free. Currently searx-stats2 requires javascript. A lot of people wish to browse the instance list without requiring javascript.
- ARIA support.
- Make sure there is no privacy issue (no one .js per instance for example).


### Milestone 3.6 - register bot

- [searx-instance: github bot to scan the new instance request. #70](https://github.com/dalf/searx-instances/issues/70)
- Make a clean separation between the the real implementation and the github API.
- Detect new comment on [https://github.com/searx/searx-instances/issues](https://github.com/searx/searx-instances/issues)
- Automaticaly check the declare instance
- Update instance list  (add / delete).
