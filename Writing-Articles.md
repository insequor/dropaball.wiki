Here are some ideas on how to write articles, how exercises will be implemented.

## Simple Form
The simplest form, for me, is to have the user to write the exercises in a text editor and run in the browser. Both text editor and browser are readily available for most people so this should not be a problem. However, this approach has limitations to show the evaluation of the exercise. User will need to manually save the version.
 
## Notebook Approach
This is where the user enters the code as part of the exercise text and executes there directly. Similar to Jupyter Notebook. I would not use the notebook itself if I can avoid. If this approach is used I'd like to have the history issue resolved. Whenever the user finishes the part of the exercise and goes to the next one, you can get a version available so the user can check back the beginning of the exercise and see how the code is evolved. This can be as simple as creating a copy of the code and using for the next part. I would need to resolve how to execute the javascript code given by the user first, then I would also need to resolve how to validate that code to enable the next part of the exercise.

## Online Editor Approach
https://playcode.io or something similar can be used to write the code. This site has the advantage of handling the dependencies and avoiding time spent on HTML syntax. Especially if a starting project can be shared for each exercise. History issue might be a limitation here.
