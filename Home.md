
Need sisxmlparser2_0.py in same directory, available here:
[http://maui.gps.caltech.edu/SIStrac/wiki/SIS/Code](http://maui.gps.caltech.edu/SIStrac/wiki/SIS/Code)

Also need the NRL checked out in same directory and named nrl with:
`svn checkout http://seiscode.iris.washington.edu/svn/nrl/trunk nrl`

To speed the search for loggers up, a file with the final sample rate of each logger RESP file is
read. This way only RESP files that match the sample rate of the channel need be checked. To generate `python checkNRL.py --samprate > logger_samp_rate.sort`.

to match sensors and loggers in stationXML with NRL do:
`python checkNRL.py <stationxmlFile>`

to convert stationXML to extendedStationXML (which doesn't actually work yet) do:
`python sta2extsta.py -s <stationxmlFile> -o outputfile --nrl nrldir --delcurrent`

`--delcurrent` removes channels that are operating now.

`--nrl nrldir` checks responses for matches with the NRL

