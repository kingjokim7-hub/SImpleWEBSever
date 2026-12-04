# SImpleWEBSever
# EX01 Developing a Simple Webserver
## Date:
03/12/2026
## AIM:
To develop a simple webserver to serve html pages and display the Device Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
from http.server import HTTPServer, BaseHTTPRequestHandler

# HTML content displaying Laptop Device Specifications
content = """
<!DOCTYPE html>
<html>
<head>
    <title>Laptop Device Specifications</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        table { border-collapse: collapse; width: 60%; }
        th, td { border: 1px solid #dddddd; text-align: left; padding: 10px; }
        th { background-color: #f2f2f2; }
    </style>
</head>
<body>
    <h2>Device Specifications</h2>
    <table>
        <tr>
            <th>Component</th>
            <th>Specification</th>
        </tr>
        <tr>
            <td>Device Name</td>
            <td>LAPTOP-DEV01</td>
        </tr>
        <tr>
            <td>Processor</td>
            <td>12th Gen Intel(R) Core(TM) i5-1235U @ 1.30 GHz</td>
        </tr>
        <tr>
            <td>Installed RAM</td>
            <td>16.0 GB (15.7 GB usable)</td>
        </tr>
        <tr>
            <td>System Type</td>
            <td>64-bit operating system, x64-based processor</td>
        </tr>
        <tr>
            <td>Operating System</td>
            <td>Windows 11 Home Single Language</td>
        </tr>
    </table>
</body>
</html>
"""

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)
print("My webserver is running on http://127.0.0.1:8000 ...")
httpd.serve_forever()

## OUTPUT:
My webserver is running on http://127.0.0.1:8000 ...
Request received
127.0.0.1 - - [04/Dec/2026 20:10:00] "GET / HTTP/1.1" 200 -

## RESULT:
The program for implementing simple webserver is executed successfully.
