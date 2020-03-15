[**Wiki Home**](https://github.com/MichelRahme/ConcordiaNavigation/wiki)

## Coding Conventions & Contribution Guidelines
_Below are some useful coding standards you should abide by._
- Make sure all user stories and epics you work on have an acceptance criteria section. _[example](https://github.com/MichelRahme/ConcordiaNavigation/issues/25)_
- Create short descriptive branches per user story / feature. (ex: `feature/84-map-directions` or `hotfix/12-location-provider`)
- Write descriptive commits that reference issues, as simple as using `#<issue id>` in your message.
- Where possible, aka at your last commit for a certain issue, specify commit keywords `fix #x - ` at the start of commits related to bugs and `close #x - ` for features and enhancements.
- Make sure your commit passed local tests and TravisCI before opening a PR.
- Write informative but concise PR descriptions *[example](https://github.com/MichelRahme/ConcordiaNavigation/pull/99)*
- PRs should target dev first and not be directly merged into master

_example commit message_ (`origin/dev <- origin/feature/26-landscape-ui`)
```
close #26 - Landscape Mode UI updates

Updated UI elements to be more responsive and keep the same layout when swapping to landscape.
etc.....
```


