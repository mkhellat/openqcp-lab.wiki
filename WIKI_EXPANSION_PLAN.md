# Wiki Expansion and Improvement Plan
## For openqcp-lab Documentation

**Date:** 2024  
**Purpose:** Transform the wiki into comprehensive scientific/academic documentation for the openqcp-lab project collection

---

## Executive Summary

The current wiki is minimal, containing only a basic Home page. The project itself is rich with educational content, detailed READMEs, and well-structured tutorials. This plan outlines a comprehensive expansion strategy to create professional academic documentation that serves researchers, educators, and students.

---

## Current State Analysis

### Existing Wiki Content
- **Home.md**: Basic overview with logo, brief description, project list, goals, and contributing link
- **Images**: Two logo files

### Existing Project Documentation
- **Main README**: Comprehensive setup instructions, environment configuration, tutorial list
- **6 Tutorial Projects**: Each with detailed READMEs covering theory, implementation, software requirements
- **Supporting Documents**: CONTRIBUTING.md, REPRODUCING_RESULTS.md, NOTEBOOK_TEMPLATE.md
- **Academic Resources**: PDF papers in 6.B directory
- **Multiple Frameworks**: Classiq, PennyLane, Qiskit (optional)

### Gaps Identified
1. **Navigation**: No clear navigation structure or table of contents
2. **Project Details**: Wiki doesn't document individual projects in depth
3. **Learning Paths**: No guidance on recommended learning sequences
4. **Academic Context**: Missing references to papers and theoretical foundations
5. **Framework Guidance**: No comparison or selection guide for different quantum frameworks
6. **Troubleshooting**: Limited troubleshooting information in wiki
7. **Visual Documentation**: No screenshots or result examples
8. **Cross-References**: No links between related concepts across projects

---

## Proposed Wiki Structure

### 1. **Home Page** (Enhanced)
**File:** `Home.md`

**Improvements:**
- Expand overview with more context about the project's academic/scientific nature
- Add visual diagram showing project relationships
- Include quick start guide
- Add badges/status indicators (if applicable)
- Link to all major sections
- Add citation information for academic use

**Sections:**
- Project Overview (expanded)
- Quick Start Guide
- Project Map/Visualization
- Learning Paths Overview
- Citation Information
- Contributing (enhanced)

---

### 2. **Getting Started** (New)
**File:** `Getting-Started.md`

**Content:**
- Prerequisites (mathematical, programming, quantum computing background)
- Environment setup (detailed, with troubleshooting)
- Framework selection guide (Classiq vs PennyLane vs Qiskit)
- First tutorial recommendation
- Common issues and solutions
- Verification steps to ensure setup is correct

---

### 3. **Tutorial Catalog** (New)
**File:** `Tutorial-Catalog.md`

**Content:**
- Complete list of all tutorials with descriptions
- Difficulty levels
- Prerequisites for each
- Estimated time to complete
- Learning objectives
- Framework requirements
- Links to detailed pages

**Table Format:**
| # | Tutorial | Difficulty | Prerequisites | Framework | Time | Link |
|---|----------|------------|---------------|-----------|------|------|
| 00 | QFT - Abelian | Beginner | Linear algebra | Classiq | 2h | [Link] |
| ... | ... | ... | ... | ... | ... | ... |

---

### 4. **Individual Tutorial Pages** (New - 6 pages)
**Files:** 
- `Tutorial-00-Quantum-Fourier-Transform.md`
- `Tutorial-01-Minimize-Expectation-Value.md`
- `Tutorial-02-Quantum-Walk.md`
- `Tutorial-03-Non-Unitary-Computing.md`
- `Tutorial-04-Quantum-Variational-Algorithms.md`
- `Tutorial-05-Coupled-Harmonic-Oscillators.md`

**Each Page Should Include:**
- **Overview**: What this tutorial teaches
- **Learning Objectives**: Specific, measurable outcomes
- **Prerequisites**: Required knowledge and skills
- **Theory**: Mathematical foundations (with references)
- **Implementation Overview**: High-level approach
- **Key Concepts**: Important quantum computing concepts covered
- **Software Requirements**: Detailed dependency list
- **Running the Tutorial**: Step-by-step execution guide
- **Expected Results**: What outputs/figures to expect
- **Troubleshooting**: Common issues specific to this tutorial
- **Further Reading**: Related papers, notebooks, concepts
- **Related Tutorials**: Links to connected topics
- **Contributors**: Credit to authors

---

### 5. **Learning Paths** (New)
**File:** `Learning-Paths.md`

**Content:**
- **Beginner Path**: For those new to quantum computing
- **Intermediate Path**: For those with basic quantum knowledge
- **Advanced Path**: For experienced practitioners
- **Research Path**: For academic researchers
- **Application-Focused Path**: For specific use cases
- Visual flowchart showing dependencies
- Time estimates for each path

---

### 6. **Theory and Background** (New)
**File:** `Theory-and-Background.md`

**Content:**
- Mathematical foundations overview
- Key quantum computing concepts used across tutorials
- Notation guide
- References to academic papers (with links to 6.B PDFs)
- Relationship between different theoretical concepts
- Glossary of terms

---

### 7. **Framework Guide** (New)
**File:** `Framework-Guide.md`

