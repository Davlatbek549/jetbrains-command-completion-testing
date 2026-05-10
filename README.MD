# Command Completion — Exploratory Testing Report
### IntelliJ IDEA | Java QA Internship Task | JetBrains

---

## Overview

This repository contains the exploratory testing report for the **Command Completion** feature in IntelliJ IDEA. Command Completion is a context-aware IDE feature that suggests relevant actions when triggered by typing `.` or `..` in the editor. It is currently available for Java and Kotlin.

The goal of this testing was to verify whether the feature:
- Correctly appears and responds to user input
- Provides relevant and context-aware suggestions depending on cursor position
- Successfully applies selected actions to the code
- Behaves consistently with the official JetBrains documentation

---

## Repository Structure

```
📁 jetbrains-command-completion-testing
├── 📄 README.md              ← this file
├── 📄 testing-report.md      ← full testing documentation
└── 📄 Book.java              ← Java class used as the test subject
```

---

## Test Subject

The testing was performed using a `Book.java` Java class containing:
- Private fields of different types (`String`, `int`, `boolean`)
- A constructor
- Getter and setter methods
- `toString()`, `equals()`, and `hashCode()` methods
- A utility method `printBookInfo()`

This class was chosen because it covers a wide range of Java constructs, making it a suitable subject for testing context-aware IDE features.

---

## Testing Summary

| Area | Test Cases | Status |
|---|---|---|
| Basic functionality | TC-001, TC-003, TC-004, TC-005, TC-006 | ✅ 4 Passed, ⚠️ 1 Observation |
| Code generation | TC-002 | ✅ Passed |
| Context-awareness | TC-007, TC-008, TC-009 | ✅ 2 Passed, ⚠️ 1 Observation |

**Total: 9 test cases — 7 Passed, 2 Observations, 0 Failed**

---

## Key Findings

**✅ What works well:**
- Command Completion correctly appears and provides relevant suggestions across all tested cursor positions
- Suggestions are meaningfully different depending on context — class body, field, method body, method signature, and class declaration all produce distinct and appropriate action sets
- Keyboard navigation within the popup works smoothly with no glitches
- Single dot (`.`) correctly shows mixed completion; double dot (`..`) correctly shows Commands only
- All Java boilerplate generation actions (constructor, getters, setters, toString, equals/hashCode) work correctly

**⚠️ Observations worth noting:**
- Pressing Escape once does not fully dismiss the popup — it removes one dot at a time. This behavior is not documented and may need clarification
- Inside a comment, typing `..` does not trigger Command Completion — instead LanguageTool intercepts it and flags it as a grammar error. This may be unexpected for users

---

## Deeper Testing Directions

The report also documents several areas identified for further testing, including:
- Search and filtering inside the popup
- Preview panel behavior
- Command Completion in read-only files
- Refactoring actions (Rename, Safe delete, Extract method)
- Code block transformations for loops and if statements
- Quick fixes and import suggestions
- Kotlin support
- Edge cases (empty class, annotations, lambdas, generics)

---

## About

**Tester:** Davlatbek Mamadaliev  
**University:** Vistula University, Warsaw  
**Task:** JetBrains Java QA Internship — Exploratory Testing Task  
**IDE Version:** IntelliJ IDEA (latest)