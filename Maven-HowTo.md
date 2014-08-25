Install maven from http://maven.apache.org/download.cgi

for the first time you should call '`mvn install`' to fetch and install dependencies under `<cloudsyncdir>/lib/`

to recompile changed sources and build a jar file, it is enough to call '`mvn package`'

now you can call '`cloudsync.sh`' or '`cloudsync.bar`' to start the backup or restore process.