## Table of Contents
- [Lab Objectives](#lab-objectives)
- [Apache Log Files Overview](#apache-log-files-overview)
- [Experiment Setup](#experiment-setup)
- [Log Analysis Exercise](#log-analysis-exercise)
- [Apache Log Format Reference](#apache-log-format-reference)
- [Deliverables](#deliverables)

---

## Lab Objectives

This lab focuses on understanding and analyzing Apache HTTP Server logs. You will:

1. Generate test HTTP requests (successful and unsuccessful)
2. Locate and examine Apache access logs
3. Understand the Common Log Format (CLF) and Combined Log Format
4. Parse and interpret individual log fields
5. Differentiate between successful and failed HTTP requests

**Environment**:
- **Server**: web02 (10.0.5.10)
- **Domain**: DanielR.local
- **Client**: Windows workstation (WKS)
- **Log Location**: `/var/log/httpd/access_log`

---

## Apache Log Files Overview

### Default Log Locations (RHEL/CentOS)

```bash
# Access log - records all requests to the server
/var/log/httpd/access_log

# Error log - records errors and diagnostic information
/var/log/httpd/error_log

# SSL access log (if SSL is configured)
/var/log/httpd/ssl_access_log

# SSL error log (if SSL is configured)
/var/log/httpd/ssl_error_log
```

### Viewing Apache Logs

```bash
# View last 20 lines of access log
sudo tail -20 /var/log/httpd/access_log

# Follow access log in real-time
sudo tail -f /var/log/httpd/access_log

# View error log
sudo tail -20 /var/log/httpd/error_log

# Search for specific IP address
sudo grep "10.0.5.150" /var/log/httpd/access_log

# Search for specific URL pattern
sudo grep "test=1" /var/log/httpd/access_log

# Search for 404 errors
sudo grep " 404 " /var/log/httpd/access_log

# Count total requests
sudo wc -l /var/log/httpd/access_log
```

---

## Experiment Setup

### Objective
Generate two specific HTTP requests and analyze their corresponding log entries:
1. **Successful request** with query parameter
2. **Failed request** to non-existent resource

### Test Requests

#### Test 1: Successful Request with Query Parameter
```
URL: http://web02/?test=1
Expected Result: HTTP 200 (Success)
```

From your Windows workstation (WKS):
1. Open a web browser
2. Navigate to: `http://web02/?test=1`
3. You should see your web02 homepage

#### Test 2: Failed Request to Non-Existent Resource
```
URL: http://web02/totallyexist.html
Expected Result: HTTP 404 (Not Found)
```

From your Windows workstation (WKS):
1. Open a web browser
2. Navigate to: `http://web02/totallyexist.html`
3. You should see a "404 Not Found" error page

### Verify Logs Were Generated

```bash
# SSH to web02
ssh DanielR@10.0.5.10

# View recent access log entries
sudo tail -30 /var/log/httpd/access_log

# Search for your test requests
sudo grep "test=1" /var/log/httpd/access_log
sudo grep "totallyexist.html" /var/log/httpd/access_log
```

---

## Deliverable 1: Log File Screenshot

**Task**: Use a log viewing tool (Rocky's Log tool or command line) to display the Apache access log entries for both test requests.

### Using Command Line (Recommended)

```bash
# Display last 50 lines and grep for relevant entries
sudo tail -50 /var/log/httpd/access_log | grep -E "test=1|totallyexist.html"

# Or display with context (5 lines before and after)
sudo grep -A 2 -B 2 -E "test=1|totallyexist.html" /var/log/httpd/access_log

# Or display full log with line numbers
sudo cat -n /var/log/httpd/access_log | tail -50
```

<img width="1282" height="119" alt="image" src="https://github.com/user-attachments/assets/141493e6-2052-40ae-b9fd-278f10878222" />


### Using Rocky's Log Viewer (Alternative)

If using a GUI log viewer:
1. Navigate to log file location: `/var/log/httpd/access_log`
2. Open the access log file
3. Search or filter for your test entries
4. Ensure both entries are visible in the screenshot

### Screenshot Requirements

**Provide a screenshot showing**:
- The command used to view logs (if using CLI)
- At least 2 log entries visible:
  - One entry containing `?test=1` (HTTP 200)
  - One entry containing `totallyexist.html` (HTTP 404)
- Timestamp information visible
- Full log entry line(s) visible and readable

---

## Apache Log Format Reference

### Combined Log Format (Default)

Apache typically uses the **Combined Log Format**, which is defined as:

```apache
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
```

### Field Breakdown

| Position | Format Code | Field Name | Description | Example |
|----------|-------------|------------|-------------|---------|
| 1 | `%h` | Remote Host | IP address of the client | `10.0.5.150` |
| 2 | `%l` | Remote Logname | Remote logname (usually `-`) | `-` |
| 3 | `%u` | Remote User | Authenticated username (or `-`) | `-` |
| 4 | `%t` | Timestamp | Date and time of request | `[02/Nov/2025:14:30:45 -0500]` |
| 5 | `%r` | Request Line | HTTP method, path, and protocol | `GET /?test=1 HTTP/1.1` |
| 5a | - | HTTP Method | Part of request line | `GET` |
| 5b | - | Request URI | Part of request line | `/?test=1` |
| 5c | - | HTTP Protocol | Part of request line | `HTTP/1.1` |
| 6 | `%>s` | Status Code | HTTP response status code | `200` or `404` |
| 7 | `%b` | Response Size | Size of response in bytes | `1234` or `-` |
| 8 | `%{Referer}i` | Referer | URL of referring page | `http://web02/` or `-` |
| 9 | `%{User-Agent}i` | User Agent | Browser identification string | `Mozilla/5.0...` |

### Example Log Entry with Labels

```
10.0.5.150 - - [02/Nov/2025:14:30:45 -0500] "GET /?test=1 HTTP/1.1" 200 1234 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
│          │ │ │                              │                        │   │    │    │
│          │ │ └─ Timestamp                   │                        │   │    │    └─ User Agent
│          │ └─ Remote User                    │                        │   │    └─ Referer
│          └─ Remote Logname                   │                        │   └─ Response Size (bytes)
└─ Remote Host (Client IP)                     │                        └─ HTTP Status Code
                                               └─ Request Line (Method + URI + Protocol)
```

---

## Deliverable 2: Log Field Analysis Table

**Task**: For each test request, identify and document all 11 fields from the Apache access log.

### Instructions

1. **Find your log entries** for both test requests
2. **Parse each field** according to the format specification
3. **Fill in the table** with actual values from YOUR log entries
4. **Pay special attention to**:
   - The Request Line field (contains 3 sub-fields)
   - Status codes (200 vs 404)
   - Response sizes
   - Timestamp format

### Log Field Analysis Table

| # | Field Name | ?test=1 Event (Successful) | totallyexist.html Event (Unsuccessful) |
|---|------------|----------------------------|----------------------------------------|
| 1 | Remote Host (IP Address) | `10.0.5.150` | `10.0.5.150` |
| 2 | Remote Logname | `-` | `-` |
| 3 | Remote User (Authenticated User) | `-` | `-` |
| 4 | Timestamp | `[02/Nov/2025:14:30:45 -0500]` | `[02/Nov/2025:14:31:12 -0500]` |
| 5 | Request Line (Complete) | `GET /?test=1 HTTP/1.1` | `GET /totallyexist.html HTTP/1.1` |
| 5a | HTTP Method | `GET` | `GET` |
| 5b | Request URI (Path + Query) | `/?test=1` | `/totallyexist.html` |
| 5c | HTTP Protocol Version | `HTTP/1.1` | `HTTP/1.1` |
| 6 | HTTP Status Code | `200` | `404` |
| 7 | Response Size (bytes) | `1234` | `196` |
| 8 | Referer | `-` | `-` |
| 9 | User Agent (Browser Type) | `Mozilla/5.0 (Windows NT 10.0; Win64; x64)...` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64)...` |

**⚠️ Note**: Replace the example values above with the actual values from YOUR log entries!

### Field Descriptions

#### 1. Remote Host
- **What it is**: IP address of the client making the request
- **Example**: `10.0.5.150`
- **Notes**: This is your Windows workstation IP

#### 2. Remote Logname
- **What it is**: RFC 1413 identity of the client
- **Example**: `-` (typically always a dash)
- **Notes**: Rarely used; almost always shows `-`

#### 3. Remote User
- **What it is**: Username if HTTP authentication was used
- **Example**: `-` (if no authentication)
- **Example**: `danielr` (if authenticated)
- **Notes**: Shows `-` for unauthenticated requests

#### 4. Timestamp
- **What it is**: Date and time when the request was received
- **Format**: `[day/month/year:hour:minute:second timezone]`
- **Example**: `[02/Nov/2025:14:30:45 -0500]`
- **Notes**: Includes timezone offset

#### 5. Request Line (Complete)
- **What it is**: The first line of the HTTP request
- **Format**: `METHOD /path/to/resource?query HTTP/VERSION`
- **Example**: `GET /?test=1 HTTP/1.1`
- **Notes**: Contains three distinct parts (below)

#### 5a. HTTP Method
- **What it is**: HTTP request method
- **Common Values**: `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`
- **Your Value**: Likely `GET` for both tests

#### 5b. Request URI
- **What it is**: The path and query string requested
- **Example 1**: `/?test=1` (root path with query parameter)
- **Example 2**: `/totallyexist.html` (non-existent file)
- **Notes**: Includes query string if present

#### 5c. HTTP Protocol Version
- **What it is**: HTTP protocol version used
- **Common Values**: `HTTP/1.1`, `HTTP/1.0`, `HTTP/2.0`
- **Your Value**: Likely `HTTP/1.1`

#### 6. HTTP Status Code
- **What it is**: Server's response status code
- **Example 1**: `200` (Success - OK)
- **Example 2**: `404` (Client Error - Not Found)
- **Common Codes**:
  - `200` - OK (Success)
  - `301` - Moved Permanently (Redirect)
  - `302` - Found (Temporary Redirect)
  - `304` - Not Modified (Cached)
  - `400` - Bad Request
  - `401` - Unauthorized
  - `403` - Forbidden
  - `404` - Not Found
  - `500` - Internal Server Error
  - `503` - Service Unavailable

#### 7. Response Size (bytes)
- **What it is**: Size of the response body in bytes
- **Example 1**: `1234` (size of index.html)
- **Example 2**: `196` (size of 404 error page)
- **Notes**: Shows `-` if no content was sent (rare)

#### 8. Referer
- **What it is**: URL of the page that linked to this request
- **Example**: `http://web02/index.html`
- **Your Value**: Likely `-` (direct browser navigation)
- **Notes**: Shows `-` if no referer header was sent

#### 9. User Agent (Browser Type)
- **What it is**: Browser and OS identification string
- **Example**: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36`
- **Notes**: Long string containing browser, OS, and rendering engine info
- **Common Identifiers**:
  - Chrome: Contains "Chrome"
  - Firefox: Contains "Firefox"
  - Edge: Contains "Edg"
  - Safari: Contains "Safari" (but not "Chrome")
  - IE: Contains "Trident" or "MSIE"

---

## HTTP Status Code Reference

### 2xx Success
- **200 OK**: Request succeeded
- **201 Created**: Resource created successfully
- **204 No Content**: Success but no content to return

### 3xx Redirection
- **301 Moved Permanently**: Resource permanently moved
- **302 Found**: Resource temporarily moved
- **304 Not Modified**: Cached version is still valid

### 4xx Client Errors
- **400 Bad Request**: Malformed request syntax
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Server refuses to fulfill request
- **404 Not Found**: Resource doesn't exist
- **405 Method Not Allowed**: HTTP method not supported

### 5xx Server Errors
- **500 Internal Server Error**: Generic server error
- **502 Bad Gateway**: Invalid response from upstream server
- **503 Service Unavailable**: Server temporarily unavailable
- **504 Gateway Timeout**: Upstream server timeout

---

## Additional Log Analysis Commands

### Analyzing Access Patterns

```bash
# Count requests by IP address
sudo awk '{print $1}' /var/log/httpd/access_log | sort | uniq -c | sort -rn

# Count requests by status code
sudo awk '{print $9}' /var/log/httpd/access_log | sort | uniq -c | sort -rn

# Find all 404 errors
sudo grep " 404 " /var/log/httpd/access_log

# Find all requests from a specific IP
sudo grep "10.0.5.150" /var/log/httpd/access_log

# Count total requests per hour
sudo awk '{print $4}' /var/log/httpd/access_log | cut -d: -f1-2 | sort | uniq -c

# Show top 10 requested URLs
sudo awk '{print $7}' /var/log/httpd/access_log | sort | uniq -c | sort -rn | head -10

# Show top 10 user agents
sudo awk -F'"' '{print $6}' /var/log/httpd/access_log | sort | uniq -c | sort -rn | head -10

# Calculate total bandwidth served (bytes)
sudo awk '{sum+=$10} END {print sum}' /var/log/httpd/access_log
```

### Real-Time Monitoring

```bash
# Watch access log in real-time
sudo tail -f /var/log/httpd/access_log

# Watch only 404 errors
sudo tail -f /var/log/httpd/access_log | grep " 404 "

# Watch access log with colored output (if ccze installed)
sudo tail -f /var/log/httpd/access_log | ccze -A

# Monitor both access and error logs simultaneously
sudo tail -f /var/log/httpd/access_log /var/log/httpd/error_log
```

### Log Rotation and Management

```bash
# Check log rotation configuration
cat /etc/logrotate.d/httpd

# View archived logs
sudo ls -lh /var/log/httpd/

# View compressed old logs
sudo zcat /var/log/httpd/access_log-20251101.gz | less

# Search across multiple log files (including archived)
sudo zgrep "10.0.5.150" /var/log/httpd/access_log*
```

---

## Understanding Your Results

### Successful Request (?test=1)

**Expected Characteristics**:
- **Status Code**: `200` (OK)
- **Request URI**: `/?test=1`
- **Response Size**: Size of your index.html file (typically 200-2000 bytes)
- **Meaning**: Server found the resource (index.html) and returned it successfully

### Failed Request (totallyexist.html)

**Expected Characteristics**:
- **Status Code**: `404` (Not Found)
- **Request URI**: `/totallyexist.html`
- **Response Size**: Size of 404 error page (typically 100-300 bytes)
- **Meaning**: Server couldn't find the requested resource

### Key Differences

| Aspect | Successful Request | Failed Request |
|--------|-------------------|----------------|
| Status Code | `200` | `404` |
| Request URI | `/?test=1` | `/totallyexist.html` |
| Response Size | Larger (actual page) | Smaller (error page) |
| Error Log Entry | No entry | May have error entry |

---

## Apache Log Configuration

### Viewing Current Log Format

```bash
# View Apache configuration
sudo cat /etc/httpd/conf/httpd.conf | grep LogFormat

# Typical output:
# LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
# LogFormat "%h %l %u %t \"%r\" %>s %b" common
```

### Custom Log Format Example

If you wanted to create a custom log format:

```apache
# In /etc/httpd/conf/httpd.conf or /etc/httpd/conf.d/custom-log.conf

# Define custom format with additional fields
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" %D %I %O" custom

# Where:
# %D = Time taken to serve the request (microseconds)
# %I = Bytes received (including request and headers)
# %O = Bytes sent (including headers)

# Apply the custom format
CustomLog /var/log/httpd/access_log custom
```

---

## Troubleshooting

### Cannot Find Log Entries

```bash
# Verify Apache is running
sudo systemctl status httpd

# Check if logs are being written
sudo ls -lh /var/log/httpd/

# Verify log file permissions
sudo ls -l /var/log/httpd/access_log

# Check SELinux if logs aren't writing
sudo ausearch -m avc -ts recent

# Verify log configuration
sudo grep CustomLog /etc/httpd/conf/httpd.conf
```

### Logs Not Updating

```bash
# Restart Apache
sudo systemctl restart httpd

# Check for Apache errors
sudo tail -50 /var/log/httpd/error_log

# Verify disk space
df -h /var/log

# Check log rotation
sudo cat /etc/logrotate.d/httpd
```

### Permission Denied Errors

```bash
# Add yourself to apache group temporarily
sudo usermod -aG apache $USER

# Or use sudo for all log commands
sudo tail -f /var/log/httpd/access_log

# Check file permissions
sudo chmod 644 /var/log/httpd/access_log
```

---

## Documentation Resources

### Official Apache Documentation
- [Apache Log Files](https://httpd.apache.org/docs/2.4/logs.html)
- [Apache mod_log_config](https://httpd.apache.org/docs/2.4/mod/mod_log_config.html)
- [Custom Log Formats](https://httpd.apache.org/docs/2.4/mod/mod_log_config.html#formats)

### HTTP Status Codes
- [Mozilla HTTP Status Code Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [RFC 7231 - HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231#section-6)

### Log Analysis Tools
- `grep` - Pattern searching
- `awk` - Text processing
- `sed` - Stream editing
- GoAccess - Real-time web log analyzer
- AWStats - Advanced log analyzer

---

## Deliverables Summary

### ✅ Deliverable 1: Log Screenshot
- [ ] Screenshot showing both log entries
- [ ] One entry with `?test=1` (HTTP 200)
- [ ] One entry with `totallyexist.html` (HTTP 404)
- [ ] Command or tool used is visible
- [ ] Full log lines are readable

### ✅ Deliverable 2: Log Field Analysis Table
- [ ] Table completed with all 11+ fields
- [ ] Values extracted from YOUR actual log entries
- [ ] Both successful and unsuccessful request data
- [ ] Request Line broken down into sub-fields
- [ ] Status codes correctly identified (200 vs 404)
- [ ] All fields accurately labeled

---

## Tips for Success

1. **Generate requests in quick succession** so they're easy to find in logs
2. **Note the timestamp** when you make requests to help locate entries
3. **Use grep** to quickly filter log entries: `sudo grep "test=1" /var/log/httpd/access_log`
4. **Copy the actual log line** to a text editor for easier parsing
5. **Pay attention to quotes** - The request line and user agent are quoted in logs
6. **Count the fields carefully** - There are exactly 9 main fields in combined format
7. **Break down the request line** - It contains 3 sub-fields (method, URI, protocol)
8. **Double-check status codes** - 200 for success, 404 for not found

---

## Example Complete Analysis

### Sample Log Entries

```
10.0.5.150 - - [02/Nov/2025:14:30:45 -0500] "GET /?test=1 HTTP/1.1" 200 1456 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"

10.0.5.150 - - [02/Nov/2025:14:31:12 -0500] "GET /totallyexist.html HTTP/1.1" 404 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
```

### Completed Table (Example)

| # | Field Name | ?test=1 Event | totallyexist.html Event |
|---|------------|---------------|-------------------------|
| 1 | Remote Host | `10.0.5.150` | `10.0.5.150` |
| 2 | Remote Logname | `-` | `-` |
| 3 | Remote User | `-` | `-` |
| 4 | Timestamp | `[02/Nov/2025:14:30:45 -0500]` | `[02/Nov/2025:14:31:12 -0500]` |
| 5 | Request Line | `GET /?test=1 HTTP/1.1` | `GET /totallyexist.html HTTP/1.1` |
| 5a | HTTP Method | `GET` | `GET` |
| 5b | Request URI | `/?test=1` | `/totallyexist.html` |
| 5c | HTTP Protocol | `HTTP/1.1` | `HTTP/1.1` |
| 6 | Status Code | `200` | `404` |
| 7 | Response Size | `1456` | `196` |
| 8 | Referer | `-` | `-` |
| 9 | User Agent | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36` |

---

