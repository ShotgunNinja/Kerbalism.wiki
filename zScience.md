> Everything in the world is about data.

### Storage
The stock science data container is replaced by a solid state drive. The data stored is organized in files, and can be managed using a dedicated UI.

### Transmission
Files can be flagged for transmission home, and they will be sent to DSN at the first opportunity. The transmission happen over time, even when the vessels are unloaded. Transmission times could range from mere seconds to months, depending on the size of the file transmitted and the transmission rate of your connection.

### Laboratory analysis
Some data is not transmissible: these are considered samples, and need to be recovered or analyzed in a lab. Samples are flagged for analysis, and then analyzed over time in a laboratory. As the analysis proceed, the sample will be slowly converted into transmissible data.

### Transfering data between parts
It is possible to transfer files from a drive to another in the same vessel, even without a crew: it is sufficient to click on 'transfer data here' in the UI of the part desired. If the option is not present, it mean that the data is already stored in the part.

### Transfering data between vessels
When two vessels dock, their Hard Drives are merged. When they undock instead, one of the vessels get all the data: the one containing the active Hard Drive part. EVA Kerbals can interact with Hard Drives by taking or storing data.

### Stock experiment support
The Science system support arbitrary experiments, both stock and third-party ones. It does so by hijacking the data when the stock science dialog is created.

### Triggered data support
Some experiments however use what is called 'triggered' data: that is, they send the data and register a callback function to be called once the data is received. It is not possible to transmit this kind of data in background. The Science system instead simply send it only for the loaded vessel, without going through the Hard Drive at all.

### Tweaks
Stock experiments get some tweaks: the data is transmissible completely or not at all, situations and biomes combinations have been altered, the need to repeat the same experiment in a situation multiple times has been removed, and the science credits returned have been rebalanced.