# Documentation Organization Guide

## Welcome

This directory contains comprehensive, automatically-generated documentation for the **alveo_u25_notes** repository. This README explains how the documentation is organized and how to navigate it effectively.

## Quick Start

**New to this repository?** Start here:

1. Read [index.md](./index.md) - Main navigation hub
2. Browse [comprehensive_book.md](./comprehensive_book.md) - Complete documentation in one file
3. Search [keywords.md](./keywords.md) - Find specific topics
4. Check [verification_report.md](./verification_report.md) - Quality assurance details

## Directory Structure

```
docs/
├── README.md                        # This file
├── manifest.json                    # Repository metadata
├── index.md                         # Main navigation index
├── keywords.md                      # Global keyword index (A-Z)
├── comprehensive_book.md            # Complete documentation book
├── verification_report.md           # Quality and validation report
│
├── LICENSE_docs.md                  # License documentation
├── LICENSE_kw.md                    # License keywords
├── README.md_docs.md                # Main README documentation
├── README.md_kw.md                  # README keywords
├── debug_log.md_docs.md             # Debug log documentation
├── debug_log.md_kw.md               # Debug log keywords
├── ... (similar for all text files)
│
└── img/                             # Image documentation
    ├── index.md                     # Image directory index
    ├── doc.md                       # Image documentation narrative
    ├── AlveoU25_Overview.png_docs.md
    ├── U25_Test_Setup.jpg_docs.md
    └── ... (docs for all 122 images)
```

## File Naming Convention

### Documentation Files

For each source file `<filename>`:
- `<filename>_docs.md` - Complete documentation
- `<filename>_kw.md` - Keyword index

**Examples**:
- `README.md` → `README.md_docs.md` + `README.md_kw.md`
- `getallio` → `getallio_docs.md` + `getallio_kw.md`

### Special Files

- `manifest.json` - Repository metadata and file map
- `index.md` - Main navigation (this is the entry point)
- `keywords.md` - Global keyword index
- `comprehensive_book.md` - All documentation in one file
- `verification_report.md` - Quality assurance report

## How to Navigate

### By Topic

1. Open [keywords.md](./keywords.md)
2. Use browser search (Ctrl+F / Cmd+F) to find your topic
3. Click links to source files or documentation

**Example**: Searching for "JTAG" will show all files mentioning JTAG

### By File

1. Open [index.md](./index.md)
2. Find the file in the tables
3. Click "docs" or "keywords" links

### Linear Reading

Read [comprehensive_book.md](./comprehensive_book.md) from start to finish for complete context.

### By Category

