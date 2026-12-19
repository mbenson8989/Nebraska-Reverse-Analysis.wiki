# Dixon County Election Analysis 2026

*Dixon County, Nebraska — 2026 General Election Data Analysis*

**PRELIMINARY — UNOFFICIAL 2026 RESULTS (final = false) — PENDING COUNTY RESPONSE**

*Prepared for general readers · December 18, 2026 · Dixon County only*

> **How to read the numbers in this report**
>
> - **Unofficial.** Every 2026 figure comes from a preliminary results export. The file's own header says final = false. Unofficial figures are marked with an asterisk (\*). Final figures could differ.
> - **Style-level totals only.** The export gives vote totals for each ballot style. A ballot style is one version of the ballot. The export does **not** give a ballot-level record.
> - **Not a cast vote record (CVR).** A cast vote record is a ballot-by-ballot list of how each ballot was marked. Dixon County's export is not a CVR.
> - **No voter information.** No voter IDs or individual voter names exist in the Dixon export.
> - **Items to check.** Patterns in this report are documented items to check against county records. They are not proof of wrongdoing by anyone.

---

## 1. Executive Summary

Dixon County's unofficial 2026 general election results list 2,355\* ballots cast across 10 precincts. Inside that data, 17 ballot-style numbers (1492\*–1508\*) are credited with 0 ballots, yet they still carry votes. Those votes are all on one contest: Initiative Measure 442. Each of these 17 "shell" styles lines up, one to one, with a regular ballot style that does have ballots. Those 17 regular styles hold 634\* ballots across 5 precincts (48, 62, 79, 91 and 101), which is 26.9% of all ballots cast in the county. For every one of the 17 pairs, the number of Initiative 442 vote positions on the shell equals the number of ballots on the regular style. The 634\* ballots fall into two voting profiles: a Democratic Block of 6 styles and 221\* ballots, and a Republican Block of 11 styles and 413\* ballots. In both blocks, voters mostly filled in the top races and the ballot measures, and left more middle-of-ballot races blank. The county's ballot-setup records are needed to explain why Initiative 442 votes for these 634\* ballots were recorded under 17 separate style numbers that show 0 ballots. That is why county verification is needed.

---

## 2. Methodology and Why This Compiled Report Is Necessary

### 2.1 The raw source material

Dixon County's results came as **11 scanned PDF files** (`upload_A` through `upload_K`). Together they hold **1,536 pages**. Each page is a scanned image of printed machine output from the county's election results export.

The pages are broken up. The file names do not follow the order of the contests. Some pages are rotated. The printout repeats the same contests for each precinct and each reporting group. It lists results contest by contest, then precinct by precinct, then ballot style by ballot style. A reader who opens these files sees dense tables split across many pages, with no index and no summary. Auditing 1,536 pages of fragmented tables by hand is not practical for a general reader.

| Raw file | Pages |
|---|---|
| upload_A_138p.pdf | 138 |
| upload_B_171p.pdf | 171 |
| upload_C.pdf | 163 |
| upload_D.pdf | 130 |
| upload_E.pdf | 166 |
| upload_F.pdf | 158 |
| upload_G.pdf | 172 |
| upload_H.pdf | 86 |
| upload_I.pdf | 132 |
| upload_J.pdf | 114 |
| upload_K.pdf | 106 |
| **Total (11 files)** | **1,536** |

### 2.2 How the data was assembled

1. **Put the pages in order.** The 11 files were arranged into the order the contests actually appear in (contests 1 through 74).
2. **Read the pages.** Because the pages are images, the text was read by optical character recognition (OCR), which turns a picture of text into readable text. Pages that OCR read poorly were checked by eye.
3. **Build a structured data set.** Every vote line was recorded with its contest, candidate or choice, precinct, and ballot style. This became the structured data model.
4. **Build the audit workbook.** The same data was organized into a 38-tab audit workbook. It holds the precinct, ballot-style, contest and candidate tables, plus the analysis tabs used in this report.

### 2.3 How the numbers were checked

Every number in this report was checked by **two independent passes**:

- **Pass 1** read the structured data model.
- **Pass 2** read the 38-tab audit workbook, opened read-only.

The two passes agreed on every figure used here, with **0 mismatches**. Both passes come from the same printed county export. So this check catches reading and transcription errors. It is not a separate official source.

### 2.4 What this data can and cannot show

**It can show:**

