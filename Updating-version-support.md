From the cesium-bower directory.

```
npm install
gulp release --tag "X.XX"
gulp minifiedRelease --tag "X.XX"
```

The release gulp tasks will: 
 - update the submodule
 - run the cesium release task
 - copy the changes to the dist/ directory
 - stage, commit and push the changes
 - tag and push the tag