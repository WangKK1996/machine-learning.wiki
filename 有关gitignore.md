因为有时候已经push了的版本库，再添加gitignore的时候不会删掉之前的版本库，这就很麻烦。

要做的只能删掉缓存，然后重新提交，如下：


`git rm -r --cached .`

`git add .`

`git commit -m 'update .gitignore'`
