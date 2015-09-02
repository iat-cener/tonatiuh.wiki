# Tonatiuh's output files format #
Before run a Tonatiuh simulation users can select how the information want to be saved:
  * Not export. Selecting this option instructs Tonatiuh not to save any ray tracing results. This option could be of interest to verify that an optical system has been properly modelled before using the program to trace a large number of rays.
  * Binary data files. Selecting this option instructs Tonatiuh to save the ray tracing results into one or several binary files. The format of the binary files varies depending on the information the user wants to store from every photon. The specific format of the binary files produce by Tonatiuh is detailed in an associated ASCII file.
  * SQL Database. Selecting this option instructs Tonatiuh to save the ray tracing results in a SQL Database. Different database's tables are use to store different pieces of information:
    * **Surfaces**: stores the basic identification information of the surfaces the photons are intersecting.
    * **Photons:** stores the intersection-related information of each photon intersecting the concentrating geometry.
    * **WPhoton**: stores the power associated to each photon.
The following sections shows how read exported data with Mathematica or R.

## Binary data files ##
First, we will start reading the ASCII file to know which information have been saved during the simulation. The size of this file is not fixed, it depends export option used by the user.
The parameters exported for each photon are between the lines with the string “START PARAMETER” and the line with the string “END PARAMETERS”. One line is used to define each parameter exported.
Next the information related with surfaces is defined. Only surfaces related with the photons saved are defined in this file. This information the user must extract the lines between “START SURFACES” and “END SURFACES”. Each line between two strings defines the information about one surface that is the identifier used for the surface in the binary files and the URL of that surface.
Finally, the last line of the file is power per photon of the simulation.

|     [[<a href="https://picasaweb.google.com/lh/photo/EJVPhJwKBUCXXcyqo0hp8dMTjNZETYmyPJy0liipFm0?feat=embedwebsite"><img src="https://lh3.googleusercontent.com/-DDGBIcjjuYI/VebA_Q5ISKI/AAAAAAAAAdA/aT138F0G2hM/s800-Ic42/binary.png" height="192" width="576" /></a>]]                               |
|:-------------------------------------------------|
| **Figure 1.** View of a ASCII file created after a simulation.|

As mentioned, the file starts with the line "START PARAMETERS". The following lines are the parameters per each photon stored. In the image there are six lines before the string “END PARAMETERS”, so in the binary file 6 parameters per each photon have stored. The ASCII file also shows that only photons related with one surface have been stored, because there is only one line between “START SURFACES” and “END SURFACES”. Finally, the line for the power per photon is defined.
The values of the parameters for each photon are in the binary file or binary files stored using double precision real number in big-endian format. If the user defines a maximum size for the binary files, the information could be stored in more than one file. All the files are created with the same name and a suffix, the suffix is a number that represents the file index.
The file or files only have a sequence of real numbers, the values of the parameters. The values of a photon are not grouped, so taking into account the number of parameters stored per photon ( defined in the ASCII file ) and after reading and tuples of values of a photon can be created. After that, the user can execute desired post-processing.

Tonatiuh does not provide means for post-processing and representing the results of the ray tracing it carries out. At CENER either Mathematica or R applications are used for it. Here some of the functions that can be used to read parameter files can be seen:


***
[[User's Guide]] | [[Wiki Home|Home]]