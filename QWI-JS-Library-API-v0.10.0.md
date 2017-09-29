# 1 <qwi-div> DOM object interface
\<qwi-div\> is the html tag to be used to insert a QWI instance in an HTML page. When an image, animation or slide-show, a \<canvas\> will be added to the DOM next to the \<qwi-div\>, unless you explicitly request not to or if you define one. When a document, an \<iframe\> inside the \<qwi-div\> is created.  
See below the different attributes you may set.  

|Name|Use|
|---|--------------|
|src|Set the source|
|canvas|Set a particular existing canvas as the rendering canvas|
|ancestor|Set an ancestor|
|settings|Set rendering parameters|
|functions|Set some functions that will be called at precise moments|
|noautoload|Avoid auto loading|

In this chapter, we will see how to set theses attributes to exploit QWI capabilities.
## 1.1 Attribute : src
Depending on your needs, there are many ways to set the src attribute.
### 1.1.1 URL
The simplest and most intuitive way is to set src as an URL. The file will be downloaded, and displayed.
```HTML
<qwi-div src=”/images/mybeautifulimage.qwi”>
```
This will work whatever the QWI type.
### 1.1.2 Base64 / Base85Custom string
As with \<img\> tag, it is also possible to set src attribute to a Base64 or Base85Custom string. This is a suitable way to share a “self-decoding” QWI image as a html file, if QWI library is also included as a \<script\> element. Base85 relies on the same principle as Base64, but its overhead is smaller (typically 1/4 against 1/3). Base85Custom is a Base85 coding with a custom characters set, compatible with the HTML allowed characters.
```HTML
<qwi-div src=”data:image/qwi;base64,UVdJIQAKAOwBAAAAbAEAAAAAIAAgAAAAI0NPRGQBAACFA14BAAAAAaD9UwBwGqjuB6ACz8FzYLUX7AdWKipTwZMwFViBFVbcDc+B33Og4gcAKgAAACoAwEnASQDcCVZ7gdUR4Q7wYggreI3KuwHVqrvhP9zcBr4o6LCacBpAAEBAADzESJbNKT3CIE8Pv1QsWNDZMiB30MHqb9IeAJmg66k8fZ1FART9zPBinXUfinKCcFQyLymc4k1+CMRFKde1Hfg1BGacVqM7yn3wCSj+xihjlB3LJoDnDW+w7cGH4WukU1Z2lFTbYRjbPxUkQff464ifCFepozj+Lwt5oq0A5NkIenSGRBinlnqMg2niJm9YgWJDWj0LgBQ9qXiTpEvvUi+jeLONecTKGKzQjvMGTWto6C6iMEzqIuE0WUUG+EEYt5z9kYT0ogqnNOXKqr4PS4Ty7d2VicS2fe+cS9O1zvu45qFYPOut6a3TFGk5sSKP5ledNzX4H275KQOBHBlnAEVsAABsAAAAIAAgAAAAAAADgAAABwDw5JNPQoASTyBBCwAAAExheQBUAAAAgQYCAQBGAAAAXd0FevEuACMEIwQTAjPGCLFrjTEjBAAAAAAAAAAAAADAhAAAAAAAAAAAAAAAAAAAAADAhAANAAAA6JMfc4xG/CGfult2PABvEg/m”> </qwi-div>
```
```HTML
<qwi-div src=”data:image/qwi;base85Custom,0,2cEh;sp>Gt(((()(((,@(+K>H((((H=y46w(((,8(MEre(CC1)(0ypotco,JjU@hLbA).sC_>{4f3Kn<DBCUYnmE6Gonz0f*UKJ{(()QRed<oh(/qz{O^JP5pD_~rSy-z(9yexeC_>{Gz2RqGwfu1tI|=~E(CFpSv0Qhr8nB5@QP0)NB*UYFyIr0)P7~zbyTJ]LYS5txh4;/L-X,(8*80/*wlm^s)_ieyYP]Vop>I>)ZWor>RH[VXgN,lC]uDn*V47T*:QT*7I_=KaxwvdyPTnpT92E/s@nyj6ad3Y12,7*zT>HYxY_7c^uKdRijtrRuSXN;F=)LUh^2~J<32ee=2ZWWHV;RJw,nJs_rw7ZTTx,]Aq)7.US31h[dOd=gn77d]U9Y2McB:7a<|HJs6VnBjGA]~j^PjUd^jJ3LpY:GeH[{hR[5W,svMnE=tf:j7,w*]oJV<B4A0f0uV(DVD9rD,;KIQ_9QOPGz(3(6o((+o/((()?(+K>h!((,UVqYC4ZQ:t,x<w6y@((((3(4y(O((((|(CUP]((*Pn)s:Nh(-(lm)D)+vgcYa7UNNk0((MU+!!(663m!!!ed;F>()HwdWU]|O>aBJ8c{A6K(.NM6qwy0J”></qwi-div>
```
### 1.1.3 Array of URLs
To use the progressive loading feature of QWI, this is the thing to use. Whether you use the get_file.php provided with the lib, or prefer to use an already split QWI, src must be set as an array of URLs, with target files correctly ordered on the layers point of view. Please refer to the get_file.php chapter to learn how to use it.
The array shall be JSON compatible. Therefore, it is necessary to set strings with double quotes. 
```HTML
<qwi-div src=’[“/images/mybeautifulimage_part1.qwi”, “/images/mybeautifulimage_part2.qwi“]’> </qwi-div>
```
```HTML
<qwi-div src=’[“get_file.php?end=2&name=/images/mybeautifulimage.qwi”, “get_file.php?start=1&name=/images/mybeautifulimage.qwi”]’><qwi-div>
```
## 1.2 Attribute : canvas
This attribute allows to display the QWI file content on an existing canvas. If used, it shall be set to a valid DOM canvas object Id. Otherwise, a \<canvas\> will be created and added to the DOM.
```HTML
<canvas id=”mycanvas”></canvas>
<qwi-div src=”myfile.qwi” canvas=”mycanvas”></qwi-div>
```
## 1.3 Attribute : ancestor
Let’s consider that you want to get a thumbnail of a picture, and when user clicks on it, a pop-up opens with a full size of this same picture. QWI offers the possibility to get these two (or more) views from the same file, and to load only the needed data when necessary.  The ancestor attribute makes the link between related parts.
If the ancestor has loaded the full file, the src attribute of the new item can be omitted.
The ancestor shall be identified by its id string.
```HTML
<qwi-div id=”#1” src=”get_file.php?endw=300&name=images/mybeautifulimage.qwi”> </qwi-div>
<div class="popup">
  <qwi-div id="#2" src=”get_file.php?startw=300&name=/images/mybeautifulimage.qwi” ancestor=”#1” noautoload> </qwi-div>
</div>
<script>
    document.getElementById("#1").onclick = function(){
        QWI.load(document.getElementById("#2"));
    };
</script>
```
## 1.4 Attribute : settings
settings attribute controls different aspects of the decoding and rendering. The table below enumerates the different available settings.  

