#### Welcome to the MaterialLibrary wiki!

I'm going to try to provide you with the most comprehensive look at this library and all that it offers you. Thank you for using my library and I hope you make wonderful, beautifully designed android apps!

<h2>Motivation</h2>
I know what you're thinking: "Another material design library? Why?" Well, this library actually started as something I wanted to create to have some unique and cool looking floating action button menus to use in my apps that were still up to material design specs. In the process of making these menus I ended up making a lot of other material design components and a lot of really useful, easily injectable utilities to use in other custom views that others may create, so I decided that it would be great to share this work with others. I got my inspiration for the material design menus from materialup.com (great website btw, you should check it out) and will be adding more menus over time. If you have any suggestions for a menu you'd like to see implemented and have a link for me to look at, shoot me an email and I'll try to add it. If you use this library in your app, please let me know! I'd be happy to make a list and post it on this readme. 

<h2>How to use</h2>
Add the following lines to you top level build.gradle

````java
allprojects {
    repositories {
    ...
    maven {url "https://jitpack.io"}
    }
}
````
Then add the following to your apps build.gradle

````java

dependencies {
    ....
    compile 'com.github.DeveloperPaul123:MaterialLibrary:1.0.5'
}
````
<h2>Video Demo</h2>
https://youtu.be/miLUyFCyxZw
