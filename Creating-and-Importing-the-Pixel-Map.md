UNFINISHED

Create/import csv for pixel locations and the order of pixels

Run 

## Have your pixel list ready:
A pixel list is a list of the XY coordinates (in millimeters, used for all dimensions) of the pixels on a camera. The easiest way to generate a pixel list is to export a Pick and Place file from a PCB design tool. The formatting utilizes a CSV file, each line is a pixel containing the object name, X coordinate, and Y coordinate. Here is an example:
```csv
U1,18,4
U2,25,4
U3,32,4
```