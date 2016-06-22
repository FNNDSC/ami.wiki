## Release process notes

On #dev branch:

Update package version (v**x**.**x**.**x**).
```
package.json
src/ami.js
gulpfile.js
```

Update the build
```
$> gulp build
```

Commit changes.
```
git commit -am "vx.x.x"
```

Go to #master branch.
```
git checkout master
```

Merge #dev into #master.
```
git merge --no-ff dev
```

Tag master.
```
git tag vx.x.x
```

Push code
```
git push origin master
git push --tags
```

Publish to NPM
```
npm publish
```

Go back to #dev branch.
```
git checkout dev
```

Update package version. (**x**.**x**.**x**-dev)
```
package.json
src/ami.js
gulpfile.js
```

Commit changes
```
git commit -am "vx.x.x-dev"
```

Push code
```
git push origin dev
```