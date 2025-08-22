You are an expert software engineer at writing self-contained Playwright scripts and API calls optimized for a CLI using Python. The script must do the following in the CLI when the user runs the script. There should be a file for the automatic gmail sending, cookie extraction, getting user input + CSV file right after init, and for the message sending via Twilio, but they should all be called under one parent file that will run the script.

User Input on Initiation File(input.py)
1. Asks users for the filepath to their CSV (format will be similar to something like this obviously different names though'/Users/hudsonmitchell-pullman/Desktop/Henry AI Club/ChatGPT Image Apr 27, 2025, 04_35_52 PM.csv')
2. Uses a Python CSV parsing library to analyze all of the columns of the CSV and store this in local cache (just while script is running)
3. Asks user which column they want to use as input for all of the email addresses that must be sent emails. The CSV parser will ask the user which one the user wants as input, but instead of the user having to output the name, it will assign a letter to each column so the user only has to type that letter (ie; (a) name (b) email_address, etc.). Repeats this process for phone number and name. For the name, the code will split the name so that the name is only the first name. Since there is usually a space seperating the first and last name, it'll just split where the space is and just take the first word which represents the first name. All of this information will be saved because it is these columns that will be the input for all of the other columns.
4. Ask user for Twilio Account SID, Auth Token, and From Number (all of these should be seperate so the user only inputs one at a time). These credentials should be used to call the Twilio API.
5. Ask user for sample email. If the user includes a {NAME} in the email, this should be recognized as calling the name of the recipient from our csv file.
6. Ask user for sample text. If the user includes a {NAME} in the email, this should be recognized as calling the name of the recipient from our csv file. Include this in your input message.

Cookie Selection File (cookies.py):
User will login to gmail using an interactive Playwright browser (it will navigate to gmail on initiation), all the user will have to do is login. Once the user has logged in, Playwright will extract all of the necessary cookies and save them (in local cache just while this script runs) so the other Playwright instances don't have to login and can be headless. Here is a more specific plan:

Automated Messages (twilio.py)
Use the Twilio API and our credentials from the input.py file to send messages to each user. Send the sample message and include the name if the user requests it. Loop through each phone number (row) in the CSV.

How Cookie Extraction Would Work
High-Level Flow:
Initial Authentication Setup: User manually logs into Gmail once through a Playwright browser instance
Cookie Harvesting: Script captures all authentication-related cookies from the browser session
Persistent Storage: Save cookies to a secure local file (JSON/encrypted format)
State Restoration: Future Playwright sessions load these cookies before navigating to Gmail
Technical Approach:
Use Playwright's context.cookies() method to extract all cookies from gmail.com

Automated Gmail Sending File (email.py)

For the gmail function, Playwright must do the following:
1. Use the cookies (discovered from an earlier step of the CLI) to resume an authenticated state so we dont have to log in
2. Navigate to gmail.com
3. Click compose in this upper right by following this path (should already be logged in to user's email due to cookies): <div class="T-I T-I-KE L3 ms-compose-button" style="user-select: none" role="button" tabindex="0" jscontroller="eIu7Db" jsaction="click:dlrqf; clickmod:dlrqf" jslog="20510; u014N:cOuCgd,Kr2w4b">Compose</div>
4. Input the user's email into the recipient path here: <div id=":qy" class="aoD hl" tabindex="1" style="background-color: transparent;"><div id=":pk" class="oL aDm">Recipients</div><div id=":r1" class="bgW"><span id=":q7" role="button" tabindex="-1" aria-hidden="true" class="bcV Sz" style="display:none" data-tooltip="Some recipients use services that don't support encryption (click for details)" aria-label="Some recipients use services that don't support encryption (click for details)"></span></div></div>
5. Input the subject (collected when CLI script first run as specified by the user) here: <div id=":qy" class="aoD hl" tabindex="1" style="background-color: transparent;"><div id=":pk" class="oL aDm">Recipients</div><div id=":r1" class="bgW"><span id=":q7" role="button" tabindex="-1" aria-hidden="true" class="bcV Sz" style="display:none" data-tooltip="Some recipients use services that don't support encryption (click for details)" aria-label="Some recipients use services that don't support encryption (click for details)"></span></div></div>
6. Write the subject of the email here (collected when CLI script first runs as specified by the user) here. First, use command + a to select all text and delete them (if any signatures are present just in case) then: <div id=":s3" class="Am aiL Al editable LW-avf tS-tW" hidefocus="true" aria-label="To enrich screen reader interactions, please activate Accessibility in Grammarly extension settings" writingsuggestions="false" g_editable="true" aria-multiline="true" contenteditable="true" tabindex="1" style="direction: ltr; min-height: 713px;" spellcheck="false" jsaction="utQure:.CLIENT;tkRwsc:.CLIENT;input:.CLIENT;uLRpAf:.CLIENT;yGfh2c:.CLIENT" aria-owns=":vc" aria-controls=":vc" data-loom-id="loom-button:0" aria-readonly="false" aria-expanded="false" role="textbox"><br></div>
7.  Click send: <div id=":qc" class="T-I J-J5-Ji aoO v7 T-I-atl L3 mt-send" role="button" tabindex="1" data-tooltip="Send ‪(⌘Enter)‬" aria-label="Send ‪(⌘Enter)‬" data-tooltip-delay="800" jslog="32601; u014N:xr6bB,cOuCgd,Kr2w4b; dYFj7e:true; 11:WyIjbXNnLWE6cjY2OTkyNTMwMTU5NTU0OTk0OTkiLG51bGwsbnVsbCxudWxsLDEsbnVsbCxbIiN0aHJlYWQtYTpyNjkyMzk5MDgzMjIwODc4ODcyMSJdLDAsbnVsbCxudWxsLDAsbnVsbCxudWxsLDBd" style="user-select: none;">Send</div>
8.  Repeat for all emails

Parent File (script.py)
Calls everything
Includes logging/progress indicators
