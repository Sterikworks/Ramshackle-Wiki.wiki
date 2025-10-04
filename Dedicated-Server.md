# Ports to Forward
- TCP/UDP 5000-5010

# Important Folders
- Scenario Folder: `%APPDATA%/LocalLow/Mountainous Development/REMProject/Scenarios`

# First Time Setup
- Launch game normally
- Create a new Scenario for your server
- Set 'Max Connected Players' accordingly
- Set 'Max Congruent Battles' to 1 or 2 (This set how many battles can run at the same time)
- Set 'Max Battle Size' to 8-12 (How many players can be in the same battle, Limited by system performance)
- Lastly launch into the world as if it was single player
- Then Exit the game
- Navigate to the game install directory
- There you should find a start_ramshackle-server.bat
- Run it and the server will start in a console window, It will use the last Scenario you loaded into

<img width="272" height="270" alt="image" src="https://github.com/user-attachments/assets/3a7b8122-a187-4429-b5b7-71b8d49f3456" />

# Connecting
- Refresh the Multiplayer Server List in-game
- After a bit, if everything is working correctly you should see your Scenario with a status box filled GREEN
- If there is an issue it wont show up at all or the box will be filled RED
- Connect to the Scenario via the Server List and **NOT** via the single player menu

![image](https://github.com/Sterikworks/Ramshackle-Wiki/assets/9995919/3c0ec0db-fe57-4715-8b24-1fc69146d5d1)

# Relaunching
- Just make sure that your server Scenario was the last single player Scenario loaded in-game
- And relaunch the start_ramshackle-server.bat

# Adding Custom AI vessels
- Navigate to the game install directory
- ^REMProject_Data
- ^CampaignVessels
- Copy over any .STERIK vessel files you like
- Relaunch Server **OR** type into chat from connected server: //ReloadVessels=1

![image](https://github.com/Sterikworks/Ramshackle-Wiki/assets/9995919/e6ab3f99-5a81-422c-b504-0a2dec76a4f4)
