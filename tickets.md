# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: "curl: (6) Could not resolve host: shop.clippy.test"
- My hypothesis: "Host unavailable"
- Command that proved it, and what it showed: "'getent hosts shop.clippy.test' - displays nothing"
- Cause: "Host name and IP is missing in /etc/hosts to resolve" 
- Fix: "Add '127.0.0.1 shop.clippy.test' host details save and close"

## blog.clippy.test

- Symptom: "gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)"
- My hypothesis: "Port maybe unavailable or application served on different port"
- Command that proved it, and what it showed: "'sudo ss -ltnp' shows the Local Address:Port that the machine listens to."
- Cause: "Tried to reach the Host through Port 9112, but the application was served on 9102"
- Fix: "Check the /etc/clippy-lab/routes.conf file for blog.clippy.test and changed the port to 9102"

## reports.clippy.test

- Symptom: "gateway: upstream 127.0.0.1:9103 did not answer within 2.0s"
- My hypothesis: "The gateway might have closed before the application ran and sent a response, so timedout"
- Command that proved it, and what it showed: "'time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080' it showed that without the page, it took 0m2.013s to timeout 504 and 'time curl -s http://127.0.0.1:9103' returns 'reports: hello from the reports service' after 0m4.020s" 
- Cause: "'timeout = 2' for reports.clippy.test, lower than how long the application runs and prints response"
- Fix (now), and the better long-term fix: "Changed timeout to 6 seconds, but I believe the better lon-term fix is to remove the timeout unless necessary"

## admin.clippy.test

- Symptom: "gateway: could not reach upstream 127.0.0.2:9104 ([Errno 111] Connection refused)"
- My hypothesis: "Port maybe unavailable or application served on different port"
- Command that proved it, and what it showed: "'sudo ss -ltnp | grep 91' shows that the machine is listening to local address '127.0.0.2:9104'"
- Cause: "Tried to reach the Host through IP 127.0.0.2, but the application was served on IP 127.0.0.1"
- Fix, and why not 0.0.0.0: "Check the /etc/clippy-lab/routes.conf file for admin.clippy.test and changed the IP to 127.0.0.1, and why not 0.0.0.0 is because we don't admin functions to be accessable to other servers that try to run the app."
