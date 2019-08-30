Tach code dang sua vao branch khac"

+ git add .
+ git stash (muc dich luu bang tam -> git stash list de show list stash -> git stash show stash@{0} (name cua stash))
+ git fetch && git checkout ASM-92 (checkout qua branch khac).
+ git stash list (check list)
+ git stash apply stash@{0} (Apply vao trong branch moi)

### Merge master vao branch khac

+ git fetch origin master
+ git merge origin/master --no-ff
+ git commit
+ git push

### Fix loi trong Webstome
 eslint ./src/configs/resources.js  --fix
