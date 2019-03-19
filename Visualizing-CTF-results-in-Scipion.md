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

Then, the Showj GUI (a different Java process) should appears:

<img src="images/vctf02.png" width=1000 alt="Project GUI">

