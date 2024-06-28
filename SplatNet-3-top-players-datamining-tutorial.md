# SplatNet 3 top players datamining

### Useful links:
Download Python: https://www.python.org/downloads/

Download Git: https://git-scm.com/downloads

### s3s 
https://github.com/frozenpandaman/s3s (Read sections: setup instructions and access browser)

https://github.com/frozenpandaman/s3s/wiki/in%E2%80%90browser-splatnet-3 (troubleshoot guide about accessing the main menu of the app)

### Setup instructions 
- Have python (coding language) and git (distribute & control system) installed on your computer.
- (For Challenge data) Have access to SplatNet 3 on your computer. Check frozenpandaman/s3s "setup instructions" and "access the app on your browser" sections
- Download the repository from the command line (macOS: Terminal; Windows: Command Prompt/PowerShell) by running `git clone https://github.com/shachar700/ink-scripts`.

### Extract Challenge Data
- Save to your computer the raw data from SplatNet 3:
  - Go to SplatNet 3 (https://api.lp1.av5ja.srv.nintendo.net/)
  - Navigate to Challenge > Season > Select a challenge > Select a rotation
  - Click F12 to inspect the page
  - Go to the Network tab, select Fetch/XHR
  - Refresh the page
  - On Chrome, Click the first graphql and check in the preview tab its content if it has the top players list.
  - In the preview tab, right click on "data" in the first row and select copy value. 
  - Paste it into a txt file and save it as json format. Save the file as "Challenge S01C01R01.json"
- Run the challenge script through IDE (integrated development environment) OR drag the file to the command prompt and press enter.
- Select the json file you created
- The script will run and create an output file in Downloads folder called "Challenge S01C01R01_out.txt"
- Open the file and copy its text
- Paste it in the Splatoon wiki

### Extract Splatfest Data
- Go to [splatoon3.ink/data](https://splatoon3.ink/data)
- download the raw data from the recent splatfests
- run the script from the fest folder
- Run the script through IDE (integrated development environment) OR drag the file to the command prompt and press enter.
- Select the json file you saved
- The script will run and create an output file in Downloads folder called "fest_output.txt" / "fest_jp_output.txt"
- Open the file and copy its text
- Paste it in the Splatoon wiki

### Extract X Battle Data
- Go to [splatoon3.ink/data/xrank](https://splatoon3.ink/data/xrank)
- download the data of the leaderboards and weapons
- run the two scripts from the x battle folder
- Run the script through IDE (integrated development environment) OR drag the file to the command prompt and press enter.
- Select the json file you saved
- The script will run and create an output file in Downloads folder called "input_name_out.txt"
- Open the file and copy its text
- Paste it in the Splatoon wiki

### Extra:
Video tutorial on how to access SplatNet 2 on your computer: https://www.youtube.com/watch?v=H2Xznqa-bHs

Old video tutorial on how to extract Splatfest data: https://youtu.be/Q0Vhr9eK7FM?si=h7xmO9oQPgE4Ctmz
