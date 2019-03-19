After any CTF estimation run, you can click on **Analyze Results** button to visualize resulting parameters and images. 

<img src="images/vctf01.png" width=1000 alt="Project GUI">
Figure 1: CTF estimation job in the project GUI.

The following command should be launched in the terminal where Scipion is running.

```
java -Xmx2g -d64 -Djava.library.path=/home/josem/work/development/xmipp-bundle/build/lib 
-Dplugins.dir=/home/josem/work/development/xmipp-bundle/build/bindings/java/imagej/plugins 
-cp /usr/lib/jvm/java-8-openjdk-amd64/lib/*:/home/josem/work/development/xmipp-bundle/build/bindings/java/imagej/*:
/home/josem/work/development/xmipp-bundle/build/bindings/java/lib/*
 xmipp.viewer.scipion.ScipionViewer -i "Runs/000301_ProtGctf/ctfs.sqlite" --render _micObj.thumbnail._filename 
_psdFile _micObj.plotGlobal._filename --object_commands 'Display Ctf Analysis' --zoom 50 --visible id enabled 
_micObj.thumbnail._filename _psdFile _micObj.plotGlobal._filename _defocusU _defocusV _defocusAngle _defocusRatio 
_phaseShift _resolution _fitQuality   _micObj._filename --mode metadata --order id enabled 
_micObj.thumbnail._filename _psdFile _micObj.plotGlobal._filename _defocusU _defocusV _defocusAngle _defocusRatio 
_phaseShift _resolution _fitQuality   _micObj._filename --scipion 42332 363
```

Then, the Showj GUI (a different Java process) should appear:

<img src="images/vctf02.png" width=1000 alt="CTF results display">

Most of the important columns are shown and some of them can be rendered (e.g Image thumbnail and PSD). You can go to Display -> Columns and change the properties of the columns (Visible, Render, etc). For example, we could remove some of the columns here, as shown below:

<img src="images/vctf03.png" width=500 alt="Changing column properties">


### Changing to Gallery mode

We can also change to gallery mode and then only one of the rendered columns (the image thumbnail in this case) will be displayed in a gallery.

<img src="images/vctf05.png" width=1000 alt="Gallery Mode - thumbnails">

We can go to "Display -> Render label" and change what column will be displayed in the Gallery Mode. In the CTF case, it can be also useful to visualize the PSD with Thon rings:

<img src="images/vctf06.png" width=1000 alt="Gallery Mode - psd">

We can also select some labels to be displayed as text together with the image in the gallery (e.g, id, defocus, resolution)

<img src="images/vctf07.png" width=1000 alt="Gallery Mode - psd">


### Plotting values

A handy tool is the "Plot" capability of the Showj viewer. It allows to select different types of plots and the columns that will be used. Then it will launch a Python process to make the actual plot that will be displayed with Matplotlib.

For example, we could plot the Defocus U y V columns as follow:
<img src="images/vctf08.png" width=500 alt="Gallery Mode - psd">

Or we can make a histogram of the resolution values:
<img src="images/vctf09.png" width=500 alt="Gallery Mode - psd">