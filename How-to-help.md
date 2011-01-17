The current workflow for the OEB is:

1. The original Twentieth Century New Testament is translated into USFM files and stored on GitHub under source. Mistakes in transcription are fixed here.
2. Changes to update the TCNT for accuracy and modern language are put into patch files, and stored in patches.
3. These are then applied automatically by the build.py script to create the OEB in the patched directory.
4. The tools in the USFM-Tools github repository are then used to create the web versions, pdf file and so on.

To help the OEB:

1.  Get an account on Github so you can edit this wiki and submit issues
2.  Download the current plain text version of the OEB from the openenglishbible.org website, or use the simple html version. This is so you can be exactly sure which chapter and verse you are looking at.
3.  If you find an issue you think could improve the OEB, then go this issues tab above and create a new issue. Tag it with 'Typos' for spelling, punctuation or capitalisation problems, 'Old-Fashioned' for language which is accurate but dated or in too high a register for modern readers, 'Accuracy' if the translation appears to have an accuracy issue, or 'Better-Wording' if the language is modern and accurate, but is clumsy or could otherwise be improved.  If your comment isn't covered by these tags, either use 'Other' or create a new tag. We will then look at the issue, and may comment, or just implement the change!