- How many ballots were counted under each ballot style in each precinct.
- How those ballots voted, in total, on each contest on that style.
- How many vote positions were left blank (undervotes) or marked more than once (overvotes) on each contest and style.

**It cannot show:**

- How any single ballot was marked. Style totals cannot show which choices appeared together on the same ballot.
- Who cast any ballot, or where any ballot came from. No voter IDs or names exist in the export.
- When, in what order, or by what setting any style number was created. That needs the county's election-setup records and machine logs.

### 2.5 Terms used in this report

| Term | Plain meaning |
|---|---|
| **Ballot style** | One version of the ballot. It lists the contests that apply to one combination of districts (for example, a township plus its school district). Each style has an ID number. |
| **Style ID** | The number that identifies a ballot style in the export. |
| **Style total (aggregate style total)** | The votes counted under one style ID. It is a total for a group of ballots, not a record of one ballot. |
| **Shell style (ghost shell)** | A style ID that the precinct listing credits with 0 ballots, but that still carries votes. In Dixon, the 17 shells (1492\*–1508\*) carry votes on contest 74 (Initiative 442) only. |
| **Paired regular style** | A regular style with ballots that has no Initiative 442 rows of its own. Its Initiative 442 votes are recorded under one shell. |
| **Shell-paired ballot** | A ballot counted under one of the 17 paired regular styles. There are 634\* of them. |
| **Undervote** | A vote position left blank. The voter did not choose anyone or anything for that contest. |
| **Overvote** | A contest marked more times than allowed. It is not counted for any choice. |
| **Skip rate** | Undervotes divided by the ballots on that style, shown as a percentage. |
| **Cast vote record (CVR)** | A ballot-by-ballot record of how each ballot was marked. The Dixon export is not a CVR. |
| **Block** | A group of styles whose totals show a similar voting profile. Here, "Democratic Block" and "Republican Block" are labels for style groups. They do not describe any individual voter. |

---

## 3. The 17 Shell Ballot Style IDs (1492\*–1508\*) and How They Pair

### 3.1 What the export shows

The precinct listings name 86 style IDs (1423\*–1508\*). Of these, 69 are regular style IDs (1423\*–1491\*), and 62 of those regular styles have ballots. 24 style IDs show 0 ballots:

- **7 regular styles** listed but unused (1444, 1447, 1449, 1458, 1459, 1479, 1485). These have rows for 32–33 contests each, and every value is 0.
- **17 shell styles** (1492\*–1508\*). These have rows for contest 74 (Initiative 442) only, with votes recorded.

The 17 shells together hold **497\* For, 102\* Against, 1\* overvote and 34\* undervotes** on Initiative 442. That is **634\*** vote positions. The 17 paired regular styles hold **634\*** ballots.

### 3.2 The pairing

| Paired regular style | Precinct | Ballots\* | Shell style | Shell ballots credited\* | Shell Initiative 442 positions\* |
|---|---|---|---|---|---|
| 1430 | 48 Concord/Dixon/Clark | 61 | 1492 | 0 | 61 |
| 1431 | 48 Concord/Dixon/Clark | 1 | 1493 | 0 | 1 |
| 1432 | 48 Concord/Dixon/Clark | 14 | 1494 | 0 | 14 |
| 1433 | 48 Concord/Dixon/Clark | 46 | 1495 | 0 | 46 |
| 1434 | 48 Concord/Dixon/Clark | 8 | 1496 | 0 | 8 |
| 1435 | 48 Concord/Dixon/Clark | 31 | 1497 | 0 | 31 |
| 1436 | 48 Concord/Dixon/Clark | 5 | 1498 | 0 | 5 |
| 1437 | 48 Concord/Dixon/Clark | 3 | 1499 | 0 | 3 |
| 1446 | 62 Daily/Hooker/Newcastle | 35 | 1500 | 0 | 35 |
| 1450 | 62 Daily/Hooker/Newcastle | 124 | 1501 | 0 | 124 |
| 1457 | 79 Springbank | 160 | 1502 | 0 | 160 |
| 1465 | 91 Galena/Silvercreek | 68 | 1503 | 0 | 68 |
| 1466 | 91 Galena/Silvercreek | 12 | 1504 | 0 | 12 |
| 1467 | 91 Galena/Silvercreek | 31 | 1505 | 0 | 31 |
| 1468 | 91 Galena/Silvercreek | 9 | 1506 | 0 | 9 |
| 1475 | 101 Ottercreek | 11 | 1507 | 0 | 11 |
| 1476 | 101 Ottercreek | 15 | 1508 | 0 | 15 |
| **Total** | **5 precincts** | **634** | **17 shells** | **0** | **634** |

