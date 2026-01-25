The File Parameters are used to determine the location of the data file and optionally which table or attribute to use for loading the dataframe. You can also pass cache instructions. It takes the following parameters.

|Parameter|Description|
|----|----|
|File Name|Name of file to be read. Can be absolute path or just base file name.|
|Directory|Directory that holds the data file (File Name should hold base file name)|
|Cache Instruction|Use Reload if file should be re-read or Clear if file contents should be cleared from cache to free up memory|
|Table Name|Name of the table to return if data file is SQLite|
|SQL|SQL to be used to retreive data if data file is SQLite|
|Attribute|Can be either table name if data file is SQLite or name of Python object attribute if data file is pickle|


