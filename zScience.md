### Data storage
The stock science data container is replaced by a solid state drive, that can store unlimited amounts of data. The data is organized in files, that can be managed using a dedicated UI.

### Data transmission
Files can be flagged for transmission home, and they will be sent to DSN at the first opportunity. The transmission happen over time: it could range from mere seconds to transmit some Mb with a 64kbps connections, to month-long tranmission of 10 Gb at 1kbps.

### Laboratory analysis
Some data is not transmissible: these are considered samples, and need to be recovered or analyzed in a lab. Samples are flagged for analysis, and they will be analyzed over time by a laboratory at the first opportunity. As the analysis proceed, the sample will be slowly converted into transmissible data.

### Transfering data between parts
It is possible to transfer files from a drive to another in the same vessel. It is very easy, almost trivial, and doesn't require a crew: it is sufficient to click on 'transfer data here' in the UI of the part desired. If the option is not present, it mean that the data is already stored in the part.

### Stock experiment support
The data storage system support arbitrary experiments, both stock and third-party ones. It does so by hijacking the data when the stock science dialog is created. Some experiments however use what is called 'triggered' data: for these, no hijacking is done and the data is send directly to the comms and transmitted only for loaded vessels.

### Tweaks
In addition to the above, the Science system tweak stock experiments return values, situations and biomes.