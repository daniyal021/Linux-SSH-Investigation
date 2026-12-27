# Linux SSH investigation | SOC project 02

**16 failures, then two successful SSH authentications 31 seconds later.** Did someone guess the password?

I investigated this sequence on my CentOS VM. The failed attempts used `centos8`, the server hostname, as a username. The successful connections used `centos`. A password change on a separate terminal also happened before the first success. I confirmed the activity was part of my own authorized Linux practice.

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

Malik Daniyal Ahmed · [Previous project on Wireshark malware traffic analysis](https://github.com/daniyal021/Malware-Traffic-Analysis-Wireshark)