**Hardware Documentation**:
- README.md_docs.md - Board setup and pinouts
- debug_log.md_docs.md - Hardware reverse engineering
- img/* - Hardware photographs

**Software Documentation**:
- debug_log_vitis.md_docs.md - Vitis development
- README.md_docs.md - Tool setup

**Scripts & Tools**:
- getallio_docs.md - I/O pin reading script
- getallpsmio_docs.md - PS MIO pin reading script

**Configuration**:
- u25_constraints.xdc_docs.md - Vivado constraints
- *_jtag_docs.md - JTAG definitions

## Documentation Features

### Each _docs.md File Contains

1. **File Metadata** - Size, lines, words, type
2. **Overview** - High-level description and context
3. **Original Source Code** - Full content (or truncated with notice)
4. **Detailed Analysis** - Component breakdown
5. **Technical Elements** - Key technologies used
6. **Usage Information** - How to use/integrate
7. **Related Files** - Cross-references
8. **Performance Notes** - Efficiency considerations
9. **Security Notes** - Security implications
10. **Testing Info** - How to test/validate

### Each _kw.md File Contains

- Alphabetically sorted keywords
- Occurrence counts
- Links to source files
- Links to documentation
- Category organization

## Generator Information

### About the Generator

- **Name**: Repo Book Generator v1.0.0
- **Mode**: Deterministic, verifiable, resumable
- **Principles**:
  - Truth-first (no fabrication)
  - Link-safe (validated relative links)
  - Comprehensive (all files documented)
  - Resumable (can continue after interruption)

### Generation Process

1. **Bootstrap**: Scan repository, compute fingerprint (git SHA)
2. **Per-file Documentation**: Create _docs.md for each file
3. **Keyword Extraction**: Create _kw.md for each file
4. **Folder Indexes**: Create index.md and doc.md for directories
5. **Global Merge**: Build keywords.md and comprehensive_book.md
6. **Verification**: Validate links, generate report
7. **Manifest**: Update with statistics and checksums

### Regenerating Documentation

To regenerate (in theory - requires the generator script):

```bash
python3 repo_book_gen.py \
  --source /path/to/alveo_u25_notes \
  --out ./docs \
  --resume
```

Options:
- `--source`: Repository path or git URL
- `--out`: Output directory (default: ./docs)
- `--resume`: Continue from last checkpoint
- `--force`: Force regeneration even if fingerprint unchanged

## Repository Statistics

| Metric | Value |
|--------|-------|
| **Repository** | alveo_u25_notes |
| **Commit SHA** | 10d63ebdf50a680db6ce27aa78cbf5bb063bd2f0 |
| **Total Files** | 131 |
| **Text Files** | 9 |
| **Image Files** | 122 |
| **Total Size** | 9.66 MB |
| **Docs Created** | 250+ files |
| **Unique Keywords** | 130 |
| **Generated** | 2025-11-15 |

## Content Organization

### Primary Documentation

1. **README.md** - Main board documentation
   - Setup procedures
   - Hardware modifications
   - JTAG configuration
   - Software installation

2. **debug_log.md** - Debugging procedures
   - Connector pinouts
   - Signal tracing
   - I2C devices
   - PCIe routing

3. **debug_log_vitis.md** - Software development
   - Vivado platform creation
   - Vitis application development
   - Testing procedures

### Supporting Files

- **Scripts**: getallio, getallpsmio (JTAG pin readers)
- **Constraints**: u25_constraints.xdc (Vivado physical constraints)
- **JTAG Definitions**: Boundary scan definitions for UrJTAG
- **Images**: 122 photos, screenshots, diagrams

## Search Tips

### Finding Specific Information

**Hardware Pins**:
```
Search keywords.md for: "PS_MIO", "IO_", pin names
```

**Addresses**:
```
Search keywords.md for: "0x" (memory addresses)
```

**Tools**:
```
Search keywords.md for: "Vivado", "Vitis", "xsdb", "UrJTAG"
```

**Components**:
```
Search keywords.md for: "XCZU19EG", "U25", "Alveo"
```

## Support and Contributions

### Questions

For questions about:
- **Documentation content**: Refer to source files in parent directory
- **Documentation organization**: Read this README
- **Alveo U25 board**: See comprehensive_book.md

### Reporting Issues

If you find:
- Broken links: Check verification_report.md first
- Missing content: File an issue in the repository
- Incorrect information: Refer to source files for verification

### Contributing

To contribute improvements:
1. Update source files in parent directory
2. Regenerate documentation
3. Verify using verification_report.md
4. Submit pull request

## Advanced Usage

### Automated Processing

The documentation can be processed programmatically:

```bash
# Find all documentation files
find docs/ -name "*_docs.md"

# Extract all keywords
grep -h "^### " docs/*_kw.md | sort -u

# Count words in comprehensive book
wc -w docs/comprehensive_book.md

# Verify no broken links
grep -r "(\.\." docs/*.md | grep -v "docs:"
```

### Integration with Tools

- **Static Site Generators**: Compatible with Jekyll, Hugo, MkDocs
- **Search Indexing**: Can be indexed by Algolia, Elasticsearch
- **Documentation Browsers**: Works with DocFX, Sphinx
- **Version Control**: All markdown, git-friendly

## Maintenance

### Regular Updates

After repository changes:
1. Regenerate documentation
2. Review verification_report.md
3. Check for new keywords
4. Validate comprehensive_book.md completeness
5. Update manifest.json fingerprint

### Quality Checks

Before committing updated docs:
- [ ] All links resolve correctly
- [ ] No files show as "skipped" in verification report
- [ ] Keywords.md reflects new content
- [ ] Comprehensive book includes new files
- [ ] Manifest.json updated with new statistics

## License

Documentation inherits the repository's BSD 2-Clause License. See [LICENSE_docs.md](./LICENSE_docs.md) for details.

---

## Final Notes

This documentation set aims to be:
- **Comprehensive**: Every file documented
- **Navigable**: Multiple access paths (index, keywords, book)
- **Verifiable**: Links validated, quality checked
- **Maintainable**: Regenerable, deterministic
- **Accessible**: Plain markdown, no dependencies

For the best experience:
1. Start with **index.md** for structure
2. Use **keywords.md** for search
3. Read **comprehensive_book.md** for depth
4. Check **verification_report.md** for quality assurance

---

*Generated by Repo Book Generator v1.0.0*
*Last updated: 2025-11-15*
