## Setting levels
- `System` - applies to all users of the current computer
- `Global` - applies to all repositories of the current user
- `Local` - applies to only the current repository

## Important settings
### Defining the current user
- `git config --global user.name "<your_github_username>"`
- `git config --global user.email name@domain.topleveldomain`
### Setting the default editor
*(You should ensure that your editor is added to your PATH)*
- `git config --global core.editor "<PATH> --wait"`
### Setting end-of-line handling
If on `macOS` or `Linux`, `core.autocrlf` should be set to `input`. If on windows, this should be set to `true`.
- `git config --global core.autocrlf <option>`
## Initialize a repository
*(Ensure that you are `CD`d into the correct directory before initializing a Git repository)*
- `git init`
