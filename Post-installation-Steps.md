You've already got:

- Twitch account
- Mix It Up installed
- DFxTwitch MIU commands (installed via the installer)

Now let's finish setting things up by creating the **Channel Point Rewards in Mix It Up**, so viewers can trigger the magic!

---
### Part 1: The Easy Imports
1. Open **Mix It Up**.
2. Open the `DFxTwitch` folder in your computer's `Documents` folder.
3. In the DFxTwitch folder, go to the `Mix It Up` folder.
4. In the `Joining` folder, double-click on the `checkProf` file.
5. Leave the import type as `Chat` and hit "Ok"
6. Next, simply hit the save icon at the bottom middle of the window.

### Part 2: Action Groups
1. In the `DFxTwitch` folder, go to `/Mix It Up/Action Groups`.
2. Double-click on the `Generic Check Group` file.
3. Change import type from `Chat` to "Action Group" and hit "Ok".
4. If you do NOT wish to have more detailed info post in a Discord Channel just save the group here and skip to the next part.
5. Open the "Post if no error" action.
6. Click on that action's "Import actions from file button" (Not the one at the bottom, but the one above "Save to log")
7. Import the `Post Log to Discord` action.
8. Edit it to post in the correct channel and then save the group.

### Part 3: Events
1. Go to the **"Events"** section on the left sidebar.
2. Open the "Chat" category.
3. Click on "Add Command" for the "Chat Message Received" event.
4. At the bottom middle, click on the import actions from file button.
5. Go to the `DFxTwitch` folder, and then go to `/Mix It Up/Events`.
6. Import the `Dorf Chat` file.

### Part 4: Create Channel Point Rewards in Mix It Up and attach the commands to the redeems
1. Go to the **"Twitch Channel Points"** section on the left sidebar.
2. Click **"Create New Channel Point Reward"** at the bottom middle.
3. Fill in the name as you like (check the `Filemap` for recomendations) and hit "Ok".
4. In the `DFxTwitch` folder, go to the `Mix It Up` folder.
5. Find the folder that has the commmands you want (check the `Filemap` text file)
6. Double-click on the command file.
7. Change the import type to matching type (check "Import Type" in `Filemap`) and hit "Ok".
8. Set the reward name to match the correct redeem name and then hit the save disk button. Note: There will be duplicates but this is temporary and visual only. Swapping to any other sidebar menu and back fixes this bug.
9. Repeat this for everything else you will want. (Again, check the `Filemap`)

###  Part 5: Test It!

- In OBS you can redeem the channel points an infinite number of times.
- Viewers (or you, from another account) can also redeem the reward.
- If everything's linked right, the command will fire automatically.

### Part 6: In-game options
- If you want to have stream chat in game do the following:
    1. Set your stream game to Dwarf Fortress
    2. Launch Dwarf Fortress
    3. On the title screen, open the control panel with the text button in the top left or with `/`
    4. Go to the "UI Overlays" tab and type in the word "chat"
    5. Enable the `twitch-alerts.chatbox` overlay

#### Appendix A: Various Notes
When importing the `Generic Check` and `Spawn Something` commands, you will need to edit them to fit your needs.
For the checks, you need to set the `checktype` and `checkTarg` **values** (the right side things in angle brackets "<>")