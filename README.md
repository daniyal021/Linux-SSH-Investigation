# Linux SSH investigation | SOC project 02

**16 failures, then two successful SSH authentications 31 seconds later.** Did someone guess the password?

I investigated this sequence on my CentOS VM. The failed attempts used `centos8`, the server hostname, as a username. The successful connections used `centos`. A password change on pts/0 also happened before the first success. I confirmed the activity was part of my own authorized Linux practice.

[Read the incident report](Incident-Report.md) · [Review selected log lines](Evidence.log)

## What I checked

| Question | Finding |
|---|---|
| Was the activity concentrated? | One source accounted for 22 of 30 failure records across two dates. |
| Did the same account fail and then succeed? | The usernames differed on both dates. |
| What happened after login? | A root sudo session opened 22 seconds later. A test account was deleted while that session was open. |
| What remained uncertain? | The log excerpts alone could not link the deletion to a particular SSH session. |

## Repeat the analysis

These read-only commands use the original CentOS log paths. Run them with permission to read the files. The public evidence file contains selected lines only. Source IPs and the deleted account name have been replaced for privacy.

### Count SSH password failure records by source

```bash
grep -hE 'sshd\[[0-9]+\]: Failed password' /var/log/secure* |
  awk '{for(i=1;i<NF;i++) if($i=="from") print $(i+1)}' |
  sort | uniq -c | sort -nr
```

### Compare failures and successes for Feb 6

```bash
grep -E '^Feb +6 (22|23):' /var/log/secure-20260404 |
  grep -E 'sshd\[[0-9]+\]: (Failed|Accepted) password'
```

### Review session boundaries and administrative activity

```bash
grep -E '^Feb +6 23:' /var/log/secure-20260404 |
  grep -E 'sshd\[(3436|3440)\]|sudo\[|passwd\[|userdel\['
```

**Lesson learned:** I checked the source, date and username before calculating the time gap. Matching timestamps alone could have linked unrelated events.

[Previous project on Wireshark malware traffic analysis](https://github.com/daniyal021/Malware-Traffic-Analysis-Wireshark)

## Terminal evidence

These are screenshots from the lab. Teal labels cover private addresses and the deleted username. The report and log excerpts use documentation addresses for the same sources.

| Screenshot alias | Report address | Failed password records |
|---|---|---:|
| SRC-A | 192.0.2.9 | 22 |
| SRC-B | 198.51.100.2 | 5 |
| SRC-C | 192.0.2.4 | 3 |

### 01 · Failed logins

The first 15 matching lines illustrate two invalid usernames. The archived file contains multiple dates, so this sample alone cannot establish the sequence.

![Failed SSH password records](Screenshots/01-Failed-Logins.png)

### 02 · Source counts

SRC-A accounted for 22 of 30 matching lines. I reviewed its February activity by date.

![Counts by anonymized source](Screenshots/02-Source-IP-Analysis.png)

### 03 · Successful authentication

This crop shows only the nine February matches. On Feb 6 the first two successes shared a timestamp but had different process IDs and source ports.

![Nine successful SSH authentications in February](Screenshots/03-Successful-Logins.png)

### 04 · Privileged activity

The password command used pts/0 and the later sudo session used pts/1. The deletion took place during that session. Timing alone cannot identify who issued the command.

![Sudo session and test account deletion](Screenshots/04-Privilege-Investigation.png)
