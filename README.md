# ICDFA-Lab4-Steganography-Forensic-Analysis
A practical digital forensic investigation covering steganography, hidden data detection, Steghide embedding and extraction, SHA-256 evidence integrity verification, LSB substitution, hexadecimal analysis, and controlled dictionary-based password recovery using StegSeek. ICDFA WADF202 – Lab 4.
# Lab 4 — Steganography and Hidden Data Detection

## Digital Forensic Investigation Report

| Report information | Details |
|---|---|
| Institution | International Cybersecurity & Digital Forensics Academy (ICDFA) |
| Student | Sharon Omowumi |
| Course | WADF202 — Computer and Digital Forensics |
| Cohort | FCDF-COHORT-11 · L1/S2 |
| Assessment | Practical Lab 4 |
| Investigation date | 22 December 2026 |
| Submission deadline | 23 December 2026, 11:59 PM WAT |
| Environment | Kali Linux / [Confirm actual environment] |
| Classification | Authorized educational exercise |
| Report status | Pending insertion of practical evidence and verification of results |

## Table of contents

- [1. Executive summary](#1-executive-summary)
- [2. Objectives and scope](#2-objectives-and-scope)
- [3. Theoretical background](#3-theoretical-background)
- [4. Laboratory environment](#4-laboratory-environment)
- [5. Part A — Evidence acquisition and preservation](#5-part-a--evidence-acquisition-and-preservation)
- [6. Part B — Secret evidence preparation](#6-part-b--secret-evidence-preparation)
- [7. Part C — Steganographic embedding](#7-part-c--steganographic-embedding)
- [8. Part D — Extraction and integrity verification](#8-part-d--extraction-and-integrity-verification)
- [9. Part E — Comparative forensic analysis](#9-part-e--comparative-forensic-analysis)
- [10. Part F — Controlled dictionary recovery](#10-part-f--controlled-dictionary-recovery)
- [11. Part G — Independent investigation](#11-part-g--independent-investigation)
- [12. Final evidence integrity](#12-final-evidence-integrity)
- [13. Findings and limitations](#13-findings-and-limitations)
- [14. Recommendations and conclusion](#14-recommendations-and-conclusion)
- [15. Evidence inventory and submission checklist](#15-evidence-inventory-and-submission-checklist)
- [16. References](#16-references)

## 1. Executive summary

This investigation examines the concealment, detection and recovery of information within an authorized bitmap image. The methodology uses Steghide to embed controlled text evidence into a separate stego image, SHA-256 to establish and verify integrity, and hexadecimal and strings analysis to compare the original and modified files. StegSeek is used to evaluate password recovery against a deliberately restricted laboratory wordlist. An independent exercise repeats the workflow with a student-created note and a separate laboratory password.

The expected outcome is that the original carrier remains unchanged, the stego image differs at the binary level despite visual similarity, and extracted evidence matches its source byte for byte. Dictionary recovery is expected when the correct password is present in the wordlist and the tool functions correctly. These expectations are not substitutes for measured results; the actual evidence is recorded in the sections below.

## 2. Objectives and scope

The objectives are to distinguish steganography from encryption; explain insertion, substitution and least significant bit (LSB) techniques; preserve and hash the authorized carrier; create, embed and recover controlled evidence; compare binary and visual characteristics; evaluate dictionary-based recovery; and document a repeatable forensic process.

All operations are restricted to the ICDFA-provided carrier and student-created files within the authorized laboratory environment. No third-party systems, personal credentials or unrelated files are targeted. The original image is retained separately and is not overwritten. The lab passwords are demonstration values only.

## 3. Theoretical background

### 3.1 Steganography and encryption

Steganography conceals the existence of information by embedding it within an apparently ordinary carrier, such as an image, audio recording or document. Encryption transforms plaintext into ciphertext to protect its confidentiality. Encryption does not necessarily conceal the existence of a message. Both techniques can be combined: encrypted information can be embedded within a carrier to provide confidentiality and concealment.

| Characteristic | Steganography | Encryption |
|---|---|---|
| Primary objective | Conceal existence | Protect confidentiality |
| Typical output | Stego carrier | Ciphertext |
| Detection | May require steganalysis | Ciphertext may be recognizable |
| Recovery | Appropriate extraction method and possibly password | Appropriate decryption key |

### 3.2 Insertion and substitution

Insertion adds information to a carrier, for example in unused sections or appended data. It may increase file size or introduce structural anomalies. Substitution replaces selected existing values with representations of secret data, potentially maintaining the original file size. Neither technique guarantees that hidden data is undetectable.

### 3.3 Least significant bit (LSB)

The least significant bit is the lowest-weight bit in a binary value. For an eight-bit image channel, changing the LSB changes its intensity by at most one unit. For example:

```text
Original value: 10101100 = 172
Secret bit:            1
Modified value: 10101101 = 173
```

The small change may be imperceptible to the human eye. Repeating this process across selected image samples can represent a hidden message. Steghide uses a more sophisticated embedding approach involving sample selection and graph-theoretic matching; the simple LSB example illustrates substitution rather than an exact description of Steghide's algorithm.

### 3.4 Bitmap images and forensic relevance

BMP files contain headers describing image characteristics and pixel data representing the image. A conventional BMP begins with hexadecimal `42 4d` (ASCII `BM`). A valid signature identifies a likely format but does not establish the absence of hidden data. Investigators may use structural examination, statistical steganalysis, known-original comparisons and authorized extraction to investigate concealed evidence.

### 3.5 Hashing and dictionary recovery

SHA-256 produces a 256-bit digest represented by 64 hexadecimal characters. Matching digests provide strong evidence of identical content; different digests establish that the compared content differs. Hashing does not itself reveal hidden information or prove its cause. A dictionary test evaluates candidate passwords from a defined list. Success demonstrates recoverability under the tested conditions, not that every password or steganographic method can be defeated.

## 4. Laboratory environment

Module 8 review covers steganography, substitution, LSB, bitmap images, Steghide, extraction and password recovery. Review status: Completed on 22 December 2026.

<!-- Screenshot 01: Module 8 pre-lab review -->
**Figure 1 — Module 8 review:** 

<img width="1658" height="282" alt="Screenshot 2026-12-23 094942" src="https://github.com/user-attachments/assets/5dc68bbb-c890-4c3e-a181-456b4c568047" />


```bash
whoami
cat /etc/os-release
date -Is
sudo apt update
sudo apt install -y steghide stegseek xxd binutils file coreutils diffutils git
steghide --version
stegseek --version
xxd -v
sha256sum --version
```

If StegSeek is unavailable, install the other packages separately and record the actual installation error. Record actual tool versions: [Insert versions].

| Tool | Purpose |
|---|---|
| Steghide | Embedding and extraction |
| StegSeek | Controlled dictionary recovery |
| sha256sum | Integrity verification |
| xxd | Hexadecimal examination |
| strings | Readable character sequences |
| diff / cmp | Content and binary comparison |
| file / stat | File identification and metadata |

**Figure 2 — Environment and tools:** 

<img width="1381" height="951" alt="Screenshot 2026-12-23 095146" src="https://github.com/user-attachments/assets/b5e8d93b-6264-40c9-ac92-b38a1105d3d6" />


## 5. Part A — Evidence acquisition and preservation

The authorized carrier is obtained through the ICDFA lab portal. The downloaded file is copied into a dedicated evidence directory and preserved separately. The following commands assume the supplied filename and browser download location; adjust them to the actual acquisition path if necessary.

```bash
mkdir -p ~/ICDFA-Lab4-Steganography
cd ~/ICDFA-Lab4-Steganography
mkdir -p original extracted independent recovered hashes screenshots analysis report
cp ~/Downloads/tower_original_image_for_lab.bmp original/
file original/tower_original_image_for_lab.bmp
stat original/tower_original_image_for_lab.bmp | tee analysis/original_metadata.txt
sha256sum original/tower_original_image_for_lab.bmp | tee hashes/original_image_sha256.txt
chmod 444 original/tower_original_image_for_lab.bmp
ls -l original/
```

| Acquisition record | Actual value |
|---|---|
| Evidence ID | E01 |
| Source | ICDFA authorized Lab 4 carrier |
| Acquisition timestamp | 22 December 2026 (WAT) |
| Filename | tower_original_image_for_lab.bmp |
| File type and dimensions | [Insert file output] |
| Size in bytes | [Insert size] |
| SHA-256 | `[Insert actual digest]` |
| Custodian | Sharon Omowumi |
| Storage | original/ |

Read-only permissions reduce accidental modification but are not equivalent to a hardware write blocker. The original digest is retained for later verification. The acquisition hash establishes a baseline for this local copy, not independent proof of authenticity before download.

**Figure 3 — Original image identification, hash and preservation:** ![Insert screenshot](screenshots/03_original_evidence_hash.png)

## 6. Part B — Secret evidence preparation

The controlled evidence file is named `secret.txt`. The following is the proposed laboratory content; the submitted file and screenshot must reflect the actual text used.

```text
ICDFA DIGITAL FORENSIC LABORATORY
Student Name: Sharon Omowumi
Course: WADF202 - Computer and Digital Forensics
Practical: Lab 4 - Steganography and Hidden Data Detection

Controlled Evidence Message:
This message represents confidential digital evidence concealed within an authorized bitmap carrier image for forensic investigation and educational purposes.

This file was created specifically for the authorized ICDFA Lab 4 practical exercise.
```

```bash
nano secret.txt
cat secret.txt
ls -lh secret.txt
sha256sum secret.txt | tee hashes/secret_sha256.txt
```

Evidence ID: E02. Actual SHA-256: `[Insert digest]`. Actual size: [Insert bytes]. This baseline is used to verify recovered content.

**Figure 4 — Secret file and hash:** ![Insert screenshot](screenshots/04_secret_file_hash.png)

## 7. Part C — Steganographic embedding

The carrier capacity is inspected using `steghide info`; answer `n` if prompted to inspect embedded information in the original carrier. The prescribed laboratory password is `1234`. The `-sf` option directs output to a new file, avoiding modification of the preserved original.

```bash
steghide info original/tower_original_image_for_lab.bmp
steghide embed -ef secret.txt -cf original/tower_original_image_for_lab.bmp -sf tower_stego_lab4.bmp -p 1234
file tower_stego_lab4.bmp
ls -lh tower_stego_lab4.bmp
sha256sum tower_stego_lab4.bmp | tee hashes/stego_image_sha256.txt
sha256sum -c hashes/original_image_sha256.txt
```

| Option | Meaning |
|---|---|
| embed | Embed controlled data |
| -ef | Embedded evidence file |
| -cf | Carrier file |
| -sf | Stego output file |
| -p | Laboratory passphrase |

Evidence ID: E03. Carrier capacity: [Insert actual capacity]. Stego SHA-256: `[Insert digest]`. Embedding status: [Insert actual output]. Original verification: [OK / actual result].

Expected result: a new BMP is produced and the original carrier passes its baseline hash check.

**Figure 5 — Embedding and stego hash:** ![Insert screenshot](screenshots/05_steghide_embedding.png)

## 8. Part D — Extraction and integrity verification

```bash
steghide info tower_stego_lab4.bmp -p 1234
steghide extract -sf tower_stego_lab4.bmp -xf extracted/extracted_secret.txt -p 1234
cat extracted/extracted_secret.txt
```

The `-xf` option specifies a separate recovered file. Record any reported compression and encryption settings: [Insert actual settings]. Extraction status: [Insert actual output].

**Figure 6 — Extraction and recovered message:** ![Insert screenshot](screenshots/06_evidence_extraction.png)

```bash
sha256sum secret.txt extracted/extracted_secret.txt | tee hashes/extraction_verification.txt
diff -s secret.txt extracted/extracted_secret.txt | tee analysis/diff_verification.txt
```

| File | Actual SHA-256 |
|---|---|
| secret.txt | `[Insert digest]` |
| extracted/extracted_secret.txt | `[Insert digest]` |

Evidence ID: E04. Hash match: [Yes / No]. Diff result: [Insert output]. Expected result: identical digests and a message confirming the files are identical. A successful extraction alone is insufficient to establish integrity without comparison.

**Figure 7 — Hash and diff verification:** ![Insert screenshot](screenshots/07_integrity_verification.png)

## 9. Part E — Comparative forensic analysis

### 9.1 Size and hash comparison

```bash
stat -c '%n : %s bytes' original/tower_original_image_for_lab.bmp tower_stego_lab4.bmp | tee analysis/image_size_comparison.txt
sha256sum original/tower_original_image_for_lab.bmp tower_stego_lab4.bmp | tee hashes/image_comparison.txt
```

| Property | Original carrier | Stego image |
|---|---|---|
| Size (bytes) | [Insert] | [Insert] |
| SHA-256 | `[Insert]` | `[Insert]` |
| Format | [Insert] | [Insert] |
| Visual appearance | [Insert] | [Insert] |

Substitution can preserve the file size while changing pixel values. Different hashes establish a binary difference; the controlled embedding operation and successful extraction provide context for attributing that difference to concealed data.

**Figure 8 — Image sizes and hashes:** ![Insert screenshot](screenshots/08_image_comparison.png)

### 9.2 Hexadecimal and binary examination

```bash
xxd -l 128 original/tower_original_image_for_lab.bmp | tee analysis/original_hex.txt
xxd -l 128 tower_stego_lab4.bmp | tee analysis/stego_hex.txt
diff -u analysis/original_hex.txt analysis/stego_hex.txt
cmp -l original/tower_original_image_for_lab.bmp tower_stego_lab4.bmp | head -20 | tee analysis/binary_differences.txt
cmp -l original/tower_original_image_for_lab.bmp tower_stego_lab4.bmp | wc -l
```

BMP signature observed: [Insert]. Initial 128-byte comparison: [Insert]. Number of differing byte positions: [Insert]. The `cmp -l` count measures differing positions in the overlapping data; if file lengths differ, report the length difference separately. Identical initial bytes do not exclude changes elsewhere in the image. `cmp -l` reports byte positions in decimal and differing values in octal.

**Figure 9 — Hexadecimal and binary comparison:** ![Insert screenshot](screenshots/09_hexadecimal_analysis.png)

### 9.3 Readable strings

```bash
strings -n 8 original/tower_original_image_for_lab.bmp > analysis/original_strings.txt
strings -n 8 tower_stego_lab4.bmp > analysis/stego_strings.txt
head -20 analysis/original_strings.txt
head -20 analysis/stego_strings.txt
strings tower_stego_lab4.bmp | grep -i 'Sharon Omowumi'
```

Actual observation: [Insert whether readable secret text was found]. Steghide normally compresses and encrypts embedded data, so plaintext may not be visible through `strings`. Random binary data may also contain coincidental readable sequences. Neither the presence nor absence of strings alone establishes steganography.

**Figure 10 — Strings examination:** ![Insert screenshot](screenshots/10_strings_analysis.png)

### 9.4 Visual examination

```bash
xdg-open original/tower_original_image_for_lab.bmp
xdg-open tower_stego_lab4.bmp
```

Actual visual observation: [Insert comparison]. Small modifications to pixel values can be imperceptible even though SHA-256 hashes differ. Visual similarity therefore does not imply binary identity or absence of hidden information.

**Figure 11 — Side-by-side visual comparison:** ![Insert screenshot](screenshots/11_visual_comparison.png)

## 10. Part F — Controlled dictionary recovery

The guided wordlist contains the known lab password among a limited number of demonstration candidates. No external password lists or third-party evidence are used.

```bash
printf '%s\n' password admin welcome icdfa forensics lab2026 12345 1234 student test123 > lab4_wordlist.txt
cat -n lab4_wordlist.txt
```

Evidence ID: E05. Candidate count: [Insert actual count].

**Figure 12 — Guided wordlist:** ![Insert screenshot](screenshots/12_lab_wordlist.png)

```bash
stegseek tower_stego_lab4.bmp lab4_wordlist.txt recovered/stegseek_secret.txt
sha256sum secret.txt recovered/stegseek_secret.txt | tee hashes/stegseek_verification.txt
diff -s secret.txt recovered/stegseek_secret.txt
```

| Recovery characteristic | Actual result |
|---|---|
| Tool version | [Insert] |
| Recovered password | [Insert or not recovered] |
| Recovered filename | [Insert] |
| Recovered SHA-256 | `[Insert]` |
| Integrity comparison | [Insert] |
| Recovery status | [Success / failure / unavailable] |

Expected result: StegSeek identifies `1234` and extracts evidence matching the source. If the tool is unavailable or fails, record the exact error and do not claim recovery. The assignment explicitly permits documented tool failure with successful Steghide embedding and extraction.

```bash
# Failure documentation, if applicable
stegseek tower_stego_lab4.bmp lab4_wordlist.txt 2>&1 | tee analysis/stegseek_error.txt
```

Only run recovered-file verification when the output file exists. A dictionary match demonstrates the weakness of a known or predictable passphrase in this controlled test.

**Figure 13 — Recovery and verification or tool failure:** ![Insert screenshot](screenshots/13_stegseek_recovery.png)

## 11. Part G — Independent investigation

### 11.1 Student-created evidence

Filename: `sharon_omowumi_hidden_note.txt`. The following is proposed content; retain the exact actual file used during the practical.

```text
ICDFA INDEPENDENT STEGANOGRAPHY INVESTIGATION
Student: Sharon Omowumi
Course: WADF202 - Computer and Digital Forensics

Steganography is the technique of concealing information within ordinary digital files such as images, audio, videos and documents without significantly changing their visible appearance.

Steganography is important in digital forensics because hidden information may contain confidential records, unauthorized communications or evidence relevant to a digital investigation. Investigators must identify, extract, preserve and verify concealed data using appropriate forensic tools and methodologies.

Cryptographic hashing helps establish whether recovered information remains identical to the original evidence.

This controlled evidence file was created exclusively for the authorized ICDFA Lab 4 practical exercise.
```

```bash
nano independent/sharon_omowumi_hidden_note.txt
cat independent/sharon_omowumi_hidden_note.txt
sha256sum independent/sharon_omowumi_hidden_note.txt | tee hashes/independent_original_sha256.txt
```

Evidence ID: E07. Actual digest: `[Insert]`.

**Figure 14 — Independent note and hash:** ![Insert screenshot](screenshots/14_independent_evidence.png)

### 11.2 Independent embedding

The demonstration password selected for this report is `ICDFA-Lab4-2026`; replace it throughout this section if a different laboratory password was actually used. The preserved original carrier is reused rather than the guided stego image.

```bash
steghide embed -ef independent/sharon_omowumi_hidden_note.txt -cf original/tower_original_image_for_lab.bmp -sf independent/sharon_stego_lab4.bmp -p 'ICDFA-Lab4-2026'
sha256sum independent/sharon_stego_lab4.bmp | tee hashes/independent_stego_sha256.txt
```

Evidence ID: E08. Actual stego digest: `[Insert]`. Embedding status: [Insert].

**Figure 15 — Independent embedding:** ![Insert screenshot](screenshots/15_independent_embedding.png)

### 11.3 Independent extraction and verification

```bash
steghide extract -sf independent/sharon_stego_lab4.bmp -xf independent/extracted_hidden_note.txt -p 'ICDFA-Lab4-2026'
cat independent/extracted_hidden_note.txt
sha256sum independent/sharon_omowumi_hidden_note.txt independent/extracted_hidden_note.txt | tee hashes/independent_verification.txt
diff -s independent/sharon_omowumi_hidden_note.txt independent/extracted_hidden_note.txt
```

Evidence ID: E09. Extracted SHA-256: `[Insert]`. Hash match and diff result: [Insert]. Expected outcome: identical source and extracted content.

**Figure 16 — Independent extraction and integrity verification:** ![Insert screenshot](screenshots/16_independent_extraction.png)

### 11.4 Custom wordlist and recovery

```bash
printf '%s\n' password123 forensics2026 sharon2026 ICDFA2026 student123 digitalforensics ICDFA-Lab4-2026 hiddenmessage labpassword > independent/custom_wordlist.txt
cat -n independent/custom_wordlist.txt
stegseek independent/sharon_stego_lab4.bmp independent/custom_wordlist.txt independent/recovered_hidden_note.txt
sha256sum independent/sharon_omowumi_hidden_note.txt independent/recovered_hidden_note.txt | tee hashes/independent_recovery_verification.txt
diff -s independent/sharon_omowumi_hidden_note.txt independent/recovered_hidden_note.txt
```

| Independent recovery measure | Actual result |
|---|---|
| Candidate count | [Insert] |
| Recovered passphrase | [Insert] |
| Recovery status | [Insert] |
| Recovered digest | `[Insert]` |
| Integrity match | [Insert] |

If recovery fails, capture the error, record the limitation and omit verification of nonexistent files. The expected successful result is recovery of the custom password and byte-identical evidence. Inclusion of the password in the wordlist deliberately makes it a recoverable test credential; this is not a general assessment of password strength.

**Figure 17 — Custom wordlist and recovery:** ![Insert screenshot](screenshots/17_independent_recovery.png)

## 12. Final evidence integrity

```bash
sha256sum -c hashes/original_image_sha256.txt
find original extracted independent recovered -type f -print0 | sort -z | xargs -0 sha256sum > hashes/SHA256SUMS.txt
sha256sum secret.txt tower_stego_lab4.bmp lab4_wordlist.txt >> hashes/SHA256SUMS.txt
sha256sum -c hashes/SHA256SUMS.txt
```

Original baseline verification: [Insert]. Manifest verification: [Insert actual results]. The consolidated manifest covers the listed evidence files; it does not cover the report or screenshots. Retain the original acquisition digest separately so later manifest generation cannot conceal a change to the original.

**Figure 18 — Final integrity verification:** ![Insert screenshot](screenshots/18_final_hash_verification.png)

### Evidence handling log

| Activity | Timestamp and timezone | Custodian | Result |
|---|---|---|---|
| Carrier acquisition and baseline hash | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |
| Guided evidence creation and embedding | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |
| Guided extraction and comparison | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |
| Controlled dictionary test | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |
| Independent exercise | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |
| Final integrity check and packaging | 22 December 2026 (WAT) | Sharon Omowumi | [Insert] |

## 13. Findings and limitations

| Finding | Expected outcome | Actual observation |
|---|---|---|
| Original preservation | Baseline hash remains unchanged | [Insert] |
| Guided embedding | Separate valid BMP generated | [Insert] |
| Guided extraction | Source and recovered hashes match | [Insert] |
| Image comparison | Different hashes; possibly equal sizes | [Insert] |
| Visual examination | Little or no visible difference | [Insert] |
| Strings examination | Plaintext may not be visible | [Insert] |
| Guided dictionary recovery | Known password recovered if tool works | [Insert] |
| Independent exercise | Embedding and extraction verified | [Insert] |
| Independent dictionary recovery | Custom password recovered if tool works | [Insert] |

The exercise is limited to one authorized carrier, controlled text payloads and small wordlists. It does not establish detection rates across other formats or steganographic algorithms. Visual inspection, hashes and strings are not independently sufficient to identify concealed content in an unknown file. A known original and successful extraction provide stronger corroboration. Tool availability, carrier capacity and format support may affect results. Actual errors or deviations: [Insert details, or state none observed only if confirmed].

## 14. Recommendations and conclusion

Organizations should apply proportionate data loss prevention, file monitoring, security awareness and authorized forensic analysis to address covert data transfer risks. Investigators should preserve original evidence, maintain contemporaneous handling records, work on separate outputs, use cryptographic hashes and corroborate observations with multiple techniques. Sensitive information should be protected using approved encryption and strong unique credentials; concealment alone is not a substitute for confidentiality controls.

The laboratory demonstrates the principles of image steganography and a repeatable methodology for investigating concealed data. The expected conclusion is that a BMP can carry hidden information while retaining a similar visual appearance, that binary changes can be established through comparison, and that recovered evidence can be validated through SHA-256 and direct content comparison. Controlled dictionary recovery illustrates the risk of predictable passphrases when the tested candidate list contains the correct value.

**Final investigation disposition:** [Confirm which objectives were achieved using actual evidence, whether the original hash remained unchanged, whether both extractions matched their sources, and whether each dictionary test succeeded or was documented as a failure.]

## 15. Evidence inventory and submission checklist

| ID | Evidence | Repository path |
|---|---|---|
| E01 | Original carrier | `original/tower_original_image_for_lab.bmp` |
| E02 | Guided secret | `secret.txt` |
| E03 | Guided stego image | `tower_stego_lab4.bmp` |
| E04 | Guided extracted evidence | `extracted/extracted_secret.txt` |
| E05 | Guided wordlist | `lab4_wordlist.txt` |
| E06 | Guided dictionary recovery (if successful) | `recovered/stegseek_secret.txt` |
| E07 | Independent note | `independent/sharon_omowumi_hidden_note.txt` |
| E08 | Independent stego image | `independent/sharon_stego_lab4.bmp` |
| E09 | Independent extracted note | `independent/extracted_hidden_note.txt` |
| E10 | Custom wordlist | `independent/custom_wordlist.txt` |
| E11 | Independent dictionary recovery (if successful) | `independent/recovered_hidden_note.txt` |
| E12 | Hash manifest and individual hashes | `hashes/` |
| E13 | Analysis outputs and error logs | `analysis/` |
| E14 | Screenshots | `screenshots/` |
| E15 | Professional PDF report | `report/Sharon_Omowumi_ICDFA_Lab4_Report.pdf` |

```text
icdfa-lab4-steganography-forensic-analysis/
├── README.md
├── secret.txt
├── tower_stego_lab4.bmp
├── lab4_wordlist.txt
├── original/
├── extracted/
├── recovered/
├── independent/
├── hashes/
├── analysis/
├── screenshots/
└── report/
```

```bash
tree -h
```

**Figure 19 — Final project structure:** ![Insert screenshot](screenshots/19_project_structure.png)

### Submission checklist

- [ ] Module 8 review and environment evidence included.
- [ ] Original authorized carrier and baseline hash included, subject to redistribution permission.
- [ ] Guided secret, stego image and extracted evidence included.
- [ ] Hash manifest and actual verification results included.
- [ ] Size, hexadecimal, binary, strings and visual comparisons documented.
- [ ] Guided wordlist and recovery result or documented failure included.
- [ ] Independent note, stego image, extraction, hashes and custom wordlist included.
- [ ] All 19 screenshot placeholders replaced with actual evidence.
- [ ] All result placeholders completed and commands reconciled with actual execution.
- [ ] Professional PDF report exported and placed in `report/` (required separately by the lab).
- [ ] Repository access confirmed for the examiner; no unrelated sensitive data exposed.
- [ ] Practical demonstration prepared and GitHub link submitted through ICDFA portal.

For demonstration, be prepared to explain LSB substitution, show the preserved carrier hash, repeat extraction into a fresh output filename, compare the recovered file with its source and explain the controlled dictionary result.

## 16. References

1. ICDFA, WADF202 Module 8 — Steganography and Hidden Data Analysis, course learning materials. [Student portal](https://campus.icdfa.edu.ng/student/dashboard).
2. ICDFA, [Lab 4 — Steganography and Hidden Data Detection](https://campus.icdfa.edu.ng/student/lab?id=171).
3. Steghide, [Project documentation](https://steghide.sourceforge.net/documentation.php).
4. StegSeek, [Project documentation and usage](https://github.com/RickdeJager/stegseek).
5. NIST, [FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final).
6. GNU, [Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html).
7. GNU, [Diffutils manual](https://www.gnu.org/software/diffutils/manual/).
8. Local tool documentation: `man steghide`, `man xxd`, `man strings`, `man sha256sum`.

---

**Prepared by:** Sharon Omowumi  
**Purpose:** ICDFA WADF202 authorized academic assessment  
**Submission date:** 23 December 2026
