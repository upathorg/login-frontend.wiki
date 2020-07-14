1. Sprint
*  We have 2 weeks `interval`.

2. Naming convention
* We will discuss it later

3. Comment
* If any comment that needs to be fixed or any further notice, use `FIXME` or `TODO`

4. Branching out
* For now, we follow own branch name as `userName-feature(What You are doing)`

5. Pull request
* Please check `tslint` errors before you make a pull request.

6. File structure
* `Pages` folder is full view page. It is not components.
* `Components` is the Components that you make and we can make subFolders for Controlled and Uncontrolled components.
  [Controlled vs Uncontrolled components](https://reactjs.org/blog/2018/06/07/you-probably-dont-need-derived-state.html)
* We charge the login page and it's own reducer, action and services in the `Login` folder under `Redux` folder.
* File structure could be changed by any further dicisions.