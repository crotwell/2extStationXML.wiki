
Need sisxmlparser2_0.py in same directory, available here:
[http://maui.gps.caltech.edu/SIStrac/wiki/SIS/Code](http://maui.gps.caltech.edu/SIStrac/wiki/SIS/Code)

Also need the NRL checked out in same directory and named nrl with:
`svn checkout http://seiscode.iris.washington.edu/svn/nrl/trunk nrl`

to match sensors and loggers in stationXML with NRL do:
`python checkNRL.py <stationxmlFile>`

to convert stationXML to extendedStationXML (which doesn't actually work yet) do:
`python sta2extsta.py <stationxmlFile>`
output will be in <stationxmlFile>.extstaxml, and yes I know this is a horrible name... :(

