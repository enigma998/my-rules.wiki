## What is Tupperbox?

Tupperbox is a Discord bot that allows you to create and talk through fake bot profiles, making it ideal for plural users and roleplay enthusiasts. Each "tupper" functions as a separate character profile that you can switch between seamlessly with every message you send. The bot works by recognizing specific "brackets" (trigger phrases) that tell it which character you want to speak as.

*Use of Tupperbox in my roleplays is **optional.** Use it if you want to. Or just change your display name to your character’s name.*

## Getting Started

**Register and Link Your Account**

1. Visit https://tupperbox.app/ and click "Login"
2. Authorize the connection with your Discord account
3. This creates your Tupperbox account and links it to Discord

## Creating Your First Tupper

### Method 1: Dashboard Creation (Recommended)

1. Go to https://tupperbox.app/dashboard/list
2. Click the plus button to add a new tupper
3. Fill out the required information:
    - **Name**: Your character's display name (e.g., "Aragorn", "Luna Lovegood")
    - **Brackets**: The trigger phrase you'll type (e.g., `aragorn:text`, `luna:text`)
4. Click "Save Changes"

The dashboard method offers precise control over image cropping and allows you to organize tuppers into folders.

![Tupperbox](https://i.postimg.cc/4NxjQhHD/a07d0a82-889b-45ce-a949-4e5ca18c2c77.webp)

### Method 2: Discord Commands

Use the `tul!register` command directly in Discord. Do this in <#1273347942727548969>:

```markdown
tul!register CharacterName brackets:text
```

**Examples:**

- `tul!register Steve steve:text`
- `tul!register "Luna Lovegood" luna:text` (use quotes for multi-word names)

**Important**: The word "text" in brackets is a placeholder - you'll replace it with your actual message when using the tupper.

## Using Your Tuppers

### Sending Messages (Proxying)

Once you've created a tupper, sending messages is straightforward:

1. Type your brackets in any channel where Tupperbox is present
2. Replace "text" with your actual message
3. Tupperbox will delete your original message and replace it with the tupper's message

**Example:**

- Your brackets: `steve:text`
- You type: `steve: Hello everyone, how's everyone doing today?`
- Result: A message appears from "Steve" (with their avatar) saying "Hello everyone, how's everyone doing today?"

## Managing Tupper Messages

Tupperbox provides several ways to interact with sent messages using reaction emojis:

- **❓**
    - Query who sent the message (sends info via DM)
- **❌**
    - Delete a message you sent through a tupper
- **📝**
    - Edit a message you sent through a tupper

Alternatively, use Discord commands:

- `tul!edit <new message content>` (reply to the message you want to edit)
- `tul!delete` (reply to the message you want to delete)
- `tul!showuser` (reply to see who sent a tupper message publicly)

## Multiple Character Conversations (Multiproxying)

Create conversations between your own characters in a single message:

`textaragorn: We need to move quickly through Moria. gimli: Aye, but watch out for goblin ambushes! legolas: My bow is ready for whatever we encounter.`

Each line with brackets becomes a separate message from different tuppers.

# Advanced Customization

## Adding Avatars and Visual Elements

**Setting Avatars:**

1. **Dashboard method**: Upload images directly with precise cropping control
2. **Discord method**: `tul!avatar "TupperName" [image URL or attachment]`
3. **During registration**: Attach an image file while using `tul!register`

**Best practices for avatars:**

- Minimum resolution: 180x180 pixels
- Optimal resolution: 512x512 pixels
- Choose images that look good when cropped to a square
- Premium users get high-quality image storage

### **Cropping Options** (Discord method):

You can specify where to crop images using directional parameters:

`texttul!avatar "CharacterName" crop:center [image URL] tul!avatar "CharacterName" crop:top-left [image URL]`

Available crop positions: `top`, `bottom`, `left`, `right`, `center`, `top-left`, `top-right`, `bottom-left`, `bottom-right`

### Descriptions and Character Details

Add rich descriptions to your tuppers for better organization and roleplay depth:

`texttul!describe "CharacterName" A mysterious wizard with a tendency for dramatic entrances and an affinity for ancient magic.`

Descriptions appear when using `tul!show` or `tul!list` commands and when others use the ❓ reaction on your messages.

### Organizing with Groups

Groups help organize multiple tuppers into categories or storylines:

**Creating and Managing Groups:**

`texttul!group create "Fantasy Characters" tul!group add "Fantasy Characters" Aragorn tul!group add "Fantasy Characters" Gandalf tul!group describe "Fantasy Characters" Characters from our D&D campaign tul!group avatar "Fantasy Characters" [image URL] tul!group tag "Fantasy Characters" (Fantasy)`

**Group Features:**

- **Group avatars**: Visual representation in lists and dashboard
- **Group tags**: Text that appears next to member names when proxying
- **Group descriptions**: Help organize and identify character collections

# Autoproxy: Advanced Automation

Autoproxy eliminates the need to type brackets for every message, perfect for extended roleplay sessions.

## Setting Up Autoproxy

**Basic autoproxy** (all messages become tupper messages):

`texttul!auto CharacterName`

**Sticky mode** (switches to the last manually triggered tupper):

`texttul!auto sticky`

**Scoped autoproxy** (limit to specific channels/servers):

`texttul!auto CharacterName channel tul!auto sticky server tul!auto CharacterName category`

## Controlling Autoproxy

When autoproxy is active:

- **Single backslash** (`\\`): Send one regular message without the tupper
- **Double backslash** (`\\\\`): Clear the current autoproxy tupper (in sticky mode)
- **Manual brackets**: Override autoproxy temporarily with a different tupper

**Turning off autoproxy:**

`texttul!auto off tul!auto clear`

# User Settings and Privacy

## Privacy Controls

Control who can see your tupper information:

`texttul!private on          # Enable privacy globally tul!private off server  # Disable in specific server`

When privacy is enabled, others cannot use `tul!list` or `tul!find` to view your tuppers.

## Proxying Controls

Manage where Tupperbox checks for tupper messages:

`texttul!proxy off global    # Disable tuppers everywhere tul!proxy on server     # Enable in specific server only tul!proxy off channel   # Disable in current channel`

## Scoped Settings

Settings follow a hierarchy: Default → Global → Server → Category → Channel → Thread

More specific scopes override broader ones, allowing precise control over where and how your tuppers work.

# Troubleshooting Common Issues

## Tuppers Not Working

1. **Check bot presence**: Ping Tupperbox in the channel - `@Tupperbox`
2. **Run diagnostics**: Use `tul!diagnose` for configuration issues
3. **Verify permissions**: Ensure Tupperbox has necessary Discord permissions
4. **Check proxying settings**: Use `tul!proxy status` to verify proxying is enabled

## Message Display Issues

**Blank responses**: Enable "Embeds and Link Previews" in Discord settings under "App Settings > Text & Images"

**Broken avatars**: Usually temporary Discord issues; avatars may need re-uploading

**Duplicate messages**: Check for permission conflicts or multiple proxy bots

## Performance Issues

- **Bot lag**: Check Tupperbox status on their website or community Discord
- **Name recognition**: Ensure exact spelling when referencing tuppers in commands
- **Emoji issues**: Nitro/global emojis may not work with tuppers due to Discord limitations

# Best Practices and Tips

## Bracket Design

- Keep brackets short and memorable (e.g., `char:text`, `>text<`, `[text]`)
- Use character initials or short names
- Avoid common punctuation that might trigger accidentally
- Consider using emojis for unique, easily identifiable brackets

## Organization Strategies

- **Group by story/campaign**: Create separate groups for different roleplays
- **Group by relationship**: Friends, family, antagonists, etc.
- **Use descriptive tags**: Help identify character roles at a glance
- **Regular maintenance**: Remove unused tuppers to keep your list manageable

## Roleplay Etiquette

- Always respect server rules regarding tupper usage
- Use autoproxy sparingly in busy channels
- Consider privacy settings in public servers
- Be mindful of character limits and message frequency

# List of Essential Commands

Here's your quick reference for the most important Tupperbox commands:

**Basic Commands:**

- `tul!register`
    - Create a new tupper
- `tul!remove`
    - Delete a tupper
- `tul!list`
    - View your tuppers
- `tul!avatar`
    - Set tupper avatar
- `tul!rename`
    - Change tupper name
- `tul!brackets`
    - Modify tupper brackets

**Organization:**

- `tul!group`
    - Manage tupper groups
- `tul!show`
    - View detailed tupper info
- `tul!find`
    - Search server tuppers
- `tul!describe`
    - Add tupper descriptions

**Settings:**

- `tul!auto`
    - Configure autoproxy
- `tul!proxy`
    - Enable/disable proxying
- `tul!private`
    - Privacy settings
- `tul!cfg`
    - Server configuration (admin)

**Message Management:**

- `tul!edit`
    - Edit tupper messages
- `tul!delete`
    - Delete tupper messages
- `tul!showuser`
    - Reveal message sender

**Data Management:**

- `tul!export`
    - Backup your tuppers
- `tul!import`
    - Import tuppers
- `tul!purge`
    - Remove unused tuppers

**Utility:**

- `tul!help`
    - Command help
- `tul!dash`
    - Dashboard link
- `tul!diagnose`
    - Troubleshooting