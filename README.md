# Week 2 – Reconnaissance and Network Scanning

## Project
Local Network Enumeration Lab

## Objective
To observe a local HTTP service and check its port status.

## Requirements
- Python
- Windows Command Prompt
- Windows PowerShell
- curl

## Target
127.0.0.1:8000

## Commands Used

Start the server:
py -m http.server 8000 --bind 127.0.0.1

Check HTTP response:
curl.exe -I http://127.0.0.1:8000/

Check listening port:
Get-NetTCPConnection -LocalPort 8000 -State Listen

Stop the server:
Ctrl + C

## Results
- Server running: HTTP 200 OK.
- Port 8000: Listening on 127.0.0.1.
- Server stopped: Connection failed.

## Limitations
All testing was performed on localhost only. No external systems were tested.