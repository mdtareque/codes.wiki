    git init
    git status
    git add file
    git rm file
    git log
    git log --graph --pretty=oneline --abbrev-commit
    git log --graph --simplify-by-decoration --pretty=format:'%d' --all
    git log --graph --oneline --decorate --all

    git remote add gitr <repo location>

- large file was committed in earlier commit, deleted later. But github gives error for large-file.
To remove it entirely from git tracking -

    git filter-branch -f --index-filter 'git rm --cached --ignore-unmatch docs/wiki-search-small.xml'
