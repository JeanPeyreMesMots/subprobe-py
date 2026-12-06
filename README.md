# 🔍 subprobe-py

A very simple script to probe subdomains of a domain, and write them into a file.

Don't forget to :

```
pip install requests
```

## Usage

```bash
python3 subdomain_enum.py --domain <domain> --wordlist <wordlist> --output <output_file> [options]
```
## Output

```
# Subdomain scan — google.fr — 2025-05-16 14:32:01

https://mail.google.fr  [200]
https://api.google.fr   [301]  -> https://developers.google.fr/
```

## A few good sources for wordlists:

- [SecLists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS) — `subdomains-top1million-5000.txt` is a solid starting point
- [assetnote wordlists](https://wordlists.assetnote.io/)

## Disclaimer

This tool is intended for **authorized security testing only**. Do not use it against targets you don't have explicit permission to test.