|Name|Default value|Description|
|----|:-----------:|-----------|
|loop|1|animation loops if not 0|
|autoPlay|1|automatically plays animation if not 0|
|waitItemsToPlay|0|wait that x elements/frames are decoded before playing an animation (first frame will be displayed anyway)|
|substitute|1|substitute the canvas to the qwi-div if not 0 (qwi type < 4)|
|itemsToDecode|0|number of items to decode (0 = all)|
|lowPriority|0|On a multi-core platform, this will limit the number of decoding processes if set to none null value|
|resolutionDrop|0|resolution to display (0 is full size, n will be 1/2n smaller on both directions)|
|maxWidth|undefined|select a resolution from a requested maximum width|
|maxHeight|undefined|select a resolution from a requested maximum height|
|previewDrop|0|resolution to display as a preview, while the resolutionDrop one is decoded (previewDrop > resolutionDrop). Preview |may be used with large images/animations.|
|previewWidth|undefined|auto select a resolution to preview from a requested maximum width|
|previewHeight|undefined|auto select a resolution to preview from a requested maximum height|
|showProgress|false|show a decoding progress bar in preview|
|DisplayedPages|0|number of pages to display, 0 for all (qwi type = 4)|
|editString|"Enter value of field "|help tag to show when editing a document field (qwi type = 4)|
```HTML
<qwi-div src=”images/mybeautifulanimation.qwi” settings=’{“loop”:0,”autoPlay”:0}’>
```
## 1.5 Attribute : noautoload
noautoload simply avoids the specific \<qwi-div\> to be automatically decoded when page loads. This implies the load operation to be done through a javascript call to pQWI.load() function. 
```HTML
<qwi-div id=”myqwi” src=”/images/mybeautifulimage.qwi” noautoload></qwi-div>
<script>QWI.load(document.getElementById(“myqwi”));</script>
```
# 2 Events
The table below lists the different available events. They all are DOM level 3 standard events (mostly from media events), but note that their meaning may differ from the standard.

|Name|Firing time|
|----|-----------|
|loadstart|Immediately after processing begins|
|loadeddata|After whole source data reception|
|load|When characteristics are knows (type, dimensions, frames,...)|
|loadend|Once all decoding operations are over|
|canplay|When waitItemsToPlay frames were decoded (animations only)|
|progress|When a frame/image was displayed|
|ended|When image displayed or each time last frame displayed or document rendering ended|
|play|When playing starts (animations only)|
|pause|When playing stops (animations only)|
|seeked|When a seek operation was performed (animations only)|

Actions may be attached to these events by usual methods. 