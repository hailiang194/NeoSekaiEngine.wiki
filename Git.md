## Branches

### Default branches

| Name           | Description                                                                                               |
|----------------|-----------------------------------------------------------------------------------------------------------|
| **main**       | The latest stable source code. This one stores the official release history                               |
| **development**| The latest unstable source code. This one serves as an integration branch for features, fixing bugs, etc. |

### Other branches

#### Naming rules
##### Common branch
```<category-name>/<issue-id>-<short-name>```

Where
* ```category-name``` category name. See [Categories of branches](#categories-of-branches)
* ```issue-id``` Issue ID. If branch is created to resolve an issues. If not ignore this part
* ```short-name``` short name of thing need to do and use ```-``` for spacing. Examples: create-object, update-console, etc.

Examples: ```feature/11-create-game-object```, ```bug/not-render-text```, etc.

##### Release branch
```release-v<version-number>```

Where 
* ```version-number``` Version number of next release


#### Categories of branches

| Category     | Branch off from      | Merge back to     | Meaning                                                                 |
|--------------|----------------------|-------------------|-------------------------------------------------------------------------|
| ``feature``  | development          | development       | This is used for creating, removing or modifying a feature              |
| ``bug``      | development          | development       | This is used for fixing a bug                                           |
| ``hotfix``   | main                 | main, development | This is used for quickly fixing critical issues                         |
| ``add``      | development          | development       | This is used for adding something new to project like CICD, tools, etc. |
| ``release``  | development          | main, development | This is used for releasing new version after that it merged to main     |

#### Git branches flow
##### ``feature``, ``bug`` and ``add`` branches

* Create the branch by branching off from the branch in ```Branch off from``` column. This one can be created from Issue. Git command sample
```bash
git checkout -b feature/00-create-new-feature develop
```

* After completing the the feature, merge back to the branch in ```Merge back to``` column. This one can also be merge from pull request. Git command sample
```bash
git checkout development
git merge feature/00-create-new-feature
```

* Delete the branch and push. Git command sample
```bash
git branch -d feature/00-create-new-feature
```

##### ``hotfix`` and ``release`` branches

* Create the branch by branching off from the branch in ```Branch off from``` column. Git command sample
```bash
git checkout -b release-v0.0.0 main
```

* After updating, merge back to ``main`` branch. Git command sample
```bash
git checkout main
git merge release-v0.0.0
```

* Create a new tag. **note:** Because of merging into ``main`` branch, ``hotfix`` also create a new version. Git command sample.
```
git tag v0.0.0
```

* Merge the branch to ``development`` branch. Git command sample
```bash
git checkout development
git merge release-v0.0.0
```