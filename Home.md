### Test files
It is recommended to follow Test-Driven Development (TDD), which advocates *doing nothing until you have a test file*. Specifically, we focus on Unit Test at current stage. [Documentation: UnitTest in Python](https://docs.python.org/3/library/unittest.html)

The Unit Test file should be created in `test` directory, with a name `test_[function name].py`

### Commit & Push
After you are happy with your works,

`git add [new files to be added]`

`git commit -m "[commit message]"`

The commit message will be displayed in the GitHub repository as a label for the parts of work done. We recommend adding an emoji at the start of your commit message to better illustrate the type of commit.

Example commit message:

`git commit -m :sparkles: Added word cooccurrence as a feature. 

Recommended emoji lookup for commit types [more and more](https://gist.github.com/parmentf/035de27d6ed1dce0b36a): 

|   Commit type              | Emoji                                         |
|:---------------------------|:----------------------------------------------|
| Initial commit             | :tada: `:tada:`                               |
| New feature                | :sparkles: `:sparkles:`                       |
| Setup                      | :construction: `:construction:`               |
| Data Upload                | :floppy_disk: `:floppy_disk:`                 |
| Data Preparation           | :persevere: `:persevere:`                     |
| Data Analysis              | :mag: `:mag:`                                 |
| Model                      | :traffic_light: `:traffic_light:`             |
| Evaluation                 | :chart_with_upwards_trend: `:chart_with_upwards_trend:`|
| Bugfix                     | :beetle: `:beetle:`                         |
| Refactor code              | :hammer: `:hammer:`                           |
| Documentation              | :memo: `:memo:`                             |
| Deployment                 | :rocket: `:rocket:`                           |
| Housekeeping                 | :house: `:house:`                           |
| Testing                 | :ok_hand: `:ok_hand:`                           |
| Other                      | [Be creative](http://www.emoji-cheat-sheet.com/)  |

Lastly,

`git push orign [branch name]`


### Pull request

Once pushed to the remote repository, you can create a Pull Request by indicating one or more reviewers, who will check your code, comment, and/or merge to the master branch.