
# Installing the Tools

## I have installed the calibre plugins, but now I get an error “Plugin not configured! Decryption unsuccessful. This may be the first time you’ve used this plugin (or the first time since upgrading this plugin). You’ll need to open the customization dialog (Preferences->Plugins->File type plugins).”

You have an old version of the plugin for Barnes & Noble ePubs installed. Make sure you remove all of the old versions of the plugins after installing the new all-in-one DeDRM plugin.

## How do I remove the old plugins?
* Open calibre
* Select the menu “Preferences/Change calibre behavior”
* Select “Plugins” (on the bottom row, green jigsaw-puzzle button)
* Check the check box “Show only user installed plugins”
* Click on the “>” arrow in the line: “> File type plugins”
* For each old plugin in turn
    + Click on the plugin to select it
    + Click on the remove plugin button
    + Click on OK button in the confirmation dialog
    + If there are more to delete, click on the “>” arrow in the line: “> File type plugins” to re-open the list.
* Click “Apply” (top left of dialog)
* Click “Close” (bottom right of dialog)


# Using the Tools


## I have installed the calibre plugins and the book is not already in calibre, but the DRM does not get removed. It is a Barnes & Noble (nook) ebook.
Barnes and Noble changed the way they generate the decryption key for their DRMed ebooks starting in late 2014, with all accounts apparently being switched over to the new scheme by the end of March 2015.

There are currently two ways to get a decryption key for your Barnes & Noble (nook) ebooks:

1. Install Nook Study (Windows download, Macintosh download), and download your ebooks through that. The DeDRM tools v6.2.0 or later will pick up the decryption key from the Nook Study log files automatically.

1. Enter your Barnes & Noble account email address and password into the configuration dialog.  The DeDRM tools v6.2.2 or later will use this information to retrieve the decryption key from the B&N servers.  The email address and password will not be stored.


## Do the tools work on books from Kobo?
For Kobo books, we recommend that you install the obok plugin. If you don't want to use the obok plugin, for most boooks Kobo allows you to use Adobe Digital Editions. Once you have installed ADE, you must authorise it with an Adobe ID. (Failing to do that will link your DRMed ebooks to this particular installation of ADE, instead of to an ID that can be used with any new installation.) Do this before you try getting any DRMed ebooks loaded into Adobe Digital Editions. (Help menu/Authorize Computer… Choose Adobe ID for “ebook Vendor” and enter your Adobe ID and password. Adobe ID is usually your email address, and is free to register for with Adobe.)

OK, so now you have installed ADE and authorised it with an Adobe ID.

Your Kobo books are available online in your Kobo library at http://www.kobobooks.com/library/reading.html

Some are DRM free and have a blue button “DOWNLOAD EPUB”.

Some are Adobe DRM eubs and have a blue button “ADOBE DRM EPUB”

Clicking on the “ADOBE DRM EPUB” button downloads a ‘.acsm’ file. This is a link file used by Adobe Digital Editions to download the actual ePub, and it is at this point that the DRM gets applied for your installation of Adobe Digital Editions. Make sure your ADE is authorised to your Adobe ID before doing this next step.

Right-click on the ‘.acsm’ file and select Adobe Digital Edition to open it. It will open Adobe Digital Editions, and your ePub will download. See Where are my ebooks? to find the location of the downloaded ADE ePub. You can now use whichever of the ADE DRM removal tools is most convenient for you on this file to obtain your DRM-free ePub.

# General Questions

## I’ve bought Mobipocket ebooks from an on-line retailer without having to enter the PID of my copy of Mobipocket Reader, and I can read them in Mobipocket Reader. But when I try to convert them to another format, calibre says that they have DRM, but the tools say they don’t contain a PIDs, and I should open them in Mobipocket Reader. What’s going wrong?

The books are downloaded without a PID, but still encrypted. Opening them in Mobipocket Reader causes Mobipocket Reader to create a copy of the ebook that contains with the Mobipocket Reader’s PID. This copy is stored in the My ebooks folder in your My Documents folder. It’s this copy that you must use with the DRM removal tools.

## I have an old encrypted PDF file that won’t open in Adobe Digital Editions, how can I remove the DRM?

If your PDF ebooks cannot be read in Adobe Digital Editions, the tools here cannot help. They are probably encrypted using the Content Server 3 (or earlier) methods which Adobe no longer support, not even to allow conversion to Content Server 4 (AKA Adobe Digital Editions).

See http://www.adobe.com/products/contentserver/migrate.html for more details.

Adobe only allowed a nine month window (March-December 2009) for migration to Adobe Digital Editions after the Content Server 3 servers were discontinued.

You might be able to find tools to remove the DRM from other sites, but there are several different old encryption schemes for PDF files, and I’m unfamiliar with them. Tetrachroma’s blog http://tetrachroma.wordpress.com/ might be a good starting point for Windows users, as he’s done a lot of work on some PDF DRM scheme called ‘File Open’.

## What about Microsoft LIT?

Microsoft LIT format ebooks using Microsoft’s DRM scheme can have the DRM removed using ConvertLit from http://convertlit.com/, if and only if you still have a working installation of Microsoft Reader.

