### checksytle rules

the checkstyle rules can you find in ironcommon `/src/main/documents/trustAtHsHCheckstylePolicy.xml`

[trustAtHsHCheckstylePolicy.xml](https://github.com/trustathsh/ironcommon/blob/master/src/main/documents/trustAtHsHCheckstylePolicy.xml)

--------------------------------------------------------------

### exclude folders

exclude folders from checkstyle:

##### maven-checkstyle-plugin
add the following XML-code into the maven-checkstyle-plugin
```XML
<configuration>
       <excludes>path of the folder/package</excludes>
</configuration>
```
##### eclipse-checkstyle-plugin
add the following XML-code into the `.checkstyle`-file
```XML
<filter name="FilesFromPackage" enabled="true">
    <filter-data value="path of the folder/package"/>
</filter>
```