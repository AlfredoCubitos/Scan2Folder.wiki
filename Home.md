# Welcome to the Scan2Folder wiki!

Scan2Folder is a small program especially for HP-MFP CM1312 printers.  
But this program may work with other HP-MFP printers as well.

The HP-MFP printers are network printers with a nice feature so called: Print to Folder.  
This feature has its own button, but if you are using Linux this feature unfortunately is not available.

But with this tool you can use this button with Linux as well.
 
## What is this feature for?
Especially network printers may not live in the same room where your computer lives or they are not directly connected with your PC anyhow.

So if you want to scan a document its very useful when the document is stored on your computer anyway.

## What does this tool do?
This tool connects your scanner with your PC.

**NOTE:** Assumed your HP-MFP device is correct configured on your box with the *sane* backend. 

When you are using the Scan to Folder feature, all the images are stored in a folder on your computer.
The images will have all the same name with a number extension e.g. *my-scanns_[1 .. n].png*.

After scanning is finished you can start an OCR-Process which will create searchable a PDF-Document from your scanned images.

## The Config Menu

### Image enhancement
In the Settings Dialog you can define some image enhancement settings.
These settings are stored and used automatically used for each scanned image.

To define this enhancement values you have to start a scan process first.
Then you scan an image and do your settings.

### OCR
If you want to start an OCR-Process, you can enable it here.

Sometimes you want to select a region of a page, you can do that with the crop tool.
Draw a rectangle over the region you want and save the values.

The Crop-Process will use this values for all pages!

## The Scan Process
1. If the tool found a scanner it is listed in the scanner section
2. Select a scan mode Black and White, Gray or Color
3. Select a path where to store your images
4. Define an image name
5. Select a scan resolution
6. Start the scan process
7. Scan your document by using the Scan to Folder Button
8. Stop the scan process, after you have scanned all pages

During the scan process all images have the same name.  
If you want different names you have to stop first, change the name and start again 
