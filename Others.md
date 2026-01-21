This wiki is for informative purpose with technical script / handy script. 

### 1. How to test a .zip file using 7zip. 
1. Open CMD and type "zip installed location"\7zip.exe **t** .zip file name. 

### 2. How to test a class persent in the specified jar.
1. Open CMD and type "jar tvf jarfile.jar" 

### 3. How to check who pull another runtime jar implicitly.
1. Suppose, you build a war then unzip it. You noticed that other dependency runtime jars are listed in the libs directory through they are not defined in build.gradle file. How to find which is the caller dependency of other runtime dependency. 
2. Execute the command in CMD "gradle dependencyInsight --dependency <jar-name>"  

### 4. To see the groovy distribution for all version including groovy-zips / installer 
1. https://groovy.jfrog.io/ui/native/dist-release-local/