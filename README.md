Scanning the WoT Blitz client of any version

The tool is designed to scan the WoT Blitz game client of any version. It supports scanning of unpackaged client folders for various versions on Windows, Android, and iOS. Differences in structure between versions are taken into account heuristically, which allows files to be processed correctly even if the internal data organization changes from version to version.

How to use

    Unpack the ZIP archive to any convenient location.

    Run the RUN_SCANNER.bat file.

    Click the "Select folder" button.

    Specify the folder with the WoT Blitz client.

    Click "SCAN AND CREATE JSON".

Important

Closed files in the .dvpl, .pak, and .obb formats are currently only accounted for, but not unpacked. This means that the scanner detects and records such files during the processing, but their internal contents remain inaccessible for extraction. Accordingly, the JSON file contains the found resources, not ready‑made game models or the final tank base. In other words, the scan result is a list of detected resources and metadata, not fully assembled and ready‑to‑use assets.
