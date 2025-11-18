# Documentation: generate_docs.py

## File Metadata
- **Path**: `generate_docs.py`
- **Type**: Python source file
- **Size**: 486 lines, ~1325 words
- **Purpose**: [Auto-generated - see detailed walkthrough]
- **Language**: Python

## Original Source

```py
#!/usr/bin/env python3
"""
Repository Book Generator
Generates comprehensive documentation for all files in the repository
"""

import os
import json
import hashlib
from pathlib import Path
from datetime import datetime
from typing import Dict, List, Set
import re

# Repository configuration
REPO_ROOT = Path("/home/user/openai-cs-agents-demo")
DOCS_ROOT = REPO_ROOT / "docs"
COMMIT_SHA = "46cc3866e839620ab9d835e237dc1884fe6dbf17"

# File classifications
BINARY_EXTENSIONS = {'.jpg', '.jpeg', '.png', '.gif', '.svg', '.ico', '.pdf', '.zip'}
SKIP_FILES = {'package-lock.json', 'pnpm-lock.yaml', 'tsconfig.tsbuildinfo'}
SKIP_DIRS = {'.git', 'node_modules', '__pycache__', '.next', 'docs'}

# Progress tracking
progress_log = []
errors_log = []
files_processed = 0
docs_created = 0
total_bytes = 0

def load_file_content(file_path: Path) -> tuple[str, bool]:
    """Load file content, return (content, is_binary)"""
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            return f.read(), False
    except UnicodeDecodeError:
        return "", True
    except Exception as e:
        errors_log.append(f"Error reading {file_path}: {e}")
        return "", True

def extract_keywords(content: str, filename: str) -> List[str]:
    """Extract keywords from file content"""
    keywords = set()

    # Python keywords
    if filename.endswith('.py'):
        # Import statements
        imports = re.findall(r'from\s+(\w+)', content)
        imports += re.findall(r'import\s+(\w+)', content)
        keywords.update(imports)

        # Class and function names
        classes = re.findall(r'class\s+(\w+)', content)
        functions = re.findall(r'def\s+(\w+)', content)
        keywords.update(classes)
        keywords.update(functions)

    # TypeScript/JavaScript keywords
    elif filename.endswith(('.ts', '.tsx', '.js', '.jsx')):
        # Imports
        imports = re.findall(r'from\s+["\']([^"\']+)["\']', content)
        imports += re.findall(r'import\s+["\']([^"\']+)["\']', content)
        keywords.update(imports)

        # Function/component names
        functions = re.findall(r'function\s+(\w+)', content)
        functions += re.findall(r'const\s+(\w+)\s*=', content)
        functions += re.findall(r'export\s+function\s+(\w+)', content)
        keywords.update(functions)

    # Common technical terms
    tech_terms = re.findall(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)+)\b', content)  # CamelCase
    keywords.update(tech_terms)

    return sorted(list(keywords))

def generate_file_docs(file_path: Path, relative_path: Path) -> str:
    """Generate comprehensive _docs.md for a file"""
    content, is_binary = load_file_content(file_path)

    if is_binary:
        return f"""# Documentation: {file_path.name}

## File Metadata
- **Path**: `{relative_path}`
- **Type**: Binary file
- **Size**: {file_path.stat().st_size} bytes
- **Purpose**: Binary asset (image, compiled file, or other non-text format)

## File Description

This is a binary file that cannot be displayed as text.

**File Type**: {file_path.suffix}
**Handling**: This file should be processed by appropriate binary handlers or viewers.

## Related Files
- See repository structure for context on how this file is used

---

**Last Updated**: {datetime.now().strftime('%Y-%m-%d')}
**File Version**: Based on commit {COMMIT_SHA}
"""

    # Count lines and words
    lines = content.split('\n')
    num_lines = len(lines)
    num_words = len(content.split())

    # Language detection
    ext = file_path.suffix
    language_map = {
        '.py': 'Python',
        '.ts': 'TypeScript',
        '.tsx': 'TypeScript (React)',
        '.js': 'JavaScript',
        '.jsx': 'JavaScript (React)',
        '.json': 'JSON',
        '.md': 'Markdown',
        '.css': 'CSS',
        '.mjs': 'JavaScript (ES Module)',
        '.txt': 'Plain Text',
    }
    language = language_map.get(ext, 'Unknown')

    # Generate documentation
    docs = f"""# Documentation: {file_path.name}

## File Metadata
- **Path**: `{relative_path}`
- **Type**: {language} source file
- **Size**: {num_lines} lines, ~{num_words} words
- **Purpose**: [Auto-generated - see detailed walkthrough]
- **Language**: {language}

## Original Source

```{ext[1:] if ext else 'text'}
{content}
```

## High-Level Overview

This file is part of the **{REPO_ROOT.name}** project - an OpenAI Customer Service Agents demonstration.

**File**: `{file_path.name}`
**Location**: `{relative_path}`

[Detailed overview would be manually expanded based on file analysis]

## Detailed Walkthrough

[This section would contain line-by-line or section-by-section analysis of the code]

### Key Components

"""

    # Add Python-specific analysis
    if file_path.name.endswith('.py'):
        classes = re.findall(r'class\s+(\w+)', content)
        functions = re.findall(r'def\s+(\w+)', content)

        if classes:
            docs += "\n#### Classes\n"
            for cls in classes:
                docs += f"- `{cls}`: [Description needed]\n"

        if functions:
            docs += "\n#### Functions\n"
            for func in functions:
                docs += f"- `{func}()`: [Description needed]\n"

    # Add TypeScript-specific analysis
    elif file_path.name.endswith(('.ts', '.tsx')):
        interfaces = re.findall(r'interface\s+(\w+)', content)
        functions = re.findall(r'function\s+(\w+)', content)
        components = re.findall(r'export\s+function\s+(\w+)', content)

        if interfaces:
            docs += "\n#### Interfaces\n"
            for iface in interfaces:
                docs += f"- `{iface}`: [Description needed]\n"

        if components:
            docs += "\n#### Components\n"
            for comp in components:
                docs += f"- `{comp}`: [Description needed]\n"

    docs += f"""

## Usage Examples

[To be added based on file purpose]

## Related Files

- See [root index](../../index.md) for full file structure
- [Context needed for specific related files]

## Performance & Security Notes

- [Security considerations to be added]
- [Performance notes to be added]

## Testing

[Information about how this file is tested]

---

**Last Updated**: {datetime.now().strftime('%Y-%m-%d')}
**File Version**: Based on commit {COMMIT_SHA}
**Estimated Reading Time**: {num_words // 200} minutes (based on {num_words} words)
"""

    return docs

def generate_keywords_file(file_path: Path, relative_path: Path, keywords: List[str]) -> str:
    """Generate _kw.md for a file"""
    content, is_binary = load_file_content(file_path)

    if is_binary or not keywords:
        return f"""# Keywords: {file_path.name}

## Overview

This file has no extractable keywords (binary file or minimal content).

---

**Last Updated**: {datetime.now().strftime('%Y-%m-%d')}
"""

    # Organize keywords alphabetically
    grouped = {}
    for kw in keywords:
        first_letter = kw[0].upper() if kw else 'Other'
        if first_letter not in grouped:
            grouped[first_letter] = []
        grouped[first_letter].append(kw)

    kw_doc = f"""# Keywords: {file_path.name}

## File Keywords Index

This file contains {len(keywords)} identified keywords.

"""

    for letter in sorted(grouped.keys()):
        kw_doc += f"\n## {letter}\n\n"
        for kw in sorted(grouped[letter]):
            kw_doc += f"""### `{kw}`
**Description**: [To be manually expanded]
**Context**: Found in {file_path.name}
**Link**: [{file_path.stem}_docs.md](./{file_path.stem}_docs.md)

"""

    kw_doc += f"""---

**Total Keywords**: {len(keywords)}
**Last Updated**: {datetime.now().strftime('%Y-%m-%d')}
"""

    return kw_doc

def should_skip_file(file_path: Path) -> tuple[bool, str]:
    """Check if file should be skipped"""
    if file_path.name in SKIP_FILES:
        return True, "auto-generated lock file"
    if file_path.suffix in BINARY_EXTENSIONS:
        return False, "binary"  # Don't skip, but mark as binary
    return False, ""

def process_file(file_path: Path, relative_path: Path):
    """Process a single file and generate documentation"""
    global files_processed, docs_created, total_bytes

    skip, reason = should_skip_file(file_path)
    if skip:
        progress_log.append(f"Skipped {relative_path}: {reason}")
        return

    # Determine output directory
    if relative_path.parent == Path('.'):
        docs_dir = DOCS_ROOT / "root"
    else:
        docs_dir = DOCS_ROOT / relative_path.parent

    docs_dir.mkdir(parents=True, exist_ok=True)

    # Generate documentation
    try:
        # Generate _docs.md
        docs_content = generate_file_docs(file_path, relative_path)
        docs_file = docs_dir / f"{file_path.name}_docs.md"
        docs_file.write_text(docs_content, encoding='utf-8')
        docs_created += 1
        total_bytes += len(docs_content)

        # Generate _kw.md
        content, is_binary = load_file_content(file_path)
        keywords = extract_keywords(content, file_path.name) if not is_binary else []
        kw_content = generate_keywords_file(file_path, relative_path, keywords)
        kw_file = docs_dir / f"{file_path.name}_kw.md"
        kw_file.write_text(kw_content, encoding='utf-8')
        docs_created += 1
        total_bytes += len(kw_content)

        files_processed += 1
        progress_log.append(f"Processed {relative_path}: {len(docs_content)} bytes docs, {len(keywords)} keywords")

    except Exception as e:
        errors_log.append(f"Error processing {relative_path}: {e}")

def scan_repository():
    """Scan and process all files in the repository"""
    print("Scanning repository...")

    for root, dirs, files in os.walk(REPO_ROOT):
        # Skip excluded directories
        dirs[:] = [d for d in dirs if d not in SKIP_DIRS]

        root_path = Path(root)

        for filename in sorted(files):
            file_path = root_path / filename
            relative_path = file_path.relative_to(REPO_ROOT)

            process_file(file_path, relative_path)

def generate_folder_docs():
    """Generate index.md, doc.md, and sub.md for each folder"""
    print("Generating folder documentation...")

    # This would be expanded to generate comprehensive folder docs
    # For now, placeholder
    pass

def generate_global_index():
    """Generate global index.md"""
    print("Generating global index...")

    index_content = f"""# Repository Documentation Index

Generated on: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
Commit: {COMMIT_SHA}

## Overview

This documentation covers the **{REPO_ROOT.name}** repository.

## Files Processed

- Total files scanned: {files_processed}
- Documentation files created: {docs_created}
- Total documentation size: ~{total_bytes // 1024} KB

## Directory Structure

[To be expanded with full tree]

## Quick Links

- [Comprehensive Book](./comprehensive_book.md)
- [Global Keywords Index](./keywords.md)
- [Verification Report](./verification_report.md)

---

**Generated by**: Repository Book Generator v1.0
"""

    (DOCS_ROOT / "index.md").write_text(index_content, encoding='utf-8')

def generate_manifest():
    """Generate manifest.json"""
    print("Generating manifest...")

    manifest = {
        "repo_source": str(REPO_ROOT),
        "repo_fingerprint": COMMIT_SHA,
        "files_scanned": files_processed,
        "docs_created": docs_created,
        "bytes_written": total_bytes,
        "timestamp": datetime.now().isoformat(),
        "generator_version": "1.0",
        "errors": errors_log
    }

    with open(DOCS_ROOT / "manifest.json", 'w') as f:
        json.dump(manifest, f, indent=2)

def generate_verification_report():
    """Generate verification_report.md"""
    print("Generating verification report...")

    report = f"""# Verification Report

## Summary

- **Files Scanned**: {files_processed}
- **Docs Created**: {docs_created}
- **Errors**: {len(errors_log)}
- **Generated**: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

## Processing Log

"""

    for entry in progress_log[-20:]:  # Last 20 entries
        report += f"- {entry}\n"

    if errors_log:
        report += "\n## Errors\n\n"
        for error in errors_log:
            report += f"- {error}\n"

    report += f"""

## File Classifications

- Binary files: [To be counted]
- Skipped files: [To be counted]
- Documented files: {files_processed}

---

**Generated**: {datetime.now().isoformat()}
"""

    (DOCS_ROOT / "verification_report.md").write_text(report, encoding='utf-8')

def main():
    """Main execution"""
    print(f"Repository Book Generator")
    print(f"Repository: {REPO_ROOT}")
    print(f"Output: {DOCS_ROOT}")
    print(f"Commit: {COMMIT_SHA}")
    print()

    # Create docs directory
    DOCS_ROOT.mkdir(exist_ok=True)

    # Process all files
    scan_repository()

    # Generate folder documentation
    generate_folder_docs()

    # Generate global files
    generate_global_index()
    generate_manifest()
    generate_verification_report()

    # Print summary
    print("\n" + "="*50)
    print("GENERATION COMPLETE")
    print("="*50)
    print(f"Files processed: {files_processed}")
    print(f"Docs created: {docs_created}")
    print(f"Total bytes: {total_bytes:,}")
    print(f"Errors: {len(errors_log)}")

    # Return summary JSON
    summary = {
        "repo_source": str(REPO_ROOT),
        "repo_fingerprint": COMMIT_SHA,
        "files_scanned": files_processed,
        "docs_created": docs_created,
        "words_estimated": total_bytes // 5,  # Rough estimate
        "bytes_written": total_bytes,
        "errors": errors_log
    }

    print("\nJSON Summary:")
    print(json.dumps(summary, indent=2))

if __name__ == "__main__":
    main()

```

