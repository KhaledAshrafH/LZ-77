<div align="center">

<img src="LZ-77-cover-rounded.png" alt="LZ-77 Compression cover" width="100%" />

# LZ-77 Compression

**Lempel–Ziv 77 in Java: greedy longest-match parsing into ⟨offset, length, next symbol⟩ tags, a tag decoder, and a bit-level size report.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/lempel-ziv-77"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/LZ-77/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**LZ-77** (Abraham Lempel and Jacob Ziv, 1977) is the dictionary method behind DEFLATE, and so behind ZIP, gzip and PNG. It needs no separate dictionary: the text that has already been encoded *is* the dictionary. At every step the encoder looks back for the **longest earlier copy** of the upcoming symbols and replaces it with a short reference, a **tag**:

```text
⟨ offset, length, next symbol ⟩
   offset  how many positions to step back to the start of the copy
   length  how many symbols to copy (0 = no match, a literal)
   next    the first symbol after the copy, sent as-is
```

This Java program implements both directions: it parses a text file into tags, prints the phrases it found, computes how many bits the tags need, and rebuilds the original text from a list of tags. It was written as a two-person university project (the team is listed in [`Names.txt`](Names.txt)).

## ✨ Highlights

- **Greedy longest-match parsing**: the current phrase grows one symbol at a time while it still occurs in the already-encoded text (`String.indexOf` over the history). The first symbol that breaks the match becomes the tag's *next symbol*.
- **Search over the whole history**: there is no fixed window size, so a match can point back to any earlier position. In a 35 KB licence text, one tag points 35,039 symbols back.
- **Literals for free**: a symbol never seen before is sent as `⟨0,0,c⟩`.
- **Variable-width size report**: the compressed size is `tags × (bits(max offset) + bits(max length) + 8)`. Field widths come from the largest values that actually occur, so short texts get narrow tags and long texts wide ones.
- **Tag decoder**: rebuilds the text by copying `length` symbols from `offset` positions back, then appending the next symbol. Offsets and lengths may have any number of digits.
- **Console menu**: `1` compresses `Compression/file.txt`, `2` decompresses tags typed by the user, `3` exits. Results are also written to `Compression/fileCompressed.txt` and `DeCompression/file.txt`.

## 🧠 How It Works

```mermaid
flowchart LR
    A["Read the next symbol c<br/>phrase = phrase + c"] --> B{"Does phrase occur<br/>in the history?"}
    B -- yes --> A
    B -- no --> C["Emit ⟨offset, length, c⟩<br/>length = phrase length − 1"]
    C --> D["Append phrase to the history<br/>and start a new phrase"]
    D --> A
```

### Worked example: decoding the textbook string

These are the tags for the classic exercise string `ABAABABAABBBBBBBBBBBBA`. The tags and the result are from a real run of option **2**; the middle columns show what the decoder does with each tag.

| # | Tag | Copy from | Copied | + next | Text so far |
|:-:|:-:|:-:|:-:|:-:|---|
| 1 | `<0,0,A>` | – | – | `A` | `A` |
| 2 | `<0,0,B>` | – | – | `B` | `AB` |
| 3 | `<2,1,A>` | 2 back | `A` | `A` | `ABAA` |
| 4 | `<3,2,B>` | 3 back | `BA` | `B` | `ABAABAB` |
| 5 | `<5,3,B>` | 5 back | `AAB` | `B` | `ABAABABAABB` |
| 6 | `<2,2,B>` | 2 back | `BB` | `B` | `ABAABABAABBBBB` |
| 7 | `<5,5,B>` | 5 back | `BBBBB` | `B` | `ABAABABAABBBBBBBBBBB` |
| 8 | `<1,1,A>` | 1 back | `B` | `A` | `ABAABABAABBBBBBBBBBBBA` |

The eight phrases `A B AA BAB AABB BBB BBBBBB BA` are exactly the **Parts** line that option 1 prints for this string. The largest offset is 5 (3 bits) and the largest length is 5 (3 bits), so each tag costs 3 + 3 + 8 = 14 bits: **8 × 14 = 112 bits instead of 22 × 8 = 176**.

```text
------------------------
| Decompression System |
------------------------
Enter Number of tags : Enter the tags in this form : <1,1,A>..
        Tags
       ------
       <0,0,A>
       <0,0,B>
       <2,1,A>
       <3,2,B>
       <5,3,B>
       <2,2,B>
       <5,5,B>
       <1,1,A>

Decompressed Text : ABAABABAABBBBBBBBBBBBA
```

## 🖥️ Sample Run: Compression

Option **1** on the repository's own input, [`Compression/file.txt`](Compression/file.txt) (107 symbols):

