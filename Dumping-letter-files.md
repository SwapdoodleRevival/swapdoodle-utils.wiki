This guide describes the process of dumping your letters for viewing in Swapdoodle-utils.

1. In FBI, navigate to **Ext Save Data**:   
![step 1 image](https://github.com/user-attachments/assets/dc2d96d0-461c-472e-a2f0-411563401412)

2. Find *Swapdoodle* and select **Browse User Save Data**:  
![step 2 image](https://github.com/user-attachments/assets/34b771b3-fd9f-4e0b-8926-c935272f3ca4)

3. Navigate to `./user/letter`, select **\<current directory\>** and **Copy the entire directory** to your clipboard.

4. Paste the directory somewhere on your SD card.

5. Copy the files from your SD card to your computer, either by physically ejecting the SD card, or via FTPd.

6. `./user/letter/XXXX/ltYYYY.bin`, where XXXX and YYYY are incrementing numbers, are the letter files you're looking for.

*Note: The letter files are LZ11 compressed. You do not need to (de)compress the files before using them with Swapdoodle-utils, it will automatically detect compressed-ness and process the file correctly.*