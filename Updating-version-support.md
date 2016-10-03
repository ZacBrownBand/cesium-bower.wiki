Master:  
1 - Update the cesium submodule to the latest release tag  
2 - Run `npm install` __in the cesium dir__  
3 - Run `gulp minifyRelease`  
4 - Copy the contents of `cesium/Build` to `cesium-bower/dist`  
5 - Make release targeting master with tag `x.x.x`  

Branch unminifiedBundle  
1 - Update the cesium submodule to the latest release tag  
2 - Run `npm install` in the cesium dir  
3 - Run `gulp release`  
4 - Copy the contents of `cesium/Build` to `cesium-bower/dist`  
5 - Make tag targeting unminifiedBundle with tag `x.x-dev.x`   
> `git tag 1.23-dev.0`  
> `git push --tags`  