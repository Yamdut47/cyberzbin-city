# CyberZBin City 🌃

**Turn your server log into a neon 3D city and watch who attacked it.**

CyberZBin City reads a website's access log and rebuilds the site as a city at night. Every page is a tower, every visitor is a light, and every attacker is a red drone. Press play and the attacks replay like a film. Below the city, you get a plain list of what to fix first.

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/0d7d635a-7194-4f93-b00d-9fc35f227274" />


## What it does

- **Replays attacks in 3D:** follow each request from the attacker to the page it hit
- **Recognises 8 kinds of suspicious activity:** SQL injection, script injection, path traversal, command injection, secret file hunting, admin panel hunting, password guessing and scanning
- **Shows what to fix first:** each finding comes with a practical fix
- **Lists the attackers:** copy their addresses as an nginx block list
- **Goes live:** reads a growing log file every second, so new requests appear as they happen (Chrome or Edge on a computer)
- **Laptop mode:** see which programs on your Windows laptop are online and which ports are open
- **Film mode:** hide the panels for a clean screen recording

## Try it

1. Download this repository.
2. Open `siege.html` in a modern browser. You need internet access, because the 3D library and fonts load from public CDNs.
3. The sample log starts by itself.

### Use your own website log

Choose a file under **Watch your own website**. Nginx and Apache logs in the common or combined format work, including `.gz` files.

| Where your site runs | Where the log is |
|---|---|
| cPanel | Metrics, then Raw Access |
| Nginx | `/var/log/nginx/access.log` |
| Apache | `/var/log/apache2/access.log` |

### Use your Windows laptop

1. Copy the PowerShell command from the page. You can read all of it before you run it.
2. Run it. It saves `laptop-city.txt` to your Desktop and changes no settings.
3. Choose that file on the page.

### Go live

Press **Go live** and choose a log that is still being written.

- **XAMPP or a local server:** choose its `access.log`
- **A server you reach by SSH:** the page has a command that copies new lines to `live.log` on your Desktop
- **Your Windows laptop:** the page has a PowerShell command that refreshes `laptop-live.txt` every 2 seconds

Close that window or press Ctrl+C to stop.

## Reading the city

| You see | It means |
|---|---|
| Tall tower | A page with many visits |
| Yellow light | A normal visitor |
| Red beam | An attack |
| Cyan ring | The server refused it |
| Burning tower | The server answered an attack, so check that page |
| Red ghost frame | A page attackers looked for that does not exist |

## Privacy

Your log is read inside your browser and is never uploaded. Logs contain IP addresses, so do not commit them to a public repository.

## Limits

- It shows attacks, it does not block them. It is not a firewall or an antivirus, and live mode only works while the page is open.
- It looks for common patterns, so it can miss clever attacks and flag harmless requests.
- A burning tower means "check this", not "you were hacked".
- Only load logs from systems you run or have permission to review.

## Also in this repository

**CyberZBin community preview** (`index.html`): six beginner missions where you attack a simulated system and then defend it, plus security news and a sample community feed.

## Built with

HTML, CSS, JavaScript and [three.js](https://threejs.org). There is no build step and no server.

## About

CyberZBin is an independent cybersecurity initiative from Nepal.
Instagram: [@cyberzbin](https://www.instagram.com/cyberzbin)