The pairing rests on three checks, and all three hold for every pair:

- None of the 17 paired regular styles has Initiative 442 rows of its own.
- Each shell has rows for Initiative 442 only.
- Each shell is listed in the same precinct as its paired style, and the shell's Initiative 442 positions equal the paired style's ballots.

### 3.3 Which local areas the paired styles cover

The paired styles follow township and village lines:

- **Precinct 48:** the paired styles 1430\*–1437\* (169\* ballots) are exactly the Concord Township styles. The unpaired styles 1438\*–1441\* (55\* ballots) are the Clark Township styles.
- **Precinct 91:** the paired styles 1465\*–1468\* (120\* ballots) are exactly the Galena Township styles. The unpaired styles 1469\*–1472\* (63\* ballots) are the Silvercreek Township styles.
- **Precincts 62, 79 and 101:** the paired styles are the styles that also carry a village contest: Village of Maskell (1446\*), Village of Newcastle (1450\*), Village of Allen (1457\*) and Village of Waterbury (1475\*, 1476\*).

These are observations about which contests appear on which styles. They are items to check. They do not show why the shells exist.

### 3.4 A question raised about the shell IDs

One explanation offered for review is this: the 17 shell IDs were not numbers assigned to registered Dixon County voters; a real pre-printed ballot tied to an actual voter would carry that voter's link from the start; and here, placeholder shell IDs appear beside ballots with no tie to the county voter file in the export, and were accepted anyway.

This report records that explanation as a **question to check**, not as a finding. The export alone cannot confirm or rule it out, for the reasons in the box below.

> **THIN-EVIDENCE FLAG — What a style ID is**
>
> In election-system results exports of this kind, a ballot-style ID is a code for a **combination of contests** on a ballot. It is **not** an individual voter ID, and it is not tied to one voter.
>
> The Dixon export contains only style-level totals. It has no individual ballot images, no cast vote record, no scanner logs, and no link to the voter file.
>
> So the export alone **cannot confirm how or why** style IDs 1492\*–1508\* were created or paired with the 17 regular styles. It also cannot show whether any ballot was or was not tied to a registered voter. Answering that needs the county's election-definition (ballot-setup) files and scanner logs.

---

## 4. Precinct Breakdown

The 17 paired styles sit in 5 of Dixon County's 10 precincts. No paired styles appear in precincts 39, 73, 112, 117 or 122.

| Precinct | Precinct name | Regular style IDs in precinct | Paired shell style IDs | Paired styles | Shell-paired ballots\* | Precinct total ballots\* | Share of precinct ballots |
|---|---|---|---|---|---|---|---|
| 48 | Concord/Dixon/Clark | 1430–1441 | 1492–1499 | 8 | 169 | 224 | 75.4% |
| 62 | Daily/Hooker/Newcastle | 1442–1450 | 1500–1501 | 2 | 159 | 337 | 47.2% |
| 79 | Springbank | 1455–1464 | 1502 | 1 | 160 | 240 | 66.7% |
| 91 | Galena/Silvercreek | 1465–1472 | 1503–1506 | 4 | 120 | 183 | 65.6% |
| 101 | Ottercreek | 1473–1481 | 1507–1508 | 2 | 26 | 110 | 23.6% |
| **Total** | **5 precincts** | | **1492–1508** | **17** | **634** | **1,094** | **58.0%** |

For context, the 634\* shell-paired ballots are **26.9%** of the **2,355\*** ballots cast countywide. The other 1,721\* ballots in the county are on regular styles that are not paired with a shell.

### 4.1 Top-of-ballot votes in the paired styles, by precinct

| Precinct | Paired styles | Ballots\* | Osborn (U.S. Senate) | Walz (Governor) | Slattery (Sec. of State) | Ricketts (U.S. Senate) | Pillen (Governor) | Petersen (Sec. of State) |
|---|---|---|---|---|---|---|---|---|
| 48 | 1430–1437 | 169 | 36 | 39 | 39 | 104 | 110 | 107 |
| 62 | 1446, 1450 | 159 | 39 | 46 | 42 | 94 | 98 | 102 |
| 79 | 1457 | 160 | 24 | 26 | 26 | 113 | 110 | 115 |
| 91 | 1465–1468 | 120 | 20 | 21 | 13 | 91 | 89 | 93 |
| 101 | 1475, 1476 | 26 | 1 | 4 | 3 | 19 | 18 | 16 |
| **All** | **17 styles** | **634** | **120** | **136** | **123** | **421** | **425** | **433** |

