# Axios npm Supply Chain Attack - Were You Affected? (March 2026)

On March 31, 2026 the popular npm package **axios** got hacked.

The attacker took control of the main maintainer account and published two bad versions:
- axios@1.14.1
- axios@0.30.4

These versions secretly installed a Remote Access Trojan (RAT) on your computer.

### Why This Attack Was Dangerous
- It used a postinstall script that runs automatically
- The malware works on Windows, macOS and Linux
- You could be infected even if you didn't install axios yourself
- The attack only lasted a few hours but many people got hit

### Quick Check - Are You Affected?

Run these commands:

# 1. Check in current project
```
npm list axios
```

# 2. Check globally
```
npm list -g axios
```

# Bad versions (you are affected):

1.14.1

0.30.4

# Safe versions:

1.14.0

0.30.3

# 3. Full System Search (Recommended)
# Mac / Linux:
```
find / -name "package.json" -exec grep -l '"axios"' {} \; 2>/dev/null | while read f; do
  version=$(grep '"version"' "$f" | head -1)
  echo "$f -> $version"
done
```

If you see 1.14.1 or 0.30.4 anywhere → you were probably exposed.

### Check for RAT Artifacts on macOS

```bash
ls -la /Library/Caches/com.apple.act.mond 2>/dev/null
```

### Check Git History for Malicious Dependency

```
git log -p -- package-lock.json | grep "plain-crypto-js"
```

# What The Malware Does
- Installs a RAT (Remote Access Trojan)
- Tries to steal passwords, API keys, SSH keys and other credentials
- Phones home to a command and control server
- Tries to delete itself to hide the evidence

### Screenshots 
<img width="789" height="836" alt="Screenshot 2026-04-02 at 3 28 47 AM" src="https://github.com/user-attachments/assets/e40cbbc7-4461-4197-a365-cde4a2e00b3b" />
<img width="786" height="833" alt="Screenshot 2026-04-02 at 3 39 30 AM" src="https://github.com/user-attachments/assets/1d700adc-853d-40d5-b085-8d4960b3ac88" />
<img width="786" height="858" alt="Screenshot 2026-04-02 at 3 46 16 AM" src="https://github.com/user-attachments/assets/45c8afd3-e239-4f84-95d6-7decfebb8fd3" />


This repo shows how I quickly checked if I was affected by the Axios supply chain attack.
