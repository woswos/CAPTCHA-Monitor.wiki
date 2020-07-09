The **Cloudflare CAPTCHA Monitoring** project aims to track how often Cloudflare fronted webpages return CAPTCHAs to Tor clients. The project aims to achieve this by fetching webpages via both Tor and other mainstream web browsers and comparing the results. The tests are repeated periodically to find the patterns over time. Collected metadata, metrics, and results are analyzed and displayed on a dashboard to understand how Cloudflare manipulates internet traffic and affects people's access to the internet.

## Code
The codebase consists of three separate repository which are dedicated to the three different components of the project. 
- The code for the core of the project that does measurements is located in [this GitLab repository](https://gitlab.torproject.org/woswos/CAPTCHA-Monitor).
- The code for API and dashboard for visualizing the results is located [this GitLab repository](https://gitlab.torproject.org/woswos/CAPTCHA-Monitor-Dashboard).
- The code for the websites fronted by Cloudflare is located [this GitLab repository](https://gitlab.torproject.org/woswos/CAPTCHA-Monitor-Web).

## Documentation
You also find the documentation in [this Read the Docs page](https://captcha-monitor.readthedocs.io).

## Dataset
The data collected so far can be found in [this dashboard](http://dashboard.captcha.wtf/). The data can be downloaded through the API.

## Detailed description
By design, Cloudflare is developed to alter the traffic between the web servers and internet users. Cloudflare modifies the internet traffic to protect the Cloudflare fronted web servers from various attacks from users with malicious intentions. Even though this seems like a practice with good faith on the surface to protect servers, it harms millions of users more than doing good. Cloudflare makes decisions to block or not to block users based on multiple factors such as visitor's IP address, resources requested, request payload and frequency, and customer-defined firewall rules [Source](https://web.archive.org/web/20200328165212/https://support.cloudflare.com/hc/en-us/articles/205177068-How-does-Cloudflare-work). They don't share the specifics of their decision-making mechanism since it keeps changing over time, and it is not open-source. However, this doesn't stop us from experimenting with the algorithm and understanding how it decides to block/not block users.

Cloudflare mentions that ​IP address​ based rules have the highest hierarchy, and it is followed by Firewall Rules​, ​Zone(URL) Lockdown,​ ​User Agent Blocking​, and ​Web Application Firewall [Source](https://web.archive.org/web/20200328143759/https://support.cloudflare.com/hc/en-us/articles/115002059131-Understanding-your-site-protection-options). Thus, Cloudflare clearly states in their documentation that they do consider the user's ​IP addresses​ and their web browser's ​User Agent​ while deciding to block a user. Unfortunately, Cloudflare algorithms trigger all red flags when these two parameters (IP address and user agent) are matching to a typical Tor user. This is an easy thing to do for Cloudflare because Tor Browser uses the one fingerprint for all philosophy, and the list of Tor exit nodes is publicly available. The Cloudflare CTO himself, explains that they fetch the list of Tor exit nodes and assign a reputation to the nodes in trac ​ticket:18361#comment:23​ to block certain users.

Currently, there are a few research projects (like ​[Khattak et al.](https://www.freehaven.net/anonbib/%23differential-ndss2016)​ and [​Singh et al.](https://www.freehaven.net/anonbib/%23exit-blocking2017)​) on the Tor user blocking practices, but there is no public tool and/or database collecting data regularly on Cloudflare's Tor user blocking practices, to the best of my knowledge. Thus, this project aims to develop tools to monitor this issue and create a database for public usage. Eventually, once there is enough data accumulated, this tool is aimed to function as a data source for the [Tor Metrics](https://metrics.torproject.org/) project. It was also observed that a lot of users struggle with reliably reproducing the Cloudflare behavior to report in their tickets since there are too many variables involving the process. Thus, this project can be used as a standardized toolset to reproduce Cloudflare's behavior since many of the variables are controlled within the project. The collected data might serve as a reference point to the measurements done by the individual users.

### Expected long-term impact
* Creating an up to date and reliable data source for further research on the topic
* Integrating the collected data to ​[Tor Metrics](https://metrics.torproject.org/)
* Reducing and relaxing the Cloudflare's CAPTCHA policies
* Helping Tor users browse the internet without sacrificing privacy and getting discriminated

## Approach
1. Having Cloudflare fronted websites ([captcha.wtf](https://captcha.wtf/) and [exit11.online](https://exit11.online/)) to simulate various configurations that can be done by the Cloudflare users
1. Periodically fetching these websites via Tor and other mainstream web browsers that are not using Tor
1. Recording if a CAPTCHA is returned during the website fetches and other additional predefined [metrics](#metrics)
1. Visualizing the results in a dashboard ([dashboard.captcha.wtf](http://dashboard.captcha.wtf/)) and analyzing the collected data
1. Tracking and making the dataset & the results publicly available

Here is a diagram that explains the approach in detail:
![CAPTCHA_Monitoring_Project_Diagram](uploads/ef25947cf997b50c79e16ec11b248415/CAPTCHA_Monitoring_Project_Diagram.png)

### Metrics to track
Here are some of the questions that the project will try to answer by tracking related metrics to these questions. Some of these questions are trying to find answers to the questions asked and issues reported by the community.
1. Does Cloudflare treat IPv4 and IPv6 addresses differently? \[ticket:33010#comment:2\]
1. How does the HTTP request headers affect Cloudflare's decision-making mechanism? \[ticket:33010#comment:4\] 
    1. Is there a difference between using the actual Tor Browser itself and tor-browser-selenium​ in terms of the HTTP headers? 
    1. How does Cloudflare react differently if the browser doesn't support alt-svc headers? \[ticket:32915\]
1. How do different browsers with different User Agents get affected? \[ticket:33010#comment:2\], \[ticket:32924\], \[ticket:31404\] 
    1. Is there a difference between using a web browser or fetching web pages via cURL or other HTTP libraries? 
    1. What about different versions of the Tor Browser? Does Cloudflare behave differently to different versions of the same browser? 
    1. How does Cloudflare react to browsers with and without JavaScript enabled? \[ticket:31404\]
1. What kind of per browser session tracking and blocking is actually happening? \[ticket:18361\]
1. How does having pre-existing cookies for other websites affect Cloudflare's behavior? \[ticket:18361#comment:7\], \[ticket:23840#comment:26\]
1. How do different [security levels of Cloudflare](https://web.archive.org/web/20200328183738/https://support.cloudflare.com/hc/en-us/articles/200170056-Understanding-the-Cloudflare-Security-Level) affect the blocking mechanism? \[ticket:33010#comment:5\] 
    1. Do some of the Cloudflare security levels block users immediately without presenting a CAPTCHA challenge at all?
1. How does the time of the day affect the Cloudflare's blocking mechanism? Does it matter the day of the week or the time of the day? \[ticket:33010#comment:15\]
1. How often does Cloudflare's blocking mechanism change/update itself?
1. How do specific exit nodes get affected by Cloudflare's blocking practices? 
    1. Does the size/age/location of the exit node play a role? \[ticket:33010#comment:15\] 
    1. Is it always the same Tor exit nodes that get blocked?
1. How well does Cloudflare keep track of the new or old Tor exit nodes? 
    1. How frequently Cloudflare updates its Tor exit node list?
1. What fraction of the Tor exit nodes get affected by Cloudflare's blocking practices? \[ticket:33010\], \[ticket:23840#comment:22\]
1. What is the chance of a Tor client getting affected by Cloudflare's blocking practices when choosing a Tor exit node? \[ticket:33010\]
1. Is there a difference between websites that load resources from third-party resources and websites that contain all resources on the origin server? \[ticket:33010#comment:6\] 
    1. How do users of websites get affected if the main website is not fronted by Cloudflare, but some of the resources are fetched from a Cloudflare fronted web server? \[ticket:33010#comment:6\], \[ticket:15450\]
1. Is there a difference if the origin server has an SSL certificate or not? 
    1. Does the blocking change if the SSL certificate is issued by Cloudflare or by another entity?
1. If browsers that should not face CAPTCHA face CAPTCHA, why does this happen?
1. How do the observed patterns in the results change over time? \[ticket:33010\]
1. Is whether you get a CAPTCHA much more probabilistic and transient? \[ticket:33010\]

## Related tickets
The original ticket initiated this project can be found here: #33010
* #18361 - Issues with corporate censorship and mass surveillance
* #23840 - Google's reCAPTCHA fails 100%
* #24351 - Block Global Active Adversary Cloudflare; [The Great Cloudwall](/legacy/trac/-/wikis/doc/doc/TheGreatCloudwall)
* #31404 - Unsolvable reCAPTCHAs
* #32915 - Cloudflare alt-svc failures cause spurious "DNS resolution error" in Tor Browser

## Roadmap
Please consider taking a look at the CAPTCHA Monitor Project's [Kanban board](https://gitlab.torproject.org/woswos/CAPTCHA-Monitor/-/boards) for the most up-to-date information.

- [X] Create Cloudflare fronted websites
  - [X] IPv4 and IPv6 only domains (as suggested by ticket:33010#comment:2)
    - captcha.wtf -> IPv4 only
    - exit11.online -> IPv6 only 
- [X] Build a simple website fetcher to collect data
- [X] Check for the existence of the "Cloudflare" string in the returned website (as suggested by ticket:33010#comment:25) 
- [X] Create a simple dashboard for displaying collected data
  - [X] [dashboard.captcha.wtf](https://dashboard.captcha.wtf/)
- [X] Make the dataset downloadable
  - The dataset can be downloaded through the API
- [X] Have a working minimum viable product
- [X] Integrate ​Tor Stem
- [X] Integrate more web browsers
- [X] Integrate older versions of the web browsers as well
- [X] Integrate Cloudflare API not to change Cloudflare settings (of the websites) manually
- [X] Optimize the data storage format
- [X] Write tests
- [ ] Enhance the available visualizations on the dashboard
- [ ] Brainstorm about new metrics to collect
- [ ] Find more third-party websites to track
- [ ] Submit a report the Tor Research Safety Board
- [ ] Brainstorm the integration with OONI people
- [ ] Brainstorm the integration with Tor Metrics people
- [X] Create an API for people to fetch data easily
- [ ] Create an API for running the system on the user-provided websites 

## Development
GeKo & arma are the mentors of this project, and currently, I'm (woswos) the only developer of this project. I develop this project as a part of the [Google Summer of Code program](https://summerofcode.withgoogle.com/projects/#5323380741373952). 

## Contact
If you have any questions, concerns, feedback, etc. you can reach me on the #tor-dev or #tor-project channels on IRC. My IRC handle is woswos, and if you need help with connecting to IRC, you can follow ​[this tutorial](https://support.torproject.org/get-in-touch/#irc-help).

You can also email me at <barkin(at)nyu(dot)edu> 

## Contributing and Reporting Bugs
Please take a look at the CONTRIBUTING file and you can use this repository for contributing & reporting bugs.