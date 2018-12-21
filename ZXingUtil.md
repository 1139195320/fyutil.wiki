you can draw a qr image by one line code.   
the logoFilePath and note are optional.   
the logo will show center in qrImage, the note will show below of qrImage, if they not null.   
codeFile is generated qrFile, qrUrl is the qrContent.   
``` java
boolean drawLogoQRCode(String logoFilePath, File codeFile, String qrUrl, String note)
boolean drawLogoQRCode(String logoFilePath, String codeFilePath, String qrUrl, String note)
```
you can analysis a qrFile by one line code too.   
this method will return the qrFile's content and encode ...   
``` java
Map<String, String> getDataFromQrCodeFile(String qrCodeFilePath) throws FileNotFoundException
```
we set the default style:   
``` java
public static final int QRCOLOR_DEFAULT = 0xFF000000;
public static final int BGCOLOR_DEFAULT = 0xFFFFFFFF;
public static final int WIDTH_DEFAULT = 400;
public static final int HEIGHT_DEFAULT = 400;
```
you can define your custom qrImageFile, eg: qrColor, bgColor and size.
``` java
setQrColor(int qrC)
setBgColor(int bgC)
setWidth(int w)
setHeight(int h)
```