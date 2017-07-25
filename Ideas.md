1 : Computers

Features needed:
Admins can spawn computer blocks (A head would be nice, I recommend the username "Alistor")
When I right click a computer the computer turns "on" and I can use /comp commands
Every computer should be embedded with an IP address (we'll make it shorter then real ones like 123.762) at the time of ACTIVATION (we'll want to setup a custom crafting recipe, so don't assign anything unique to each computer till the first time its placed and right clicked)
If I break a computer it's still a computer
/comp file filename | Computers can write/store/edit files (you can use Minecraft's ability to pre-fill the command input for this)
I want to incorporate the INTERNET, for this what I'm thinking is this:
Computers use redstone wire to connect to modem blocks
Modem blocks connect to each other with mossy cobblestone wall
When computers are connected to the internet they also have these commands
/comp domainBuy domainName ipAddress | Like real internet, I can buy a domain name and link it to an IP address. To make it simple, we'll make this permanent, undoable, and cost a flat rate of $500
/comp webserver textToDisplayOnWebServer | When I start a webserver, that means that people navigating to my ipAddress (or a domain name linked to my IP) will see it (CAN BE MULTIPLE WORDS)
/comp webserver filename.file (If I have one word and it ends with .file assume that its a file on my computer that I want to broadcast, not text I will enter)
/comp chatserver nameWithNoSpaces password | I can start a chat room that means that people who use the below command for chatting will see my chat server
/comp stopWeb | Stops any & all web servers running on my IP
/comp chat ipAddressOrDomain nickname | Connects to a chat server, and allows me to chat
The help menu for the plugin should be divided up into the following sections:
/comp help local (shows help for /comp file)
/comp help server (shows help for /comp webserver, /comp domainBuy, /comp chatserver, and /comp stopWeb)
/comp help internet (shows help for /comp chat)

When I step more then 2 blocks away from a computer the computer goes "off" and I can no longer use /comp commands
