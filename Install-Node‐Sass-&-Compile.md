This will load the node-sass package in your current project. Remember to be in your project inside of the terminal before you run this command. 

 

npm install node-sass --save-dev
 

Now to compile your scss files you will need to add this in your package.json file. If you don't have a package.json file look [here](https://iu.instructure.com/courses/2099510/pages/create-package-dot-json-file). 

 

"scripts": {
"compile:sass": "node-sass sass/main.scss css/style.css -w"
},
Now to run your compiler you need to use npm and the command for this is, 

npm run compile:sass