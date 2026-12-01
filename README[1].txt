LaRay Quantity Takeoff Prototype

Files
- index.html: the website
- server.py: local Python server and takeoff API
- requirements.txt: required Python packages

Run on Windows
1. Extract this ZIP to a folder.
2. Open PowerShell in that folder.
3. Install the required packages:
   python -m pip install -r requirements.txt
4. Enter your authorized API key without displaying it:
   $secureKey = Read-Host "Enter your authorized RCD API key" -AsSecureString
   $env:RCD_LLM_API_KEY = [System.Net.NetworkCredential]::new("", $secureKey).Password
   Remove-Variable secureKey
5. Start the website:
   python .\server.py
6. Open http://127.0.0.1:8765/ in your browser.

In the takeoff table, flag rows for later review, filter to flagged rows, edit their values, and export the flag status with the reviewed CSV.

Keep the PowerShell window running while using the website. The API key is not included in this package. The takeoff prototype sends selectable PDF text to the configured model endpoint; uploaded PDFs are processed in memory by the local server.

Render deployment
Before deploying, ask Clemson RCD whether a Render service can access the campus-only RCD LLM endpoint. Render does not automatically connect to Clemson's network or VPN.

For a single Render Web Service serving both the page and API, put index.html, server.py, and requirements.txt together in the repository root. In Render, create a Web Service from that repository and set:
- Build command: pip install -r requirements.txt
- Start command: python server.py
- Environment variable HOST: 0.0.0.0
- Secret environment variable RCD_LLM_API_KEY: enter your authorized key in the Render dashboard

Render supplies PORT automatically. Do not commit the API key. This prototype's takeoff endpoint is public unless access controls are added.
