**Getting to the JavaScript file **


This will keep things clear in our hands if multiple people are working on the project, It makes things simpler. Usually a website has many pages, and they can all share the same JavaScript files if needed.

**Let's see how we set this up.**

We need to work in our index.html file again we use the script tag, and we use the src for source attribute and in this example and the most web servers. It's very important to have this ./ at the beginning that just tell us the directory where the JavaScript file is located. The dot represent the directory that the index.html file was located in, we have a relative path and file name. And notice that we need the end tag as well /script right here.

...

<script src="./filename.js"></script>

...