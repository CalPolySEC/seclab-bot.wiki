# How to add a new status to the seclab bot

1. In sec-lab-bot-py add BANNER_<name of new status> with other banners
2. Use same formatting of FIGLET.renderText to add what the status will display on the bot
3. In while loop (currently line 206) add a check for specific key press using the ch variable
4. Create status using format:
'''python
if ch == ord('c') and state == STATE_OPEN: # coffee mode
                reqtype = "coffee"
                success = ssl_request(reqtype)
                if success:
                    ncurses_write(win, BANNER_COFFEE)'''