Other candidates, write-ins, overvotes and undervotes are not shown, so each row's votes do not add up to its ballot count.

---

## 5. Inside the 634\* Ballots: Two Voting Profiles and the Down-Ballot Pattern

### 5.1 The two blocks

The 17 paired styles were grouped by their voting profile on three top races and one down-ballot race:

- **Democratic top-three average:** the average share of the style's ballots voting for Osborn (U.S. Senate), Walz (Governor) and Slattery (Secretary of State).
- **Republican top-three average:** the same average for Ricketts, Pillen and Petersen.
- **Jones skip rate:** the share of the style's ballots that left the State Board of Education District 6 race (Sherry Jones vs. Grady Erickson) blank.

| Style | Precinct | Ballots\* | Democratic top-three avg | Republican top-three avg | Jones skip rate | Block |
|---|---|---|---|---|---|---|
| 1430 | 48 | 61 | 29.5% | 54.6% | 21.3% | Democratic Block |
| 1432 | 48 | 14 | 28.6% | 66.7% | 14.3% | Democratic Block |
| 1434 | 48 | 8 | 25.0% | 45.8% | 37.5% | Democratic Block |
| 1436 | 48 | 5 | 80.0% | 0.0% | 40.0% | Democratic Block |
| 1450 | 62 | 124 | 29.3% | 57.5% | 21.8% | Democratic Block |
| 1468 | 91 | 9 | 37.0% | 55.6% | 22.2% | Democratic Block |
| 1431 | 48 | 1 | 0.0% | 100.0% | 0.0% | Republican Block |
| 1433 | 48 | 46 | 19.6% | 71.7% | 10.9% | Republican Block |
| 1435 | 48 | 31 | 3.2% | 76.3% | 9.7% | Republican Block |
| 1437 | 48 | 3 | 0.0% | 100.0% | 0.0% | Republican Block |
| 1446 | 62 | 35 | 17.1% | 76.2% | 5.7% | Republican Block |
| 1457 | 79 | 160 | 15.8% | 70.4% | 14.4% | Republican Block |
| 1465 | 91 | 68 | 12.7% | 79.4% | 23.5% | Republican Block |
| 1466 | 91 | 12 | 16.7% | 61.1% | 8.3% | Republican Block |
| 1467 | 91 | 31 | 12.9% | 79.6% | 12.9% | Republican Block |
| 1475 | 101 | 11 | 15.2% | 63.6% | 18.2% | Republican Block |
| 1476 | 101 | 15 | 6.7% | 71.1% | 26.7% | Republican Block |

| Block | Styles | Ballots\* | Share of 634\* | Democratic top-three avg (weighted) | Republican top-three avg (weighted) | Jones skip rate (weighted) |
|---|---|---|---|---|---|---|
| Democratic Block | 6 | 221 | 34.9% | 30.6% | 55.5% | 22.2% |
| Republican Block | 11 | 413 | 65.1% | 14.2% | 73.5% | 14.5% |
| All shell-paired | 17 | 634 | 100.0% | 19.9% | 67.2% | 17.2% |

The two blocks do not overlap. Together they cover all 17 styles and all 634\* ballots. Small styles can swing sharply with one or two ballots: 1431\* has 1 ballot, 1437\* has 3, 1436\* has 5, 1434\* has 8, and 1468\* has 9.

![Three bar charts by style ID: Democratic top-three average, Republican top-three average, and Jones skip rate. Hatched bars are Democratic Block styles; solid bars are Republican Block styles. Preliminary style totals.](634_pattern_charts_preview.png)

### 5.2 Top, middle and ballot measures

Both blocks follow the same general shape. The top races were mostly filled in. Middle-of-ballot races were left blank more often. The ballot measures were mostly filled in again.

