## Creating an Issue

### Title

Depending on circumstance: a descriptive, or non-descriptive issue title is acceptable.

The following is an example of a descriptive issue title:

```
index.php, include 'header.php'
```

More specifically, the following rules of a descriptive issue title *must* be followed:

- an issue title should *never* be over 50 characters
- an issue title should *never* contain possessive tones
- filename reference(s) in the issue title, should *always* be wrapped by single quotes

Otherwise, a non-descriptive issue title can be used as follows:

```
Implement flask upstart script
```

A non-descriptive issue title is generally used, when multiple files will be modified in a single pull request.  Therefore, remember to capture the technology, or item(s) that will be implemented in less than 50 characters (without possessive tone).

### Body
- filename references should *always* be wrapped by single tildas
- codeblocks should *always* be wrapped by triple tildas ([fenced code block](https://help.github.com/articles/github-flavored-markdown/#fenced-code-blocks)), where the first set of triple tildas is followed by the language being used ([syntax highlighted](https://help.github.com/articles/github-flavored-markdown/#syntax-highlighting))
- one line code snippets must be wrapped by single tildas ([inline format](https://help.github.com/articles/markdown-basics/#inline-formats))
- when referring to another issue, always provide a reference to it. This can be done by either [linking](https://help.github.com/articles/markdown-basics/#links) keywords within *issue body*, or by simply providing the issue number (i.e. `#230`).

## Creating GIT Branch

A branch contains versioned code contributions (commits), and *must* not involve more than one file within the repository.  This means every commit on the branch *must* only modify one file.

The following branch name, is an acceptable syntax:

```
git checkout -b python_svm_training master
```

More specifically, the following rules *must* be followed:

- the first word in the branch name *must* represent the language of the file being modified
- the remaining words of the branch name *must* represent the file being modified
- a branch name *must* be delimited only by underscores
- a branch *must* correspond to only one file being modified

## Committing Code

When creating a *commit*, be sure to include an issue number, the filename modified, and a short message.  

The following git commit message, is an acceptable syntax:

`git commit -m "#230: index.php, implemented 'strtotime()' function"`

The message should *always* be prefixed with an issue number that the commit corresponds to.  When all components are factored in, the commit message should *never* be more than 50 characters long, *never* be in a possessive tone, and any references to a file, or method *should* be wrapped by a single quote.

**Note:** commits should be granular, such that, every commit corresponds to a small change within *one* file.

## Pull Request

### Title

The following pull request title, is an acceptable syntax:

```
#230: index.php, included 'header.php'
```

More specifically, the following rules *must* be followed:

- a pull request title should *always* begin with the issue number, and the file modified
- a pull request title should *never* be over 50 characters (including the *issue number*)
- a pull request title should *never* contain possessive tones
- filename reference(s) in the pull request title, should *always* be wrapped by single quotes

**Note:** in some cases, the filename is longer than usual, and can be omitted from the pull request title.

### Body

Always include one of the following [*keywords*](https://help.github.com/articles/closing-issues-via-commit-messages/#keywords-for-closing-issues) followed by the *issue number* in a pull request body:

- close
- closes
- closed
- fix
- fixes
- fixed
- resolve
- resolves
- resolved

For example, including `resolves #230` in the *pull request* body, will automatically close issue `#230` when the *pull request* is merged.