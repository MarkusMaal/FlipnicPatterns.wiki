You can access the data for Flipnic by following this process.

## Copy BIN files from the game disc

If you dumped the game already and have an ISO file, you need to extract these files from the ISO file.

<img width="527" height="258" alt="ISO file with TUTO.BIN, RES.BIN, STR.BIN and FONT.BIN highlighted" src="https://github.com/user-attachments/assets/27abbbc5-da8d-4bce-93bf-c7ff3ac1cf1e" />

## Extracting content from BIN files

The game data is contained inside these BIN files. A recommended tool to extract data from these files is [FlipnicFileTool](https://github.com/MarkusMaal/FlipnicFileTools/releases). Download the latest version that is compatible with your OS.

Next we want to open a command prompt/terminal in the same folder where we downloaded the executable file. So, if the file is located at "C:\Users\Example\Downloads\" we want to run `cd C:\Users\Example\Downloads`.

Try running `FlipnicFileTool --help` (on Windows) or `./FlipnicFileTool --help` (non-Windows). You should see something like this:

<img width="593" height="507" alt="Terminal window displaying the output of running this command" src="https://github.com/user-attachments/assets/04d86c86-c2af-46bf-a155-7d7d0619cd59" />

To perform real extraction, you can run the following commands:

- `FlipnicFileTool --input <full path to FONT.BIN> --extract-files --output FONT`
- `FlipnicFileTool --input <full path to RES.BIN> --extract-files --output RES`
- `FlipnicFileTool --input <full path to STR.BIN> --extract-files --output STR`
- `FlipnicFileTool --input <full path to TUTO.BIN> --extract-files --output TUTO`

The extraction may take a few minutes during which you should see an output that looks like this:
<img width="322" height="23" alt="Screenshot displaying the text 'Extracting CHAP01.PSS (202.11 MiB)'" src="https://github.com/user-attachments/assets/30b7a5ca-f433-4a8f-853a-bc676bcfe79b" />

Once the extraction is complete, you should have FONT/RES/STR/TUTO folders containing game data in the same folder you had FlipnicFileTool in.