| Part of the ballot | Democratic Block (221\* ballots) | Republican Block (413\* ballots) |
|---|---|---|
| **Top races filled in** (U.S. Senate, Governor, Secretary of State) | 95.0%–98.2% | 95.4%–98.3% |
| **Middle races left blank:** Legislature District 40 | 25.8% | 20.6% |
| **Middle races left blank:** State Board of Education District 6 | 22.2% | 14.5% |
| **Middle races left blank:** judicial retention questions | 27.6%–28.5% | 20.6%–21.8% |
| **Ballot measures filled in** (Amendment 1, Initiatives 440, 441, 442) | 94.1%–94.6% | 93.9%–96.6% |

"Filled in" means the share of ballots with a counted or overvoted choice on that contest. Undervotes run higher in the Democratic Block than in the Republican Block on the middle races.

### 5.3 Compared with the other 1,721\* ballots

Across the whole county, the 634\* shell-paired ballots look similar to the other 1,721\* ballots on the top races. Osborn received 18.9% of the 634\* and 21.2% of the 1,721\*. Walz received 21.5% and 21.9%.

On ballot measures, the 634\* voted For less often on Amendment 1 (12.0% vs. 17.0% of ballots), Initiative 440 (40.5% vs. 46.7%) and Initiative 441 (39.7% vs. 48.2%). Initiative 442 was close (78.4% vs. 79.5% For).

When the comparison is limited to the same five precincts, most of these gaps shrink. The plain reading from the working analysis is that, across the county, the 634\* differ mostly because of **where** they are (which precincts and ballot faces), not because of how their voters marked the top races.

### 5.4 Styles that stand out by more than 15 points

A separate check compared each of the 17 styles with the other 16 styles combined, contest by contest. It flagged every case where a style's share differed by more than 15 percentage points. These flags are items to check, not findings.

- **430 flags** in total: 306 on candidate or measure choices and 124 on undervotes. 185 are in the Democratic Block and 245 in the Republican Block.
- **Small styles drive most flags.** 278 of the 430 flags are on the five styles with 9 or fewer ballots (1431\*, 1434\*, 1436\*, 1437\*, 1468\*). On a style with a few ballots, one ballot can move a percentage a long way.
- **Larger styles have few flags.** Only 75 flags fall on the eight styles with 31 or more ballots. The largest style, 1457\* (160\* ballots), has 0 flags.

> **THIN-EVIDENCE FLAG — Style groups are not individual ballots**
>
> A block label describes the totals of a style. It does not say how any one ballot in that style was marked. Undervote rates show how many vote positions were blank. They cannot show that the same ballots skipped every middle race. Confirming that would need ballot images or a cast vote record.

---

## 6. Tabulator Behavior: "Not Performing to Spec"

### 6.1 The question

A tabulator is the machine that scans ballots and counts votes. Election tabulators are set up with an election definition. That definition lists the ballot styles, precincts and contests for that election. A ballot whose style is not part of that setup should not be counted as a normal ballot.

The question raised for review is whether Dixon County's tabulator was **not performing to spec**. In plain words: whether a configuration or acceptance gap existed that should never have existed. The concern raised is that the machine is configured to reject ballots that do not come from the county's registered voter file, yet the export shows votes recorded under 17 style IDs credited with 0 ballots.

This report uses "not performing to spec" rather than "broken." The point is a possible setup or configuration gap, not a claim that the machine failed.

### 6.2 What the export shows

- 17 style IDs (1492\*–1508\*) are credited with 0 ballots but carry Initiative 442 votes.
- Those 17 IDs sit outside the regular style range (1423\*–1491\*), in a separate block of numbers after it.
- Each shell's Initiative 442 positions match one regular style's ballot count exactly.

These are facts about how the results were recorded. They do not, by themselves, show what the tabulator was configured to accept or reject.

> **THIN-EVIDENCE FLAG — Tabulator configuration**
>
> Confirming the exact tabulator configuration, rejection settings and acceptance behavior needs records that are **not** in the 1,536-page results export:
>
> - the county's election-definition file (the setup that defines ballot styles),
> - the logic-and-accuracy (L&A) test records, which show the machine was tested before the election,
> - the tabulator event logs.
>
> Until those records are reviewed, the export cannot show whether any setting was outside specification.

---

## 7. Initiative Measure 442 Votes and a Working Theory

### 7.1 Countywide results

| Initiative Measure 442 | Countywide\* | Share of ballots cast |
|---|---|---|
| Ballots cast | 2,355 | |
| For | 1,866 | 79.2% |
| Against | 393 | 16.7% |
| Undervotes | 90 | 3.8% |
| Overvotes | 6 | 0.3% |

