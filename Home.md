Welcome! AuthBot is an easy-to-setup and easy-to-use email verification bot for your Discord guilds.

This wiki will go over setting up AuthBot and the various configuration options.

# Installation

1. Clone this repo: `git clone https://github.com/justanotherbyte/authbot`.
2. Ensure you have Python 3.10+ installed. If not, visit [python.org](https://python.org).
3. Change directory (`cd`) into the `authbot` directory.
4. Install the dependencies via `pip install .` or `uv add .`.

You also need a PostgreSQL database. You can choose to run one locally or one in the cloud.

5. Setup your PostgreSQL database and have your connection URI on hand.

# Setting up the Discord Application

You need to create a Discord application on your [Developer Portal](https://discord.com/developers/applications).

1. Create a new application. Call it whatever you want.
2. Go to the `Bot` section on the sidebar. Click the `Reset Token` button to generate a new token. Copy this to your clipboard. We'll need this later.
3. Scroll down to `Privileged Gateway Intents`.
4. Turn on `Server Members Intent` and `Message Content Intent`. These are both required for AuthBot to function properly.

To generate an invite link, visit the `Installation` tab on the sidebar.

5. Ensure the `Guild Install` settings are set to:
    - User Install: `application.commands`
    - Guild Install `application.commands` `bot`
      - Permissions: `Administrator` (or any permission that allows the bot to assign roles.)

5. Use the install link on the same page to add it to your guilds.

# Configuration

Now, we'll actually configure AuthBot.

> [!IMPORTANT]
> Rename `config.example.py` to `config.py`.

1. Visit the `config.py` file. Each setting is marked with comments explaining each setting.

The context variables are listed here To use them, prefix the variable name with a dollar sign, example: `$MENTION` or `$BOT_NAME`:

## `WELCOME_MESSAGE`:

| Variable | Description |
| -------- | ----------- |
| `MENTION`  | Mentions the member in question. |
| `GUILD_NAME` | The name of the guild they joined. |


## Email templates:

Email templates allow to configure what the email AuthBot sends to new users with their authentication code looks like.

The context variables avaialble to you are:

| Variable | Description |
| -------- | ----------- |
| `CODE`   | The authentication code AuthBot generated. |
| `DISCORD_USER_ID` | The account ID used to join one of your guilds. |
| `EMAIL` | The email given to send the auth code to. |
| `INSTITUTE` | Shorthand to access `config.INSTITUTE_NAME`. |
| `BOT_NAME`  | The bot's name that you set in the Discord application portal. |

> [!WARNING]  
> You **must** make use of the `$CODE` context variable. Failure to do so will result in your members receiving an email with no Auth code!

# Deployment

It's recommended to deploy on a VPS. Simply run the `launch.py` file via `python3 launch.py` or `uv run launch.py`.

# Configure on servers

Add AuthBot to any server you want protected. Now, create a role that authenticated users will receive. Setup the role permissions accordingly such that users with that role will see channels you want them to see, and also hides channels you don't want them to see. There **must** be one public channel for users to run the `/verify` command in.

Run the `!setup <mention the role here>` command. The bot will configure the guild with that role.

*- That's it! Enjoy :)*
