# How to add a new status to the seclab bot
## test
### test

1. In sec-lab-bot-py add BANNER_<b>NEW STATUS</b> with other banners
2. Use same formatting of FIGLET.renderText to add what the status will display on the bot
3. In while loop (currently line 206) add a check for specific key press using the ch variable
4. Create status using format:
<pre>
if ch == ord(<b>KEY</b>):
                reqtype = <b>NEW STATUS</b>
                success = ssl_request(reqtype)
                if success:
                    ncurses_write(win, <b>BANNER NAME</b>)
</pre>
5. Add FLAG_<b>NEW STATUS</b>_REQ = 0x<b>BYTE</b>
6. In the ssl_request function add your new reqtype to the list of status
7. In make_request function add elif for your reqtype