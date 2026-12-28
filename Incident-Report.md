# Project 02 | Investigating repeated SSH login failures on CentOS

> Public copy. Source addresses use documentation ranges and the deleted account uses an alias. The original sources were private addresses.

**Environment** Personal CentOS lab, host `centos8`  
**Disposition** Closed as authorized lab activity

## Feb 6 case note

At 22:58:49, SSH logged the first of 16 failures from `192.0.2.9` for the invalid username `centos8`. At 23:01:04, during those attempts, `centos` ran `/bin/passwd centos` as root on `pts/0`. The last failure came at 23:02:22. **31 seconds later**, at 23:02:53, SSH accepted two connections from the same source for a different username, `centos`.

At 23:03:15, the first recorded root command after those logins was `/bin/su` via sudo on `pts/1`. At 23:10:36, `userdel` removed the test account `lab-user`. The [log excerpts](Evidence.log) show the timing but cannot tie the deletion to either SSH connection.

## How I validated the activity

As the lab owner, I confirmed that the login attempts, password change, root access and test account removal were part of my own authorized Linux practice. That confirmation was the basis for closing the case. The [privileged activity records](Screenshots/04-Privilege-Investigation.png) show which account was removed and when. They give no reason for the deletion.

## Evidence and scope

I reviewed excerpts from CentOS authentication logs, including `/var/log/secure-20260404`, using grep, awk, sort and uniq. The timestamps below preserve the server's month, day and time. The records omit the year and time zone.

| Source IP | Failed password records | Username supplied |
|---|---:|---|
| 192.0.2.9 | 22 | centos8 |
| 198.51.100.2 | 5 | centoscentos |
| 192.0.2.4 | 3 | centos8 |

The search returned 30 matching lines. Two lines for `198.51.100.2` at Jun 24 09:02:23 are identical. The count includes both. The closure decision concerns the reviewed activity from `192.0.2.9`.

## Feb 6 timeline

| Server time | Evidence |
|---|---|
| 22:58:49 | SSH recorded the first failure for the invalid username `centos8`. |
| 23:01:04 to 23:01:16 | On pts/0, centos invoked sudo to change the centos password. PAM confirmed the change. |
| 23:02:22 | SSH recorded the last of 16 failures for `centos8`. |
| 23:02:53 | SSH accepted two connections for `centos`, PIDs 3436 and 3440. |
| 23:03:15 | On pts/1, centos ran sudo with /bin/su. PAM recorded a root sudo session, PID 3596. |
| 23:10:36 | userdel removed lab-user and its associated group and shadow group entries. |
| 23:13:07 | Both SSH sessions closed after 10 minutes 14 seconds. The root sudo session closed after 9 minutes 52 seconds. |
| 23:13:15 to 23:13:58 | SSH accepted five more connections for centos from the same IP. |

## Feb 16 comparison

The same address produced six failures for centos8 between 23:09:22 and 23:10:13. SSH accepted centos at 23:28:43 and 23:28:44. The gap to the first success was 18 minutes 30 seconds. Across both dates the server logged nine successful authentications from this address.

## Evidence limits and follow-up

The public excerpts show selected events, so readers cannot recount all 16 failures from those excerpts alone. The username changed between failure and success. The 31-second gap alone cannot establish that someone guessed a password.

No containment was needed for this confirmed exercise. In a production case, I would verify the removal with the administrator or an approved change record and check available audit logs for the session that ran `userdel` before closing the alert.
