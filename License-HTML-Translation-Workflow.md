# Create a New Branch

![Create a branch](https://help.github.com/assets/images/help/branch/branch-selection-dropdown.png)

See [GitHub's Help](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/).

Give the branch a descriptive name, e.g. CC0-jp-translation-v2.

# Check Out the Branch

Either use the Mac/Windows client or the command line.

On the command line do:

    git checkout <branch-name>

# Make Edits on the Branch

Just use your favourite text editor, e.g Emacs / Sublime Text / Notepad.

When yous ave your changes you can check to see what you've changed using the command line git tool:

    git diff

or the Mac/Windows GitHub clients.

# Validate the Edits

It's important to make sure that any html you commit is valid.

You can check this using the W3C's [online validator](http://validator.w3.org/#validate_by_upload).

Or [a local one](http://validator.github.io/validator/#usage).

# Commit and Push the Edits

### Via The Command Line

To see which files have changed type:

    git status

Add changed files that should be be committed:

    git add some-license-version.html
    git add some-other-file-that-we-want-committed.html

Commit changed files with an informative message (this will be publicly viewable):

    git commit -m "This is the first version of license X to be translated to jurusdiction Y etc."

Finally, send the committed files to GitHub:

    git push

### Via the Mac GitHub Client

See [GitHub's help](https://help.github.com/articles/making-changes/).

### Via The Windows GitHub CLient

See [GitHub's help](https://help.github.com/articles/synchronizing-repositories/).

# Create a Pull Request

![Create a request](https://help.github.com/assets/images/help/pull_requests/pull-request-click-to-create.png)

See [GitHub's help](https://help.github.com/articles/creating-a-pull-request/).

When you create the pull request be sure to explain what you've added/changed and why. Remember that your explanation will be public.