# 📊 Stat Integra: Integer Statistics Calculator

**An interactive statistical calculator that transforms integer sequences into meaningful numerical summaries and visual representations.**

[**🌐 View the Live Demo**](https://etceo.github.io/stat-integra-statistics/)

---

## 📖 Overview

**Stat Integra** is an integer statistics calculator originally developed in Python. It allows users to enter a sequence of positive integers and calculate fundamental statistical measures through custom algorithmic operations.

The original program combines sorting techniques and mathematical computations to transform raw numerical input into structured statistical results. Its functionality was subsequently extended into an interactive, browser-based calculator through an AI-assisted development and prompt engineering workflow.

The web application builds upon the original computational foundation by presenting statistical outputs through organized numerical summaries and visualizations, including a sorted array, boxplot, and normal distribution curve.

By combining algorithmic computation with interactive data presentation, Stat Integra demonstrates how a traditional programming exercise can evolve into a more accessible statistical tool.

### ✨ Key Features

- **Integer Sequence Input:** Enter a sequence of positive integers for statistical analysis.
- **Algorithmic Sorting:** Organize numerical inputs using the sorting logic implemented in the original Python program.
- **Mean Calculation:** Determine the arithmetic average of the input sequence.
- **Median Calculation:** Identify the central value of an ordered dataset.
- **Standard Deviation:** Measure the dispersion of values relative to the mean.
- **Quartile Analysis:** Calculate the first quartile (Q1) and third quartile (Q3).
- **Minimum and Maximum:** Identify the smallest and largest values in the dataset.
- **Sorted Array Visualization:** Display the ordered sequence to make the sorting process and resulting dataset easier to interpret.
- **Boxplot Visualization:** Present the five-number summary—minimum, Q1, median, Q3, and maximum—alongside the mean.
- **Normal Distribution Visualization:** Display a distribution curve with labeled standard deviation intervals to help illustrate the spread of numerical values.
- **Formatted Statistical Results:** Present numerical outputs in a clean, readable format, including standard deviation rounded to two decimal places.

> **Core concept:** Transform a sequence of raw integers into an organized statistical summary supported by algorithmic computation and visual interpretation.

---

## 🧮 Mathematical & Computational Foundation

Stat Integra is built around fundamental descriptive statistics. Its original Python implementation provides the computational foundation for analyzing integer sequences, while the browser-based interface makes the results easier to explore.

### 1. Input Processing & Sorting

Users provide a sequence of positive integers that serves as the input dataset.

The program processes the sequence and applies its sorting logic to organize the values in ascending order. Sorting is an important preliminary operation because several statistical measures—including the median and quartiles—depend on the relative positions of values within an ordered dataset.

### 2. Core Statistical Measures

Stat Integra calculates several foundational measures of central tendency, variability, and distribution.

| Statistical Measure | Description | Mathematical Representation |
|---|---|---|
| **Mean** | Arithmetic average of all values | \(\bar{x}=\frac{\sum x_i}{n}\) |
| **Median** | Middle value of an ordered dataset | Central observation |
| **Standard Deviation** | Measures dispersion around the mean | Depends on variance convention |
| **First Quartile (Q1)** | Lower quartile; 25th percentile | Lower portion of ordered data |
| **Third Quartile (Q3)** | Upper quartile; 75th percentile | Upper portion of ordered data |
| **Minimum** | Smallest observation | \(\min(x)\) |
| **Maximum** | Largest observation | \(\max(x)\) |

*Note: The precise standard deviation convention (population or sample), as well as the quartile calculation method, should be documented according to the original Python implementation.*

### 3. Statistical Visualization

Beyond numerical calculations, the web interface introduces graphical representations that help users interpret the dataset.

**Sorted Array**

Displays the input values in ascending order, providing a direct representation of the sorting result and the ordered dataset used for statistical analysis.

**Boxplot**

Visualizes the distribution's five-number summary:

- Minimum
- First Quartile (Q1)
- Median (Q2)
- Third Quartile (Q3)
- Maximum

The mean is also displayed as an additional statistical reference.

**Normal Distribution Curve**

Provides a graphical representation of the dataset's distribution, with labels indicating the mean and standard deviation intervals.

> **Statistical interpretation:** The normal distribution curve should be understood as a visualization of the data's distribution or an illustrative reference unless the application explicitly fits and validates a normal distribution model. An arbitrary integer dataset is not necessarily normally distributed.

---

## 🧠 The Vision Behind Ethan LLM Works

Stat Integra is part of **Ethan LLM Works**, an independent, self-directed initiative exploring the intersection of Large Language Models (LLMs), software development, and interactive application design.

The initiative is built around a central question:

**How can existing programming projects be transformed into accessible, interactive web applications through structured AI-assisted development?**

Traditional programming projects often begin as standalone scripts, command-line applications, or academic exercises. While these projects demonstrate important computational concepts, their functionality may be less accessible to individuals who do not have the necessary programming environment or technical background.

Ethan LLM Works explores how large language models can help bridge this gap by transforming original Python, Java, and C++ programs into interactive browser-based simulations, calculators, and other computational tools.

Rather than treating AI as a one-step code-generation solution, the initiative uses LLMs as development collaborators throughout an iterative process involving code interpretation, implementation, interface design, testing, and refinement.

### 🎯 Core Objectives

- **Explore LLM-Assisted Development:** Apply large language models to practical software development and rapid application prototyping.
- **Develop Prompt Engineering Workflows:** Structure progressive instructions to guide code conversion, feature implementation, and interface refinement.
- **Bridge Programming and Web Technologies:** Explore how existing algorithmic programs can be translated into accessible browser-based experiences.
- **Connect Computation with Visualization:** Present underlying mathematical and computational processes through intuitive graphical interfaces.
- **Evaluate AI-Generated Implementations:** Review, test, and refine generated applications to improve functional accuracy and usability.
- **Demonstrate Practical AI Applications:** Showcase how LLMs can support the development of interactive tools beyond conventional code-generation exercises.

### 💡 Why Ethan LLM Works?

The initiative is not simply about translating code between programming languages. It explores the broader process of turning existing computational logic into an application that people can interact with and understand.

Each project provides an opportunity to experiment with:

1. Analyzing existing source code and identifying its core functionality.
2. Translating program logic into browser-compatible implementations.
3. Structuring the application around clear user inputs and outputs.
4. Developing visual elements that communicate the underlying computational concepts.
5. Testing edge cases, identifying limitations, and refining functionality.
6. Preparing the resulting application for public access and deployment.

Stat Integra illustrates this philosophy by extending a numerical statistics program into a visual tool that communicates both the calculated results and the structure of the underlying dataset.

---

## ⚙️ Development & Implementation

### Original Python Implementation

The project originated as a Python program designed to process positive integer sequences and calculate fundamental statistical measures.

Its computational foundation includes:

- Processing numerical input sequences.
- Applying custom sorting logic.
- Computing the arithmetic mean.
- Determining the median and quartiles.
- Calculating standard deviation.
- Identifying minimum and maximum values.

These operations form the basis of the calculator's functionality and provide the computational requirements for its browser-based counterpart.

### AI-Assisted Web Conversion

The original Python implementation was subsequently transformed into an interactive HTML-based application through an iterative prompt engineering workflow.

The development process progressed beyond basic code conversion, introducing additional interface elements and graphical representations to improve the application's usability and presentation.

### 🔄 Prompt Engineering & Iterative Design

A key aspect of Stat Integra was the progressive refinement of the web application through targeted prompts.

Rather than requesting the complete application in a single instruction, the workflow introduced functionality and design improvements in stages. Each prompt addressed a specific requirement, allowing the interface to evolve from a basic calculator into a more comprehensive statistical visualization experience.

#### Sample Prompt Engineering

**1. Core Implementation — Python-to-HTML Conversion**

```text
Turn this Python statistics program into a simple HTML website.
```

*Objective: Establish the initial browser-based calculator using the original program as the functional reference.*

**2. Thematic Styling — Mathematical Visual Identity**

```text
Improve the UI of this statistics calculator website to show a math-related background.
```

*Objective: Introduce a visual theme that reflects the application's mathematical and analytical purpose.*

**3. Data Presentation — Sorted Array Visualization**

```text
Display a sorted array for the sorted numbers.
```

*Objective: Make the sorting output visible and provide users with a clearer representation of the processed dataset.*

**4. Statistical Visualization — Boxplot Integration**

```text
Display a boxplot for mean, median, Q1, Q3, min, and max.
```

*Objective: Introduce a graphical representation of the dataset's statistical distribution and key descriptive measures.*

**5. Distribution Analysis — Normal Distribution Curve**

```text
Display a normal distribution curve with labels for standard deviation.
```

*Objective: Expand the calculator's visual output to illustrate the mean and standard deviation intervals.*

**6. Interface Refinement — Form Alignment**

```text
Make the form centered and clean-looking.
```

*Objective: Improve the visual hierarchy and usability of the input area through more consistent alignment and spacing.*

**7. Numerical Formatting — Standard Deviation Precision**

```text
Round the standard deviation to 2 decimal places.
```

*Objective: Improve the readability and consistency of calculated statistical outputs.*

### Development Progression

| Stage | Development Focus | Resulting Enhancement |
|---|---|---|
| 01 | Core implementation | Basic interactive statistics calculator |
| 02 | Visual identity | Mathematics-inspired background and styling |
| 03 | Data presentation | Sorted integer sequence |
| 04 | Statistical visualization | Boxplot with descriptive measures |
| 05 | Distribution analysis | Normal distribution curve and standard deviation labels |
| 06 | Interface refinement | Centered input form and improved layout |
| 07 | Numerical presentation | Standard deviation rounded to two decimal places |

> **Development takeaway:** Effective prompt engineering involves more than generating an initial implementation. It requires progressively defining requirements, evaluating generated results, and refining the application to achieve the intended functionality and user experience.

---

## 🛠️ Technologies & Tools

| Technology / Tool | Application |
|---|---|
| **Python** | Original statistical calculations and algorithmic sorting |
| **HTML** | Browser-based application structure |
| **CSS** | Interface styling, layout, and visual presentation |
| **JavaScript** | Browser-side input processing, calculations, and interactive visualizations |
| **Large Language Models** | AI-assisted code conversion, prompt engineering, and iterative refinement |
| **GitHub Pages** | Website hosting and deployment |

*The original Python implementation and browser-based application may use different underlying implementations of the same computational logic.*

---

## 🚀 Getting Started

### Explore the Live Application

The easiest way to experience Stat Integra is through the deployed web application:

**[🌐 Launch Stat Integra: Integer Statistics Calculator](https://etceo.github.io/stat-integra-statistics/)**

Enter a sequence of positive integers to explore the calculated statistical measures, sorted values, and graphical representations.

### Run the Original Python Program

To explore the original Python implementation locally:

1. Clone or download the repository.
2. Ensure Python is installed on your machine.
3. Navigate to the project directory.
4. Execute the Python script.

```bash
python stat_integra.py
```

*The command assumes the original Python file is named `stat_integra.py`. Replace it with the actual filename if necessary.*

---

## ⚖️ Technical Attribution & Disclaimer

Stat Integra is an independent project developed as part of the broader Ethan LLM Works initiative.

The original Python, Java, and C++ programs featured throughout this initiative are independently developed works. The AI-assisted web interfaces are experimental extensions of those projects, intended to explore the practical applications of large language models in software development and interactive application design.

**Regarding authorship and implementation:**

- The original Python script, statistical logic, and algorithmic implementation are my own work.
- The browser-based interface was developed with assistance from large language models through structured prompting and iterative refinement.
- I do not claim exclusive originality or ownership of AI-generated website code, layouts, or design implementations.
- My contribution includes the original programming work, project direction, requirements definition, prompt engineering, system structuring, implementation evaluation, testing, and refinement.

The resulting application is presented as a proof-of-concept demonstrating AI-assisted development, rapid prototyping, and the transformation of traditional computational programs into interactive web experiences.

It is not represented as an entirely human-authored web codebase or as a production-grade statistical software package.

---

## 👨‍💻 Author

**Ethan E. Lopez**

Independent Developer | Data Science Graduate | AI-Assisted Development Enthusiast

- **Email:** [ethan.lopez.ernesto@gmail.com](mailto:ethan.lopez.ernesto@gmail.com)
- **Live Application:** [Stat Integra: Integer Statistics Calculator](https://etceo.github.io/stat-integra-statistics/)
- **Broader Initiative:** Ethan LLM Works

---

## 🗺️ Potential Future Enhancements

- [ ] Expand input validation and handling of invalid or non-integer values.
- [ ] Support negative integers and additional numerical input types, if desired.
- [ ] Document the sorting algorithm and its computational complexity.
- [ ] Clarify and document population versus sample standard deviation.
- [ ] Document the quartile calculation methodology.
- [ ] Introduce additional statistical measures, such as variance, range, and interquartile range.
- [ ] Improve distribution visualization and distinguish empirical data from theoretical normal distributions.
- [ ] Enhance accessibility and responsive behavior across different devices.

---

## 📈 Final Thoughts

Stat Integra demonstrates how foundational statistical programming can be extended into an interactive computational experience through AI-assisted development.

By combining original algorithmic work with iterative prompt engineering, the project explores how LLMs can help bridge the gap between mathematical computation and accessible visual presentation.

As part of Ethan LLM Works, it represents an ongoing exploration of how existing code can be reimagined through rapid prototyping, thoughtful interface design, and practical applications of large language models.

**Ethan LLM Works — Transforming original code into interactive experiences through AI-assisted development.**
