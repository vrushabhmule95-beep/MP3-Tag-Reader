# 🎵 MP3 Tag Reader and Editor

A C-based command-line application to **read and edit MP3 metadata** using **ID3v2.3 tags**.

## 📌 Project Brief

Developed an MP3 Tag Reader and Editor that parses **ID3v2.3 metadata** and allows users to view and modify information such as **title, artist, album, year, content type, and comments**.

## 🛠️ Technologies Used

* **C Programming**
* **File I/O Operations**
* **Pointers**
* **Structures**
* **String Handling**
* **Dynamic Memory Allocation**
* **Command-Line Arguments**
* **Binary File Handling**
* **ID3v2.3 Metadata**

## ✨ Features

* View MP3 metadata
* Edit MP3 metadata
* Supports ID3v2.3 tags
* Command-line interface
* Input validation
* Safe modification of MP3 tag information

## ⚙️ Compilation

Compile the project using GCC:

```bash
gcc *.c -o mp3reader
```

## ▶️ Usage

### View MP3 Metadata

```bash
./mp3reader -v sunny.mp3
```

### Edit Title

```bash
./mp3reader -e -t "My Song" sunny.mp3
```

### Edit Artist

```bash
./mp3reader -e -a "Vrushabh Mule" sunny.mp3
```

### Edit Album

```bash
./mp3reader -e -A "My Album" sunny.mp3
```

### Edit Year

```bash
./mp3reader -e -y "2026" sunny.mp3
```

### Edit Content Type

```bash
./mp3reader -e -m "Rock" sunny.mp3
```

### Edit Comment

```bash
./mp3reader -e -c "My Comment" sunny.mp3
```

## 📋 Command Options

| Option | Description       |
| ------ | ----------------- |
| `-v`   | View MP3 metadata |
| `-e`   | Edit MP3 metadata |
| `-t`   | Edit title        |
| `-a`   | Edit artist       |
| `-A`   | Edit album        |
| `-y`   | Edit year         |
| `-m`   | Edit content type |
| `-c`   | Edit comment      |
| `-h`   | Display help      |

## 🔍 Example Output

```text
Valid ID3 version: 2.3.0

******************** VIEW MENU ********************

Title name      : rohan
Artist name     : anuj
Album           : KAkan
Year            : 2003
Content type    : tollywood
Content type    : yoyo
```

## 🧠 Key Challenges & Learnings

* Understanding the **ID3v2.3 tag structure and frame format**.
* Working with binary MP3 files using **file I/O operations**.
* Handling different byte-order formats and understanding low-level data representation.
* Modifying metadata while maintaining the integrity of the MP3 file.
* Improved understanding of **pointers, structures, memory management, debugging, and error handling**.

## 📂 Project Structure

```text
MP3-Tag-Reader/
│
├── main.c
├── mp.c
├── mp.h
└── README.md
```

## ⚠️ Limitations

* Supports **ID3v2.3** MP3 tags.
* Requires a valid MP3 file containing compatible metadata.
* Metadata editing is limited to the fields implemented by the application.

## 👨‍💻 Author

**Vrushabh Mule**

**Project:** MP3 Tag Reader and Editor using C
