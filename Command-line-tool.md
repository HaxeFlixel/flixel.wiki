If you install HaxeFlixel using Haxelib, you have access to it’s command line tool. With this tool you can easily generate basic project structure.

Once you have the haxelib package installed, run the following to generate a working project:
```
cd [place you want project directory to go]
haxelib run flixel -name [ProjectName] -class [MainProjectClass] -screen [WIDTH HEIGHT]
```
Then, to test your newly created project, run:
```
cd [ProjectName]
nme test ProjectName.nmml flash
```
And you should see see blank screen. That will mean you have working template project. Good luck!