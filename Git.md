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

| Category | Create from       | Meaning                                                                 |
|----------|-------------------|-------------------------------------------------------------------------|
| feature  | development       | This is used for creating, removing or modifying a feature              |
| bug      | development       | This is used for fixing a bug                                           |
| hotfix   | main, development | This is used for quickly fixing critical issues                         |
| add      | development       | This is used for adding something new to project like CICD, tools, etc. |
| release  | development       | This is used for releasing new version after that it merged to main     |