**Content:**
- **Classiq**: When to use, strengths, examples in project
- **PennyLane**: When to use, strengths, examples in project
- **Qiskit**: When to use, strengths, examples in project
- Comparison table
- Migration guide between frameworks
- Installation and setup for each
- Framework-specific troubleshooting

---

### 8. **Academic Resources** (New)
**File:** `Academic-Resources.md`

**Content:**
- List of papers in 6.B directory with descriptions
- How each paper relates to tutorials
- Additional recommended reading
- Citation format for the project
- How to cite individual tutorials
- Related work and acknowledgments

**Papers to Document:**
- Grover's Algorithm (Szabłowski, 2021)
- Quantum Algorithms (Childs, 2008)
- Quantum Random Walks (Watrous, 1998)
- Grover's Original Paper (1997)
- Swap Test (Gitiaux et al., 2021)
- Quantum Walk Review (Qiang et al., 2024)
- Coupled Oscillators (PRX paper referenced in README)

---

### 9. **Reproducing Results** (Enhanced from existing)
**File:** `Reproducing-Results.md`

**Content:**
- Detailed guide for each tutorial
- Expected outputs and figures
- How to verify correctness
- Troubleshooting reproduction issues
- Version compatibility notes
- Hardware vs simulator considerations

---

### 10. **Contributing Guide** (Enhanced)
**File:** `Contributing.md`

**Content:**
- How to contribute to documentation
- Wiki editing guidelines
- Documentation standards
- How to add new tutorials
- Review process
- Style guide for wiki pages

---

### 11. **FAQ and Troubleshooting** (New)
**File:** `FAQ.md`

**Content:**
- Common setup issues
- Framework-specific problems
- Mathematical notation questions
- Execution errors
- Performance issues
- Platform-specific notes (Linux, macOS, Windows)

---

### 12. **Project Structure** (New)
**File:** `Project-Structure.md`

**Content:**
- Directory layout explanation
- File organization principles
- Where to find different types of content
- Naming conventions
- How to navigate the repository

---

## Implementation Priority

### Phase 1: Foundation (High Priority)
1. ✅ Enhanced Home page
2. ✅ Getting Started guide
3. ✅ Tutorial Catalog
4. ✅ Individual tutorial pages (at least 2-3 to establish template)

### Phase 2: Navigation and Learning (Medium Priority)
5. ✅ Learning Paths
6. ✅ Theory and Background
7. ✅ Complete remaining tutorial pages

### Phase 3: Advanced Documentation (Lower Priority)
8. ✅ Framework Guide
9. ✅ Academic Resources
10. ✅ Enhanced Reproducing Results
11. ✅ FAQ and Troubleshooting
12. ✅ Project Structure
13. ✅ Enhanced Contributing

---

## Content Guidelines

### Writing Style
- **Academic but Accessible**: Maintain scientific rigor while remaining readable
- **Clear Structure**: Use consistent headings, bullet points, and formatting
- **Code Examples**: Include relevant code snippets where helpful
- **Visual Aids**: Use diagrams, tables, and formatted equations
- **Cross-References**: Link extensively between related pages

### Mathematical Notation
- Use LaTeX math notation consistently: `$...$` for inline, `$$...$$` for display
- Define notation on first use
- Maintain consistency with notebook notation

### Code Formatting
- Use proper code blocks with language specification
- Include file paths and directory context
- Show expected outputs where relevant

### Links and References
- Link to repository files using relative paths where possible
- Link to external papers and resources
- Use consistent link formatting
- Include DOI links for academic papers when available

---

## Visual Enhancements

### Diagrams to Create/Include
1. **Project Relationship Diagram**: How tutorials connect
2. **Learning Path Flowchart**: Visual representation of learning paths
3. **Framework Comparison Chart**: Visual comparison of frameworks
4. **Architecture Diagram**: How different components interact

### Screenshots/Figures
- Screenshot of Jupyter interface
- Example outputs from tutorials
- Result figures from notebooks (with attribution)

---

## Maintenance Plan

### Regular Updates
- Review and update quarterly
- Update when new tutorials are added
- Update when frameworks change
- Update when dependencies change

### Version Control
- Keep wiki in sync with repository changes
- Document breaking changes
- Maintain changelog for major updates

---

## Success Metrics

### Documentation Quality
- [ ] All tutorials have dedicated wiki pages
- [ ] All academic papers are documented
- [ ] Learning paths are clearly defined
- [ ] Troubleshooting covers common issues
- [ ] Cross-references are comprehensive

### Usability
- [ ] New users can find information quickly
- [ ] Navigation is intuitive
- [ ] Search functionality works well (if available)
- [ ] Mobile-friendly formatting

### Academic Standards
- [ ] Proper citations throughout
- [ ] Theoretical foundations are well-documented
- [ ] References to original papers
- [ ] Clear attribution of contributions

---

## Next Steps

1. **Review this plan** with project maintainers
2. **Prioritize phases** based on immediate needs
3. **Create templates** for tutorial pages
4. **Begin Phase 1 implementation**
5. **Gather feedback** after initial pages
6. **Iterate and improve** based on user feedback

---

## Notes

- This plan is comprehensive but should be implemented incrementally
- Some sections may be combined or split based on actual content
- The structure should remain flexible to accommodate future additions
- Consider using wiki features like sidebars, navigation menus if available
- Keep in mind the dual audience: students/learners and researchers

---

**End of Plan**

