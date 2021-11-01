# Analyzing OpenSync output

OpenSync produces .xdf file, which can be read into python using pyxdf ([conda](https://anaconda.org/conda-forge/pyxdf)) ([pip](https://pypi.org/project/pyxdf/)). This example is based on analyzing the output from Gazepoint Biometrics device.

`streams, fileheader = pyxdf.load_xdf(fname)`

streams contains the information, saved as a number of dictionaries

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/analysis_streams.png)

Each dictionary contains the streamed marker (time\_series) and the time
when marker was streamed (time\_stamps). Info contains the name and
miscellaneous information for this particular marker.

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/analysis_markers.png)

Other dictionaries contain biometric or eyetracking data (example below
biometric)

![](https://github.tamu.edu/CognitionLab/OpenSync/blob/master/pics/analysis_bio.png)

Time series is a 7 x n array, where n is the number of recordings. Each
recording can be paired with a timestamp (time\_stamps).

The order of columns determines their meaning. Valid data means that the device (Gazepoint, in this case) was connected:

<table>
<thead>
<tr class="header">
<th>column index in the xdf file</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Explanation</td>
<td>Dial</td>
<td>Dial_valid (0 no, 1 yes)</td>
<td>GSR in Ohms</td>
<td><p>GSR_valid</p>
<p>(0 no, 1 yes)</p></td>
<td>Heart_rate</td>
<td><p>Heart_valid</p>
<p>(0 no, 1 yes)</p></td>
<td>Heart_pulse</td>
</tr>
</tbody>
</table>

