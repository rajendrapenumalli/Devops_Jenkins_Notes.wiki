#### To get Stage name in pipeline Script
```
def mystage(String stageName, Closure body) {
         env.GLOBAL_STAGE_NAME = stageName
        	stage (stageName) {
         try {
             body()
         } catch (err) {
             env.GLOBAL_STAGE_NAME = stageName
             throw err
         }
    	}


Then, for each stage in your pipeline, you use this syntax:

    mystage("name of stage") {
        ...
    }
```