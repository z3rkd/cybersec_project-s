# Room walkthrough: Content Discovery

- **Platform / path:** TryHackMe — web fundamentals / recon (foundation for Pre Security → SOC Level 1)
- **Course order:** 01 of 04 (recon thinking is also the attacker pattern you will later spot in web logs)
- **Environment:** lab only (not production)
- **Author:** Arkady
- **Last reviewed:** 2026-11-27

> Method only. No flags, answers, or values the room asks you to find.

## Goal of the room

Find web content that was never meant to be public (admin panels, backups, logs, staging hosts) using three families of technique: **manual**, **OSINT**, and **automated**. For a SOC analyst, this is the attacker's view of the recon you will see in web server and proxy logs.

## Tools and data sources

| Tool / source | Used for |
| --- | --- |
| Browser + dev tools, `curl -I` | Reading pages, source, and response headers |
| The target's own helper files | Paths the owner tells crawlers about |
| Favicon hash lookup | Fingerprinting the product behind a site |
| Search-engine operators | Finding indexed content |
| A technology-fingerprinting browser extension | Identifying the stack |
| A public web-archive snapshot service | Seeing older versions of a site |
| Public code hosting search | Spotting leaked config or hostnames |
| Directory / DNS / vhost brute-force tool and wordlists | Automated discovery |

## Task-by-task walkthrough

### Task 1: What is content discovery?

- **What it is asking:** a vocabulary check. The room groups discovery into three families and asks you to name them.
- **Where to look:** re-read the task's opening section; the three families are introduced there, and the question gives you a starting letter.
- **Approach and why:** treat the question's hint as a filter over the list in the text. Nothing to run.
- **How to verify:** the room accepts it; if not, you probably chose a sub-technique instead of a family.

### Task 2: Manual discovery: the crawler instructions file

- **What it is asking:** which path the site owner lists for crawlers to skip. Owners often hide sensitive paths this way and thereby advertise them.
- **Where to look:** the standard well-known file at the root of the target's web server, in a browser.
- **Approach and why:** fetch it with the browser or `curl`, read each allow/disallow line, and visit the interesting entries to see what is behind them.
- **How to verify:** the path you picked appears in that file and loads a page that matches the task's description.

### Task 3: Manual discovery: the site icon

- **What it is asking:** identify what framework or product the site runs, using something that rarely gets changed from the default.
- **Where to look:** download the site's icon file; the room links a reference database of known icon hashes.
- **Approach and why:** compute the file's checksum (for example `md5sum` on the downloaded file) and look it up in the database. Default icons survive in many deployments, so the hash maps to a product.
- **How to verify:** the matched entry names a product that is consistent with other signs on the site (page text, headers).

### Task 4: Manual discovery: the sitemap

- **What it is asking:** find a path the sitemap lists that is not reachable through normal navigation.
- **Where to look:** the standard sitemap file at the web root.
- **Approach and why:** a sitemap is meant to help search engines index everything, so it can reveal areas the site never links to. Read every URL and compare with what the navigation shows.
- **How to verify:** the path loads and is something the navigation never linked to.

### Task 5: Manual discovery: HTTP headers

- **What it is asking:** find a value the server returns in its response headers.
- **Where to look:** the raw response headers of the target.
- **Approach and why:** `curl -I <target>` (or the browser Network tab) prints headers without the page body. Look for custom or revealing headers (server, powered-by, anything unusual).
- **How to verify:** the value appears in the header output exactly as returned, and the room accepts it.

### Task 6: Manual discovery: framework stack

- **What it is asking:** identify the framework from page clues, then find what it leaks by default.
- **Where to look:** the page source (comments, footer, linked files), and the framework's public documentation.
- **Approach and why:** footers and comments often name the framework and version. Look up the framework's documentation or default pages for admin paths and default credentials, then test in the lab.
- **How to verify:** what you reach matches the framework's documented admin or default area and the task's description.

### Task 7: OSINT: search-engine operators

