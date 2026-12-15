# Day 2 Notes: OverTheWire Bandit (Levels 6 → 12) & Analytical Thinking

## 1. OverTheWire Bandit (Levels 6 → 12)

| Level | Core Concept | Command(s) Used | Security & CLI Takeaway |
| :--- | :--- | :--- | :--- |
| **6 → 7** | Global Ownership Search & `stderr` Redirection | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Searching from root (`/`) across the entire filesystem by owner, group, and byte size while discarding `Permission denied` noise (`2>/dev/null` — note the leading `/` for the root device file). |
| **7 → 8** | Line-Oriented Pattern Search | `grep "millionth" data.txt` | `grep` is line-oriented: when a line matches the pattern, it prints the entire line (keyword + adjacent password). Essential for filtering massive logs or wordlists. |
| **8 → 9** | Sorting & Isolating Unique Lines | `sort data.txt \| uniq -u` | `uniq` only detects adjacent duplicate lines. Piping `sort` first groups identical lines together so `uniq -u` isolates the single unique entry. |
| **9 → 10** | Extracting Printable Strings from Binary Files | `strings data.txt \| grep "==="` | `strings` pulls sequences of printable ASCII characters out of mixed binary/data files without dumping raw control bytes that could scramble terminal output. |
| **10 → 11** | Base64 Decoding | `base64 -d data.txt` | Base64 is an encoding scheme (not encryption) used to safely transmit binary/text data. Always pass `-d` to decode rather than re-encode. |
| **11 → 12** | Substitution Cipher / ROT13 Translation | `cat data.txt \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` | `tr` translates or shifts characters across sets. ROT13 shifts letters by 13 positions and is its own inverse across the 26-letter alphabet. |

---

## 2. The 4-Step Security Analyst Thought Process

Before running commands in any CTF, audit, or incident investigation, break the task down systematically:

1. **Extract Every Constraint:** Pull every explicit property from the goal (search scope, file owner/group, exact byte size, encoding format, or delimiter).
2. **Map Constraints to the Right Tool:** Match the problem to the right utility (`find` for metadata, `grep` for text lines, `strings` for binary files, `base64`/`tr` for decoding) and verify flags with `--help` or `man`.
3. **Anticipate System Noise:** Predict what will clutter the output—such as `Permission denied` errors on `/`, unsorted duplicates, or binary garbage.
4. **Isolate the Signal:** Chain pipes (`|`) and stream redirection (`2>/dev/null`) so only the exact target data prints cleanly on screen.