In order to work on Package Drone you will need to:

* Install Eclipse 4.4 (Luna)
* Clone <https://github.com/ctron/package-drone>
* Import all projects using Eclipse Git
* Run `ant -f build.ant` in project `runtime`
* Open the file `runtime/runtime.target`
* Press "Set as target platform" (upper right corner)
* Launch "Jetty" from the "Run Configurations"

Additional steps when you want to edit code:

* Install the Java Code formatter definition [parent/settings/eclipse_formatter.xml](https://github.com/ctron/package-drone/blob/master/parent/settings/eclipse_formatter.xml)