- **What it is asking:** which operator limits results to a single website.
- **Where to look:** search-engine advanced search help or the list of operators in the task text.
- **Approach and why:** operators narrow a broad search to one domain, file type, or title. Practice them yourself against a test site.
- **How to verify:** results all come from the one domain you targeted.

### Task 8: OSINT: technology fingerprinting

- **What it is asking:** name the kind of tool that identifies a site's technologies from the browser.
- **Where to look:** the task text describes the tool class; re-read how it works.
- **Approach and why:** passive fingerprinting from headers, scripts, and markup is quiet and fast, so it comes before any active scanning.
- **How to verify:** the name you choose matches the description in the task text.

### Task 9: OSINT: archived snapshots

- **What it is asking:** which public service stores historical copies of web pages.
- **Where to look:** the task text for the service's description.
- **Approach and why:** older copies can expose pages, endpoints, or comments the owner later removed. Search the site's history and compare versions.
- **How to verify:** you can state the service's URL from memory of the text and open a past snapshot of a site.

### Task 10: OSINT: public code hosting

- **What it is asking:** what kind of system a code-hosting site is built on, and how it helps recon.
- **Where to look:** the task text and the hosting platform's own description of itself.
- **Approach and why:** search for the organization's name, domain, or internal hostnames in public repositories for committed secrets, configs, or endpoints.
- **How to verify:** your phrase matches the task's definition.

### Task 11: OSINT: exposed cloud storage

- **What it is asking:** the common hostname pattern of a cloud storage bucket.
- **Where to look:** the task text, and the cloud provider's documentation for how bucket URLs are formed.
- **Approach and why:** bucket names are often guessable from company or product names. A readable bucket is a data exposure.
- **How to verify:** the pattern you give matches how a bucket URL is formed in the provider's documentation.

### Task 12: Automated discovery (directories)

- **What it is asking:** two things found by brute-forcing paths on the target: a directory with a given prefix and a log file.
- **Where to look:** the wordlist location named in the task and your tool's output.
- **Approach and why:** run the directory brute-forcer with the suggested wordlist against the target, then filter results by status code and size to drop noise. Sort or search the output for the prefix the question gives. Use the tool's help (`-h`) for the options you need.
- **How to verify:** open each candidate in the browser; real hits return content that matches the question's description.

### Task 13: Automated discovery (subdomains and virtual hosts)

- **What it is asking:** which option the tool needs in DNS mode, and how many virtual hosts respond successfully.
- **Where to look:** the tool's DNS-mode help text and your vhost-mode output.
- **Approach and why:** DNS mode guesses subdomain names; vhost mode keeps the same IP and varies the `Host` header, which finds sites that have no public DNS record. Read each mode's help output to learn its required options, run vhost mode with the provided wordlist, then filter on status code.
- **How to verify:** count only the lines with the status code the question names, and re-run to make sure the count is stable.

### Task 14: Conclusion

- Summarize the three families and which technique you would reach for first. No questions.

## Key concepts and framework mapping

- Wordlist-based discovery: MITRE ATT&CK T1595.003 (Active Scanning: Wordlist Scanning).
- Search-engine and public-code recon: T1593.002 and T1593.003.
- Technology fingerprinting: T1592.002.
- Exposed cloud storage: T1530 (Data from Cloud Storage).

## Defender's view

- **In logs:** one source requesting hundreds or thousands of distinct paths in a short window, mostly 404, with a few hits mixed in. Tools often send a recognizable default `User-Agent`.
- **Detections to practice:** distinct-404 count per source per minute; requests to sensitive paths; one IP receiving many `Host:` header values.
- **Fixes:** do not list sensitive paths in crawler files; remove backups and logs from the web root; restrict admin areas; strip version banners; review public repos and storage buckets.

## Lessons learned

- Go quiet to loud: manual → OSINT → automated.
- "Hidden" because nobody linked it is not protected.
- Match wordlists to the fingerprinted stack.

## References

- MITRE ATT&CK, Reconnaissance (TA0043)
- TryHackMe room: *Content Discovery* (room name only)
