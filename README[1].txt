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
