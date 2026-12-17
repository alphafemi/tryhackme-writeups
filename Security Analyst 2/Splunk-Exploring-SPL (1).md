# Splunk: Exploring SPL

SOC analyst notes on Splunk's Search Processing Language (SPL).

- **Room:** [TryHackMe: Splunk: Exploring SPL](https://tryhackme.com/room/splunkexploringspl) (medium, about 60 min)
- **Prerequisites:** [Introduction to SIEM](https://tryhackme.com/room/introtosiem), [Splunk: Basics](https://tryhackme.com/room/splunk101)
- **Datasets:** `index=windowslogs`, `index=vpnlogs`
- **Time range:** `All time`

> Screenshots are linked from TryHackMe and remain its property. These notes are unofficial and contain no room answers.

## Contents

1. [Search & Reporting](#1-search--reporting)
2. [Search operators](#2-search-operators)
3. [Filtering](#3-filtering)
4. [Structuring and correlation](#4-structuring-and-correlation)
5. [Transforming and enrichment](#5-transforming-and-enrichment)
6. [Anomaly detection](#6-anomaly-detection)
7. [Key takeaways](#7-key-takeaways)

---

## 1. Search & Reporting

The main workspace has a search bar, time picker, search history and data summary (hosts, sources, sourcetypes).

![Search and Reporting app](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761637957195.svg)

```spl
index=windowslogs
```

![First search over All time](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761982351687.svg)

The fields sidebar shows selected and interesting fields. `#` marks numeric fields and `α` marks text fields.

![Fields sidebar](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761637958326.svg)

## 2. Search operators

| Type | Operators | Example |
|---|---|---|
| Free text | keyword, `"exact phrase"` | `index=windowslogs alice` |
| Comparison | `=` `!=` `<` `<=` `>` `>=` | `AccountName!=SYSTEM` |
| Boolean | `NOT` `OR` `AND` `IN` | `UserName IN (David, John)` |
| Wildcard | `*` | `DestinationIp=172.*` |
| Subnet | CIDR | `DestinationIp=172.18.0.0/16` |

```spl
index=windowslogs AccountName!=SYSTEM AccountName=James
```

![Excluding SYSTEM](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761983277759.svg)

![Filtering to one account](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761983277849.svg)

![Wildcard search](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761983277642.svg)

**Points to remember**

- `AND` is implied between terms.
- In a base search the order is parentheses, `NOT`, `OR`, then `AND`. Use parentheses to make intent clear.
- `field!=value` returns only events where the field exists. `NOT field=value` also returns events without the field.

### Quotes

| Search | Matches |
|---|---|
| `index=windowslogs failed login` | Both words, in any order |
| `index=windowslogs "failed login"` | The exact phrase |
| `index=windowslogs "TO BE OR NOT TO BE"` | The phrase, with `OR` and `NOT` treated as text |

## 3. Filtering

The pipe `|` passes results from one command to the next.

### fields

```spl
index=windowslogs | fields host User SourceIp
```

![fields command](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761983835185.svg)

### dedup

Keeps one event per unique value.

```spl
index=windowslogs | fields EventID User Image Hostname SourceIp | dedup SourceIp
```

![dedup command](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984385617.svg)

### rename

```spl
index=windowslogs | fields EventID User Image Hostname SourceIp | rename User as Employee
```

![rename command](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984383616.svg)

To shorten nested JSON field names, such as `request.path` to `path`:

```spl
index=jsondata | rename request.* as *
```

### regex

```spl
index=windowslogs | regex Image="\.exe$"
```

![regex command](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984387091.svg)

## 4. Structuring and correlation

| Command | Purpose |
|---|---|
| `table` | Show chosen fields as columns |
| `head 20` | First 20 results (newest, by default) |
| `tail 20` | Last 20 results |
| `sort User` | Ascending sort (`sort - User` for descending) |
| `reverse` | Flip the current result order |

```spl
index=windowslogs | table _time EventID Hostname SourceName
```

![table command](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761985298536.svg)

### Host timeline

```spl
index=windowslogs Hostname=Salena.Adam
| table _time Hostname EventID Category
| reverse
```

![Host timeline](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761985100862.svg)

### Correlating process and logon events

Joins Sysmon Event ID 1 (process creation) to Security Event ID 4624 (successful logon) on the logon ID.

![Subsearch correlation diagram](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774300953756.png)

```spl
index=windowslogs EventID=1
| join LogonId
    [ search index=windowslogs EventID=4624
    | rename TargetLogonId as LogonId
    | fields LogonId LogonType IpAddress ]
| table _time Image User LogonType IpAddress
```

> Subsearches have result and runtime limits, so large datasets can give incomplete joins. Consider `stats` for production searches. Logon IDs are unique only per host and boot session, so include the host when correlating across machines.

## 5. Transforming and enrichment

| Command | Example |
|---|---|
| `top` | `index=windowslogs \| top limit=5 User` |
| `rare` | `index=windowslogs \| rare limit=5 User` |
| `highlight` | `index=windowslogs \| highlight User EventID Image` (use Raw view) |
| `stats` | `index=windowslogs \| stats count by EventID \| sort EventID` |
| `chart` | `index=windowslogs \| chart count by User` |
| `timechart` | `index=windowslogs Image!="" \| timechart span=30m count by Image limit=5` |
| `iplocation` | `index=windowslogs \| iplocation SourceIp \| stats count by Country` |
| `lookup` | `index=windowslogs \| lookup user_roles Hostname OUTPUT UserRole \| stats count by Hostname UserRole` |

![highlight](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986974380.svg)

![stats](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963935.svg)

![chart](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986964932.svg)

![timechart](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963771.svg)

![iplocation](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986993701.svg)

![lookup](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963613.svg)

### Common stats functions

| Function | Returns |
|---|---|
| `count` | Number of events |
| `avg(field)` | Average |
| `min(field)` / `max(field)` | Smallest / largest value |
| `sum(field)` | Total |

### eval

```spl
index=windowslogs
| eval LogonTypeDesc=case(LogonType==3, "Network Logon", LogonType==5, "Service", true(), "Other")
| stats count by LogonType LogonTypeDesc
```

![eval](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963855.svg)

## 6. Anomaly detection

![Anomaly detection overview](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082276.png)

### Rare login country per user

`eventstats` adds statistics to each event without discarding the event.

```spl
index=vpnlogs
| eventstats count as logins_by_user by user
| eventstats count as logins_by_user_country by user src_country
| eval country_freq=logins_by_user_country/logins_by_user
| where country_freq < 0.1
| table _time user src_ip src_country country_freq
```

![Country outlier results](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082246.png)

### Unusual login hour per user

```spl
index=vpnlogs
| eval hour=tonumber(strftime(_time, "%H")) + tonumber(strftime(_time, "%M"))/60
| eventstats avg(hour) as typical_hour stdev(hour) as stdev_hour by user
| eval zscore=abs(hour - typical_hour) / stdev_hour
| where zscore > 3
| eval hour=round(hour, 2), typical_hour=round(typical_hour, 2)
| eval stdev_hour=round(stdev_hour, 2), zscore=round(zscore, 2)
| table _time user src_ip src_country hour typical_hour stdev_hour zscore
| sort - zscore
```

![Hour outlier results](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082620.png)

**Limitations**

- An outlier is a lead to investigate, not proof of compromise. Check travel, VPN use, MFA logs and later activity.
- A simple average of clock hours misleads for users who log in around midnight.
- Users with very little history, or no variation, give unreliable or empty z-scores.

### Going further

- **Impossible travel:** compare consecutive logins per user, using location and time to find journeys that could not happen.
- **Threat intelligence:** use `lookup` to match events against known indicators.
- **Machine learning:** `fit` and `apply` train and use models. They require an additional Splunk machine learning app.

## 7. Key takeaways

- Filter early: set the index, time range and fields before piping.
- Use `table` and `reverse` to build timelines.
- Use `stats` to summarize and `eventstats` to compare events with a baseline.
- Enrich with `iplocation` and `lookup` before deciding on severity.

**Next rooms:** [Benign](https://tryhackme.com/room/benign), [PS Eclipse](https://tryhackme.com/room/posheclipse), [Conti](https://tryhackme.com/room/contiransomwarehgh), [Volt Typhoon](https://tryhackme.com/room/volttyphoon)