For received 82.6% of valid votes (For plus Against). The margin was 1,473\* votes For.

### 7.2 Initiative 442 on the 634\* shell-paired ballots

All Initiative 442 votes for the 634\* shell-paired ballots are recorded on the 17 shells (1492\*–1508\*).

| Group | Ballots\* | For\* | Against\* | Overvotes\* | Undervotes\* | For, share of ballots |
|---|---|---|---|---|---|---|
| Democratic Block | 221 | 164 | 43 | 1 | 13 | 74.2% |
| Republican Block | 413 | 333 | 59 | 0 | 21 | 80.6% |
| All 17 shell-paired styles | 634 | 497 | 102 | 1 | 34 | 78.4% |
| Other 1,721 ballots | 1,721 | 1,369 | 291 | 5 | 56 | 79.5% |
| **Countywide** | **2,355** | **1,866** | **393** | **6** | **90** | **79.2%** |

Both blocks voted strongly For on Initiative 442.

### 7.3 Where these ballots came from

One explanation offered for review is that the ballots behind these shell-recorded Initiative 442 votes came from outside Dixon County.

This report does **not** treat that as a finding. The export does not show where any ballot came from. It is also stated plainly that **we do not know whether these votes belong to specific voters**. No voter IDs or individual voter names exist in the Dixon export.

> **WORKING THEORY — NOT A PROVEN FINDING**
>
> **The duplicate / low-propensity-voter theory.** One theory to test is that some ballots could be duplicates, or could be tied to low-propensity voters. A low-propensity voter is a registered voter who rarely votes.
>
> This is a **hypothesis to test**, not a proven fact. The way to test it is to compare the county's absentee and pollbook records, and ballot-level records, against the shell-paired styles. A pollbook is the list used to record who was issued or returned a ballot.

> **THIN-EVIDENCE FLAG — Origin of the ballots**
>
> The aggregate export alone **cannot establish** whether any ballot came from inside or outside Dixon County. It also cannot establish whether any ballot came from a duplicate or a low-propensity voter.
>
> Testing that theory needs the county's pollbook and absentee records and ballot-level records. None of these are in the results export.

---

## 8. Summary of Thin-Evidence Areas and What Records Are Needed

| Observation or theory | What the 1,536-page export directly verifies | Where evidence is thin | County record that would resolve it |
|---|---|---|---|
| 17 shell styles (1492\*–1508\*) carry Initiative 442 votes but show 0 ballots | Yes. Each shell has contest 74 rows only, and its positions match one paired style's ballots (634\* = 634\*). | Why the shells exist and how they were created | Election-definition (ballot-setup) files |
| Shell IDs described as placeholders not tied to registered voters | No. Style IDs are contest-combination codes, not voter IDs. The export has no voter link. | How or why 1492\*–1508\* were created or paired | Ballot-setup files and scanner logs |
| Paired styles follow township and village lines | Yes, based on which contests appear on which styles. | Why these areas differ from their neighbors | Ballot-setup files and district maps |
| Two voting profiles inside the 634\* | Yes, as style totals. | How individual ballots were marked | Ballot images or cast vote record |
| Tabulator "not performing to spec" | Only that votes appear under 0-ballot style IDs. | Configuration, rejection settings, acceptance behavior | Election-definition file, L&A test records, tabulator event logs |
| Shell-recorded 442 ballots came from outside the county | No. The export has no origin information. | Geographic origin of any ballot | Pollbook and absentee records, ballot-level records |
| Duplicate / low-propensity-voter theory | No. This is a theory only. | Whether any ballot was a duplicate or tied to a low-propensity voter | Pollbook and absentee records, ballot-level records |

---

## 9. Next Steps and Pending County Response

Further information is being requested from the Dixon County clerk's office and the Dixon County Attorney. The records that would help answer the open questions are listed in Section 8. They include the ballot-setup files, scanner and tabulator logs, logic-and-accuracy test records, and pollbook and absentee records.

Final findings are pending the county's response. Until then, the patterns in this report remain items to check.

---

*PRELIMINARY — UNOFFICIAL 2026 RESULTS (final = false) — PENDING COUNTY RESPONSE. Dixon County only. 2026 figures are unofficial (final = false) and marked \*. Style-level aggregate totals only, not a cast vote record. No voter IDs or individual voter names exist in the Dixon export.*
