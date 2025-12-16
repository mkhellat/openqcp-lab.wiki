# Contributing to openqcp-lab Wiki

Thank you for considering contributing to the openqcp-lab wiki! This guide covers how to contribute to the wiki documentation.

---

## Table of Contents

1. [Ways to Contribute](#ways-to-contribute)
2. [Wiki Editing Guidelines](#wiki-editing-guidelines)
3. [Documentation Standards](#documentation-standards)
4. [How to Edit Wiki Pages](#how-to-edit-wiki-pages)
5. [Style Guide](#style-guide)
6. [Review Process](#review-process)

---

## Ways to Contribute

### Documentation Improvements

- **Fix typos and errors** - Correct mistakes in existing pages
- **Clarify explanations** - Improve clarity and readability
- **Add examples** - Include more examples and use cases
- **Update information** - Keep content current and accurate
- **Add missing content** - Fill gaps in documentation

### New Content

- **New pages** - Create additional helpful pages
- **Tutorial enhancements** - Expand tutorial documentation
- **Additional resources** - Add links and references
- **Visual aids** - Add diagrams, tables, or images

### Organization

- **Improve navigation** - Enhance page structure and links
- **Better organization** - Improve content organization
- **Cross-references** - Add helpful links between pages

---

## Wiki Editing Guidelines

### General Principles

1. **Clarity:** Write clearly and concisely
2. **Accuracy:** Ensure information is correct and up-to-date
3. **Completeness:** Provide sufficient detail without overwhelming
4. **Consistency:** Follow existing style and format
5. **Accessibility:** Make content accessible to diverse audiences

### Content Guidelines

- **Academic Rigor:** Maintain scientific accuracy
- **Educational Focus:** Prioritize learning and understanding
- **Inclusivity:** Use inclusive language and examples
- **Multiple Levels:** Support different experience levels

---

## Documentation Standards

### Markdown Formatting

Use standard Markdown with extensions:

- **Headers:** Use `#`, `##`, `###` for hierarchy
- **Code:** Use backticks for inline code, code blocks for examples
- **Math:** Use LaTeX notation: `$...$` for inline, `$$...$$` for display
- **Links:** Use `[text](link)` format
- **Lists:** Use `-` or `*` for unordered, numbers for ordered

### Structure

Each page should have:

1. **Title** - Clear, descriptive H1 heading
2. **Table of Contents** - For longer pages
3. **Introduction** - Brief overview
4. **Main Content** - Organized sections
5. **Cross-References** - Links to related pages
6. **Return Links** - Links back to Home/Catalog

### Mathematical Notation

- Use LaTeX math notation consistently
- Define notation on first use
- Maintain consistency with notebooks
- Use proper mathematical symbols

**Examples:**
- Inline: `$| \psi \rangle$` → $| \psi \rangle$
- Display: `$$\langle \psi | H | \psi \rangle$$` → $$\langle \psi | H | \psi \rangle$$

---

## How to Edit Wiki Pages

### Option 1: Direct Wiki Editing (if available)

If the wiki supports direct editing:

1. Navigate to the page
2. Click "Edit" button
3. Make changes
4. Preview changes
5. Save with descriptive commit message

### Option 2: Git-Based Editing

Since this is a Git-based wiki:

1. **Clone the wiki repository:**
   ```bash
   git clone https://codeberg.org/mkhellat/openqcp-lab.wiki.git
   cd openqcp-lab.wiki
   ```

2. **Create a branch:**
   ```bash
   git checkout -b wiki-improvement/your-feature
   ```

3. **Edit files:**
   - Use your preferred editor
   - Follow style guide
   - Test formatting

4. **Commit changes:**
   ```bash
   git add .
   git commit -m "Wiki: [Description of changes]"
   ```

5. **Push and create pull request:**
   ```bash
   git push origin wiki-improvement/your-feature
   ```
   Then create a pull request on Codeberg.

### Option 3: Fork and Edit

1. Fork the wiki repository
2. Make changes in your fork
3. Create a pull request

---

## Style Guide

### Writing Style

- **Tone:** Professional but accessible, academic but readable
- **Voice:** Use second person ("you") for instructions, third person for descriptions
- **Tense:** Present tense for descriptions, imperative for instructions

### Formatting

**Headers:**
```markdown
# Main Title
## Section
### Subsection
```

**Code Blocks:**
````markdown
```python
# Python code example
import numpy as np
```
````

**Math:**
```markdown
Inline math: $| \psi \rangle$
Display math: $$\langle \psi | H | \psi \rangle$$
```

**Links:**
```markdown
[Link Text](Page-Name)  # Internal link
[External Link](https://example.com)  # External link
```

### Terminology

- Use consistent terminology throughout
- Define technical terms on first use
- Use standard quantum computing notation
- Maintain consistency with main repository

### Examples

**Good:**
- Clear, concise explanations
- Code examples with comments
- Step-by-step instructions
- Visual aids where helpful

**Avoid:**
- Overly technical jargon without explanation
- Assumptions about reader knowledge
- Inconsistent formatting
- Broken links

---

## Review Process

### Before Submitting

1. **Self-Review:**
   - Check for typos and errors
   - Verify links work
   - Test code examples
   - Ensure consistency

2. **Format Check:**
   - Verify Markdown renders correctly
   - Check math notation displays
   - Ensure proper heading hierarchy

3. **Content Check:**
   - Verify accuracy
   - Check completeness
   - Ensure clarity

### Submission

1. **Commit Message:**
   - Use clear, descriptive messages
   - Format: `Wiki: [Brief description]`
   - Include details in commit body if needed

2. **Pull Request:**
   - Provide clear description
   - Explain what changed and why
   - Reference related issues if applicable

3. **Review Feedback:**
   - Respond to feedback
   - Make requested changes
   - Ask questions if unclear

---

## Specific Contribution Areas

### Tutorial Pages

When improving tutorial pages:

- **Keep structure consistent** with existing pages
- **Maintain all sections:** Overview, Learning Objectives, Prerequisites, etc.
- **Update cross-references** if structure changes
- **Verify links** to repository files

### Getting Started Guide

When updating setup instructions:

- **Test instructions** on different platforms
- **Update version numbers** if packages change
- **Add troubleshooting** for common issues
- **Keep platform-specific notes** current

### Framework Guide

When updating framework information:

- **Verify current features** and capabilities
- **Update version information**
- **Check documentation links**
- **Test code examples**

### Academic Resources

When adding papers or references:

- **Verify accessibility** (publicly available)
- **Use consistent citation format**
- **Link to tutorials** where relevant
- **Include DOI** when available

---

## Code of Conduct

We are committed to maintaining a productive, open, and transparent collaboration environment. We actively work against all forms of discrimination, especially those rooted in nationality, race, and gender.

### Guidelines

- **Be respectful** in all interactions
- **Be constructive** in feedback
- **Be inclusive** in language and examples
- **Be professional** in communication

---

## Getting Help

### Questions About Contributing

- Review this guide
- Check existing wiki pages for examples
- Open an issue for questions
- Contact maintainers if needed

### Technical Issues

- Check [FAQ](FAQ) for common issues
- Review [Getting Started](Getting-Started) for setup
- Open an issue with details

### Content Questions

- Review [Theory and Background](Theory-and-Background)
- Check [Academic Resources](Academic-Resources)
- Consult individual tutorial pages

---

## Recognition

Contributors are recognized and appreciated! Your contributions help make openqcp-lab more accessible and useful for everyone.

### How Contributors Are Recognized

- Listed in project acknowledgments (if applicable)
- Credit in commit history
- Appreciation in project communications

---

## Additional Resources

- **Main Repository Contributing:** See [CONTRIBUTING.md](https://codeberg.org/mkhellat/openqcp-lab/src/branch/master/CONTRIBUTING.md) for code contributions
- **Project Structure:** See [Project Structure](Project-Structure) for repository organization
- **Tutorial Template:** See [NOTEBOOK_TEMPLATE.md](https://codeberg.org/mkhellat/openqcp-lab/src/branch/master/NOTEBOOK_TEMPLATE.md) for notebook structure

---

## Quick Reference

### Common Tasks

**Fix a typo:**
1. Edit the file
2. Commit: `Wiki: Fix typo in [page name]`
3. Push and create PR

**Add a section:**
1. Edit the file
2. Follow existing structure
3. Update table of contents if needed
4. Commit and create PR

**Update information:**
1. Edit the file
2. Update outdated content
3. Verify accuracy
4. Commit and create PR

**Add a new page:**
1. Create new `.md` file
2. Follow page structure guidelines
3. Add links from related pages
4. Commit and create PR

---

**Thank you for contributing to openqcp-lab wiki!**

**Return to:** [Home](Home) | [Project Structure](Project-Structure) | [Tutorial Catalog](Tutorial-Catalog)