```text
----------------------
| Compression System |
----------------------
        Tags
       ------
      <0,0,"A">
      <0,0,"B">
      <2,1,"A">
      <3,2,"B">
      <5,3,"B">
      <2,2,"B">
      <5,5,"B">
      <16,3,"B">
      <9,8,"A">
      <29,4,"B">
      <35,7,"A">
      <17,5,"B">
      <44,3,"A">
      <10,6,"B">
      <54,12,"B">
      <16,16,"B">
      <13,13,"B">

        Parts
       -------
A B AA BAB AABB BBB BBBBBB BABB BBBBBBABA BABAB ABABAABA BABABB ABBA BABABBB BBBBBBBBBBBBB BBBBBBBBBBBBBBBBB BBBBBBBBBBBBBB

     Compare Size
    --------------
Original Size = 856 Bits
Compressed Size = 323 Bits
```

Offsets reach 54 (6 bits) and lengths 16 (5 bits), so each tag is 6 + 5 + 8 = 19 bits: 17 tags × 19 = **323 bits, 37.7 % of the original (2.65× smaller)**. Decoding these 17 tags gives back the 107 input symbols exactly.

## 📊 Results

Sizes are the program's own **Compare Size** output. Each set of tags was also decoded independently and compared with the input: the text matches, apart from the final tag's next symbol described in the Roadmap.

| Input | Symbols | Tags | Max offset / length | Bits per tag | Original → compressed | Ratio |
|---|--:|--:|:-:|:-:|--:|--:|
| Textbook string `ABAABABAABBBBBBBBBBBBA` | 22 | 8 | 5 / 5 | 14 | 176 → 112 | 63.6 % |
| `Compression/file.txt` | 107 | 17 | 54 / 16 | 19 | 856 → 323 | **37.7 %** |
| `Names.txt` (two names and IDs) | 89 | 43 | 60 / 13 | 18 | 712 → 774 | 108.7 % |
| MIT licence text (`LICENSE.md`) | 1,077 | 347 | 957 / 15 | 22 | 8,616 → 7,634 | 88.6 % |
| Apache 2.0 licence text | 11,358 | 1,755 | 11,252 / 196 | 30 | 90,864 → 52,650 | 57.9 % |
| GNU GPL v3 licence text | 35,149 | 4,989 | 35,039 / 124 | 31 | 281,192 → 154,659 | **55.0 %** |

What the numbers show:

- Repetitive input compresses best: `file.txt` uses long runs of `B`, so 107 symbols fit in 17 tags.
- Short text with few repeats grows: `Names.txt` needs 43 tags of 18 bits for 89 symbols. This is the usual cost of LZ-77 on tiny inputs.
- On real prose the ratio improves with size, from 88.6 % at 1 KB to 55.0 % at 35 KB, because longer texts contain more earlier copies to point back to.
- Each step searches the whole history, so the time grows faster than the input. The 35 KB file still compresses in about 0.5 s (JDK 21, Intel Xeon 2.1 GHz).

For comparison, the sibling project [LZ-78](https://github.com/KhaledAshrafH/LZ-78) needs 60.1 % on the GPL text and 63.9 % on the Apache text (index field sized to the largest index), so LZ-77 compresses both licence texts better.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 8 (javac.source 1.8) |
| **Interface** | Console menu |
| **Build** | NetBeans (Ant) |
| **Concepts** | Lossless dictionary compression, Greedy longest match over the full history, Variable-width tag fields, Back-reference decoding |

## 📁 Project Structure

```text
LZ-77
├── src/lz77/LZ77.java       # compression, decompression and the console menu
├── Compression/file.txt     # input for option 1
├── Names.txt                # team members
├── build.xml, manifest.mf   # NetBeans (Ant) build
└── nbproject/
```

The program also creates `Compression/fileCompressed.txt` (the next-symbol column of the tags) and `DeCompression/file.txt` (the decoded text).

## 🚀 Getting Started

**Prerequisites:** JDK 8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/LZ-77.git
cd LZ-77
mkdir DeCompression
javac -d out src/lz77/LZ77.java
java -cp out lz77.LZ77
```

`mkdir DeCompression` is needed once, because option 2 writes `DeCompression/file.txt` and the folder is not in the repository.

- **1**: compresses `Compression/file.txt`. Put your own text in that file first.
- **2**: enter the number of tags, then the tags separated by spaces, for example `<0,0,A> <0,0,B> <2,1,A> <3,2,B>`. This decodes to `ABAABAB`.
- **3**: exits.

> [!NOTE]
> The file paths in `LZ77.java` use Windows separators (`"Compression\\file.txt"`). On Linux or macOS, switch them to `/` before compiling, for example with GNU sed: `sed -i 's#\\\\#/#g' src/lz77/LZ77.java`.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
