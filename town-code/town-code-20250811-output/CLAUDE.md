# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a documentation repository containing the **North Castle Town Code** converted from PDF to Markdown format. It represents a complete municipal code book converted using IBM Docling (PDF2MD) from a 790-page source document.

## Repository Structure

### Core Files
- `index.md` - Main table of contents linking to all code sections
- Individual markdown files following pattern: `{page}-{section}-{title}_{page-range}.md`
- `assets/town-code-20250811/` - Source assets directory
- `pdf-fragments/` - Original PDF fragments for each section

### Document Organization
The repository contains municipal code sections organized by:
- **Chapter numbers** (e.g., Chapter 355 for Zoning)
- **Section numbers** (e.g., § 355-4 for Definitions)
- **Page ranges** from the original PDF (pages 1-790)

### Key Code Sections
- **Chapter 275**: Subdivision regulations and definitions
- **Chapter 355**: Zoning ordinance (largest section with multiple articles)
- **Chapter 325**: Traffic and vehicle regulations
- **Chapter 267**: Stormwater management
- **Chapter 292**: Wireless communications facilities

## Working with This Repository

### File Naming Convention
Files follow the pattern: `{original-page}-{chapter-section}-{descriptive-title}_{page-start}-{page-end}.md`

Example: `1487-355-4-definitions_620-647.md` = Page 1487 start, Chapter 355 Section 4, Definitions, covering PDF pages 620-647

### Content Structure
Each markdown file includes:
- Document metadata header
- Original section titles and numbering
- Legal text with amendment histories
- Tables and structured data where applicable

### Navigation
Use `index.md` as the primary navigation hub. All sections are cross-referenced with their original PDF page numbers for easy verification against source material.

## Development Notes

This is a static documentation repository with no build processes, tests, or executable code. The content represents legal municipal code text that has been converted for easier digital access and reference.

### Content Integrity
- All content derives from official PDF source (`town-code-20250811.pdf`)
- Amendment dates and legal references are preserved
- Original numbering system maintained for legal accuracy