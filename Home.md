Welcome to the BasicBot wiki!

# How to set your bot up:

1. Find the `bot.py` file in your Replit.
2. Click the "Run" button in your Replit and wait for the packages to install.
3. And your `done!!`

# How to create commands:
1. Go to the `bot.py` file in your Replit.
2. Ensure your Repl project isn't running.
3. Paste this code into your `bot.py` file:
```python
@bot.command()
async def command_name_here(ctx):
  # Any logic you want to execute here..
```
> :warning: **If you don't have CTX as an attribute,** The COMMAND WILL NOT FUNCTION.

# Supporting command arguments:
1. Go to the `bot.py` file in your Replit.
2. Ensure your Repl project isn't running.
3. Get the command you want to edit, and put one argument next to **ctx**:
```python
@bot.command(pass_context=True)
async def argument_command(ctx, arg):
  await ctx.send(f"Sended argument here: {arg}")
```
> :warning: **If you put your argument *before ctx***, the command will not function. Example: `async def command_name_here(arg,ctx):` Always put arguments after ctx. If you want the user to not require an argument in a command, use this: `async def command_name_here(ctx,arg=None):` for this, always put an equal sign pointing to `None`, like in the code.

# Keeping your bot online:
  ⚠️- The hardest part is already done by default, so do these steps:
1. Next head over to [https://uptimerobot.com](https://uptimerobot.com) and create a new account! If you already have an account, login with that!
> ⚠️ UptimeRobot is a special service that other people use to keep their bots up!
  - Next, you should be redirected to their dashboard. Click ‘Add New Monitor’ to start!
  - Set ‘Monitor Type’ to ‘HTML’.
  - Go back to your Replit project. You should have a window open in your project with a ‘404 Not Found’ content.
  - At the top, copy the URL of the frame.
  - Go back to UptimeRobot and make a ‘Friendly Name’.
  - After your done, paste your URL into ‘URL(or IP)’ field.
  - You can set the Monitoring Options to however you like and click ‘Submit’.
  > If it prompts you with ‘You have no email!’ then dismiss it.

2. Your all done! Thank you so much for staying in the tutorial!!

**New tutorials** coming soon!