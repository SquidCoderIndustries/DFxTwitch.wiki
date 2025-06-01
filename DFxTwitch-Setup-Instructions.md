Welcome to DFxTwitch! Follow these steps to integrate your Twitch and Discord accounts so you can start streaming and triggering in-game events.

This guide assumes you have the requirements installed already.


---

## Twitch Integration Setup

To connect DFxTwitch to your Twitch account, you need to create a Twitch Developer Application. This lets the app read chat messages, detect channel point redemptions, and more.

### Step 1: Create a Twitch Developer Application

1. Go to the [Twitch Developer Console](https://dev.twitch.tv/console/apps).
2. Click **“+ Register Your Application”**.
3. Fill in the form:
   - **Name**: (any name you like, though you can't name it anything with `Twitch` in the name etc)
   - **OAuth Redirect URLs**:  
     `http://localhost:3000`  
     > This must be **exactly** as shown.
   - **Category**: `Game Integration`
4. Click **Create**.

### Step 2: Get Your Client ID and Secret

1. After the app is created, click on it.
2. Copy the **Client ID**.
3. Click **“New Secret”** to generate your **Client Secret**, and copy it.

> Keep your Client Secret private. Do not share it publicly.

### Step 3: Connect in DFxTwitch

1. Open the DFxTwitch application.
2. Click **Connect to Twitch**.
3. Paste in your:
   - **Client ID**
   - **Client Secret**
4. A browser window will open — authorize the app with your Twitch account.
5. After login, Twitch integration is complete!

---

## Discord Bot Setup

DFxTwitch can also post messages to your Discord server using your own bot token.

### Step 1: Create a Discord Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **“New Application”** and give it a name.
3. Go to the **Bot** tab and click **“Add Bot”** → **Yes, do it!**
4. Under the Bot section, click **Reset Token** and copy the new token.

> Keep your bot token private.

### Step 2: Invite the Bot to Your Server

1. Go to the **OAuth2 → URL Generator** tab.
2. Select **scopes**:
   - `bot`
3. Under **Bot Permissions**, choose:
   - `Send Messages`
4. Copy the generated URL and open it in your browser.
5. Invite the bot to your server.

### Step 3: Enter Details in DFxTwitch

1. Open DFxTwitch and click on **Connect to Discord**.
2. Enter:
   - **Bot Token**
   - **Channel ID** 
   > To get the Channel ID: In Discord: Go to User Settings → Advanced → Enable Developer Mode. Right-click the target text channel → Click Copy Channel ID.

3. Click **Connect to Discord**.

---

You're now fully set up to stream with DFxTwitch!

- Twitch events like chat, redemptions, follows, and subs will now trigger actions.
- Discord messages will post to your selected server and channel.

