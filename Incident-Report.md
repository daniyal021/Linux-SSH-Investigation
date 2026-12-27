# Project 02 | Investigating repeated SSH login failures on CentOS

> Public copy. Source addresses use documentation ranges and the deleted account uses an alias. The original sources were private addresses.

**Analyst** Malik Daniyal Ahmed  
**Environment** Personal CentOS lab, host `centos8`  
**Disposition** Closed as authorized lab activity

## Decision

On Feb 6, the server logged 16 failed SSH password attempts for the invalid username `centos8` from `192.0.2.9`. After 31 seconds, SSH accepted two connections from that address for `centos`. The change in username matters. The failures and successes involved different account names, so the sequence alone does not show that anyone guessed a password.

The lab owner confirmed the login attempts, password change, root access and test account removal were authorized practice. This confirmation supports closure. The reviewed evidence does not establish a brute-force attack or unauthorized access.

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
| 22:58:49 to 23:02:22 | SSH recorded 16 failures for the invalid username centos8. |
| 23:01:04 to 23:01:16 | On pts/0, centos invoked sudo to change the centos password. PAM confirmed the change. |
| 23:02:53 | SSH accepted centos and opened two sessions, PIDs 3436 and 3440. |
| 23:03:15 | On pts/1, centos ran sudo with /bin/su. PAM recorded a root sudo session, PID 3596. |
| 23:10:36 | userdel removed lab-user and its associated group and shadow group entries. |
| 23:13:07 | Both SSH sessions closed after 10 minutes 14 seconds. The root sudo session closed after 9 minutes 52 seconds. |
| 23:13:15 to 23:13:58 | SSH accepted five more connections for centos from the same IP. |

## Feb 16 comparison

The same address produced six failures for centos8 between 23:09:22 and 23:10:13. SSH accepted centos at 23:28:43 and 23:28:44. The gap to the first success was 18 minutes 30 seconds. Across both dates the server logged nine successful authentications from this address.

## Evidence limits

The password change preceded the first observed SSH success and used a different terminal from the later sudo session. The logs establish that the account deletion occurred while the root session was open. They do not independently identify which session issued the deletion command. The lab owner supplied that context. No containment action was recommended for the confirmed exercise.
