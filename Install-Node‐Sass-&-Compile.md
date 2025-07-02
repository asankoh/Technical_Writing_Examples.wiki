
## Why use Node-Sass?

The use of Node-Sass is a great tool to utilize while styling webpages as it allows developers to compile Sass files into CSS. Sass grants developers the ability to add variables, nesting, mixins, functions and much more, making stylesheets more organized, maintainable and efficient. 

## Installing Package.json

To get started on using node-sass, you will need to install package.json to insert the script into package.json

⚠️NOTE: Make sure you're inside your project folder in the terminal before running the command.

<pre> npm init </pre>

This installs package.json into the folder. 

## Installing Node-Sass

Next, you'll need to install the node-sass package in your project folder

<pre> npm install node-sass --save-dev </pre>

⚠️NOTE: If you receive an error saying that `sass` is not recognized or installed, you may need to install it manually. Run the following command in your terminal:

<pre> npm install sass --save-dev </pre>
 
## Add a Compile Script to Package.json

Once node-sass is successfully installed, add a custom script to your package.json file to compile your .scss files. 

Once you locate the "scripts" section, add the following line: 
 
<pre>
"scripts": {
"compile:sass": "node-sass sass/main.scss css/style.css -w"
}
</pre>

⚠️NOTE: -w stand for "watch", meaning that it will automatically recompile your Sass whenever a save is made

To start running your compiler, you need to use the following line: 

<pre> npm run compile:sass </pre>

Now you will be able to compile your .scss files into .css files, enhancing your functionality in styling webpages.