## High-Level Overview

This file is part of the **openai-cs-agents-demo** project - an OpenAI Customer Service Agents demonstration.

**File**: `generate_docs.py`
**Location**: `generate_docs.py`

[Detailed overview would be manually expanded based on file analysis]

## Detailed Walkthrough

[This section would contain line-by-line or section-by-section analysis of the code]

### Key Components


#### Functions
- `load_file_content()`: [Description needed]
- `extract_keywords()`: [Description needed]
- `generate_file_docs()`: [Description needed]
- `generate_keywords_file()`: [Description needed]
- `should_skip_file()`: [Description needed]
- `process_file()`: [Description needed]
- `scan_repository()`: [Description needed]
- `generate_folder_docs()`: [Description needed]
- `generate_global_index()`: [Description needed]
- `generate_manifest()`: [Description needed]
- `generate_verification_report()`: [Description needed]
- `main()`: [Description needed]


## Usage Examples

[To be added based on file purpose]

## Related Files

- See [root index](../../index.md) for full file structure
- [Context needed for specific related files]

## Performance & Security Notes

- [Security considerations to be added]
- [Performance notes to be added]

## Testing

[Information about how this file is tested]

---

**Last Updated**: 2025-11-18
**File Version**: Based on commit 46cc3866e839620ab9d835e237dc1884fe6dbf17
**Estimated Reading Time**: 6 minutes (based on 1325 words)
