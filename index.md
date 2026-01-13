# Useful Security & OSINT Tools

A practical, opinionated list of tools I actually use or come back to.
This is a **working document**, not an exhaustive directory.

> PRs welcome. Notes, caveats, and “this is broken now” comments encouraged.

---

## Contents

- [Handy Guides](#handy-guides)
- [IP & Domain Intelligence](#ip--domain-intelligence)
- [Threat Intelligence](#threat-intelligence)
- [Malware & Suspicious File Analysis](#malware--suspicious-file-analysis)
- [OSINT](#osint)
- [Other Useful Tools](#other-useful-tools)
- [Useful Knowledge & Reading](#useful-knowledge--reading)
- [Needs Review / To Be Tidied](#needs-review--to-be-tidied)

---

## Handy Guides

- **Attribution to IP**
  - https://github.com/curated-intel/Attribution-to-IP  
  Practical notes on IP attribution and pitfalls.

- **M365 tenant domain enumeration**
  - https://domains.ourcloudnetwork.com  
  Enumerate domains associated with a Microsoft 365 tenancy.

---

## IP & Domain Intelligence

- https://securitytrails.com  
  DNS, WHOIS, historical records.

- https://www.cutestat.com/  
  Lightweight stats and historical domain info.

- https://ipintel.io/  
  Bulk IP lookups.

- https://ci-www.threatcrowd.org/  
  ThreatCrowd (moved from `www.threatcrowd.org`).

- https://viewdns.info/  
  Comprehensive DNS and infrastructure lookups.

- https://domainwat.ch  
  Sometimes useful for non-EU WHOIS visibility.

- https://portal.binaryedge.io/  
  Internet-wide scanning platform (status seems to change – verify access).

- https://shodan.io  
  Internet scanning.

- https://github.com/jakejarvis/awesome-shodan-queries  
  Useful and occasionally depressing Shodan queries.

- https://www.abuseipdb.com/  
  IP reputation checks.

- https://ipinfo.io/tools/summarize-ips  
  Aggregate insight from a list of IPs.

- https://dnstwister.report/  
  Typosquatting and look-alike domain discovery.

- https://bgp.tools  
  BGP and routing intelligence.

- https://spur.us  
  Proxy, VPN, and residential proxy detection.

---

## Threat Intelligence

- https://pulsedive.com  
  Threat intelligence aggregation and enrichment.

- https://www.threatminer.org/  
  IOC-focused search with a surprisingly nice UI.

- https://www.threatconnect.com  
  Commercial threat intelligence platform.

- https://malpedia.caad.fkie.fraunhofer.de/  
  Malware family reference (Fraunhofer FKIE).

---

## Malware & Suspicious File Analysis

- https://edgespot.io/  
  Malware analysis platform (verify current availability).

- https://www.malshare.com/  
  Malware sample repository.

- https://phish.ly  
  Phishing email analysis.

- https://labs.withsecure.com/tools/chainsaw  
  Static Windows event log analysis (Sigma-focused).

---

## OSINT

- https://publicwww.com/  
  Search website source code (strings, Magecart-style indicators, etc).

- https://socialbearing.com  
  Twitter/X analysis (**largely defunct due to API changes**).

- https://dnsdumpster.com  
  DNS recon and subdomain discovery.

- https://inteltechniques.com/menu.html  
  Large OSINT toolkit collection.

- https://sowdust.github.io/fb-search/  
  Facebook search helpers.

- https://ahmia.fi/  
  Tor hidden service search engine.

- http://emailrep.io  
  Email reputation and footprinting.

- http://dehashed.com  
  Breach data search (commercial).

- http://pwndb2am4tzkvold.onion  
  Breach search (Tor).

- http://intelx.io  
  Broad OSINT and data leak search.

- https://osint.best  
  Curated OSINT tools list.

- https://aleph.occrp.org/  
  Investigative journalism datasets.

- https://whatsmyname.app  
  Username enumeration across services.

- https://tweeterid.com/  
  Resolve numeric ID from a Twitter/X handle.

- https://predictasearch.com  
  Indicator searches (email, phone, etc).

- https://portal.aql.com/telecoms/network_lookup.php  
  UK mobile/network lookup.

---

## Other Useful Tools

- https://viz.greynoise.io/  
  Internet noise and scanning context.

- https://github.com/woj-ciech/kamerka  
  Find exposed CCTV cameras (use responsibly).

- http://iec56w4ibovnb4wc.onion  
  Malware repository (APT-focused, Tor).

- https://certstream.calidog.io/  
  Certificate transparency stream.

- https://github.com/TomNomNom/gron  
  Make JSON greppable.

- https://www.sans.org/security-resources/posters/dfir/json-jq-quick-start-guide-390  
  jq quick-start poster.

- https://www.mail-tester.com/  
  Email deliverability testing (SPF/DKIM/DMARC-ish).

- https://www.thousandeyes.com/outages/  
  Internet outage tracking.

- https://valentin.app  
  Google searches from different locales.

---

## Useful Knowledge & Reading

- https://www.howtogeek.com/113439/how-to-change-your-browsers-user-agent-without-installing-any-extensions/  
  Change browser user-agent without extensions.

- https://onionscan.org/  
  Scan Tor hidden services.

- Shodan queries  
  - https://github.com/jakejarvis/awesome-shodan-queries

- Hakluke thread  
  - https://twitter.com/hakluke/status/1213101207603953670

- hakluke/hakrevdns  
  Bulk reverse DNS lookups.
  - https://github.com/hakluke/hakrevdns

- Nmap reference  
  - https://hakluke.medium.com/haklukes-guide-to-nmap-port-scanning-is-just-the-beginning-25d971692fdb

- Malware research tool  
  - https://github.com/alexandreborges/malwoverview

- SMS numbers / temporary phone numbers  
  - https://receive-smss.com

---

## Needs Review / To Be Tidied

Tools that may be:
- defunct
- merged into commercial platforms
- duplicated elsewhere

This section exists deliberately so links don’t just disappear.
