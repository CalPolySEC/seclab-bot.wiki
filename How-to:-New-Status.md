# How to add a new status to the seclab bot

1. In sec-lab-bot-py add BANNER_<name of new status> with other banners
2. Use same formatting of FIGLET.renderText to add what the status will display on the bot
3. In while loop (currently line 206) add a check for specific key press using the ch variable
4. Create status using format:
<pre>
if ch == ord(<b>KEY</b>):
                reqtype = <b>STATUS NAME</>
                success = ssl_request(reqtype)
                if success:
                    ncurses_write(win, <b>BANNER NAME</b>)
</pre>