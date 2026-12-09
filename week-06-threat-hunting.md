# Week 6: Threat hunting with IOCs

## What I did
- Worked through the free Centri course **Introduction to Threat Hunting**.
- Completed two IOC activities: checking suspicious files by type and hash, then hunting through a folder with an IOC report.
- Made a free account on **ThreatFox** (abuse.ch) and learned how to download real IOC lists.

## What I learned

### What an IOC is
An **IOC (Indicator of Compromise)** is a clue that an attacker was on a system: a file hash, a file name, a file size, a bad IP address, a domain, or a piece of text inside a file. Threat hunting means searching for those clues on purpose, before an alert fires.

### Never trust a file name
The first activity had four files with scary or friendly names, such as "HIGHLY_MALICIOUS" and "innocent". After I turned on **File name extensions** in File Explorer (View > Show > File name extensions), I could see their real types: a .txt, two .pdf files and a .jpg.

The "HIGHLY_MALICIOUS" file was only a text note saying it was harmless. Names prove nothing, so I judge files by evidence: the real type, the hash, and what is inside.

### Hashes are fingerprints
A hash changes completely if even one byte of the file changes, which is why security teams share hashes of bad files. In PowerShell:

```
Get-FileHash * -Algorithm SHA256 | Format-List
```

`| Format-List` shows the full hash instead of a cut-off table.

I searched each hash on **VirusTotal** using the **Search** tab, not the upload tab. Searching only sends the fingerprint, while uploading shares the whole file publicly. All four files scored 0 detections. **0 detections means "not known bad", not "safe".** New or custom malware has a hash nobody has recorded yet.

### Hunting with an IOC report
The second activity gave me an **OpenIOC** file (.ioc). It is an XML "wanted list" with file names, MD5 hashes, file sizes and one text string. I hunted through a folder of files with PowerShell:

```
# count the indicators in the IOC file
(Select-String -Path ..\*.ioc -Pattern "<IndicatorItem ").Count

# find a file by its MD5 hash, in every subfolder
Get-ChildItem -Recurse -File | Get-FileHash -Algorithm MD5 | Where-Object Hash -eq "<md5 here>" | Format-List

# find files of an exact size
Get-ChildItem -Recurse -File | Where-Object Length -eq <size> | Format-List FullName

# find files that contain a piece of text
Get-ChildItem -Recurse -File | Select-String -Pattern "<text>" -List | Select-Object Path
```

What I noticed:
- Some matching files were **hidden deep inside folders with random names**.
- One file was **copied into more than one place**. Same name, size and hash means the same file.
- Two files only matched because of **text inside them**. One clue (a string) led me to a file, and its hash proved exactly which file it was.

### Where real IOCs come from
On **ThreatFox** I can browse IOCs without an account. To download them as CSV I made a free account and created an **Auth-Key**, which I keep private like a password. The lists contain live malware links, so I read them and never visit them.

## What I found hard
- "Entries in the IOC report" meant the **files that matched** after the hunt, not the lines in the .ioc file. I had to re-read the question carefully.
- **Exact answers matter.** One extra full stop at the end made a correct file name wrong. The same is true at work: a hash or IP address with one wrong character matches nothing.
- PowerShell options need a dash. `path` failed and `-Path` worked.

## A safety decision
The course's final challenge asks you to download **real malware samples**. I skipped it for now, because I don't have an isolated lab on my laptop yet, and analysing malware on my main computer is not worth the risk. When I come back to it, I will use my Kali VM with the network switched off and only hash and search the files, never run them.

## Next week
- Phishing email analysis (headers, look-alike domains, checking links without clicking).
- Next Centri pathway course.
