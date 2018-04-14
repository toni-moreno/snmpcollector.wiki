SnmpCollector lets you do via API everything you can do with the WebUI, in this way you can automate any of your configuration, actions.

You can doit yourself or use any of these other tools.

* https://github.com/ixaustralia/ixaustralia-snmpcollector: thanks to [Tim Raphael](https://github.com/tardoe)
* https://github.com/topranks/mib2SnmpCol : thanks to [Cathal Mooney](https://github.com/topranks)

You can also use curl as a way to import,  previouly exported data in json format with the export web-ui tool.  You need a valid cookie got from the login process.

````
curl --cookie "snmpcollector-sess-instance-cookie=XXXXXXXXXXX"  -F "auto_rename=false" -F "over_write=true" -F "export_file=@/path/where/the/file/is/exported_file.json" http://snmpcollector/api/cfg/import
````