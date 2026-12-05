# Dell Computing Systems Investigation
### Individual Assignment – BSc 1st Semester | Data Science & AI

## Project Overview

This repository contains my individual investigation of the hardware, software and performance characteristics of my Dell Inspiron 15 3520 laptop running Windows 11.

The project is organised into four missions, following the teacher-provided assignment instructions. It combines practical observation, system monitoring, Python-based workload experimentation, data analysis and personal reflection.

The investigation was conducted using Windows 11 Task Manager, System Information, Device Manager and Google Colab.

## Mission 1 – Know Your Machine

This mission investigates the hardware and software configuration of my Dell laptop.

**Areas covered:**
- Processor specifications and CPU cache.
- RAM capacity and memory details.
- Storage type and capacity.
- GPU details – Intel UHD Graphics.
- Network adapters and connectivity.
- Operating system and Windows specifications.

**Evidence:** Original Windows screenshots and documented hardware specifications.

## Mission 2 – Follow a Computing Task

This mission investigates system behaviour while opening and loading multiple Google Chrome tabs, including the BITS Pilani Digital LUMEN website.

**Stages recorded:**
- BEFORE – Initial system baseline.
- DURING – Two recorded loading attempts.
- AFTER – Websites fully loaded.
- ON CLOSING – Observations after closing Chrome.

**Performance indicators:**
- CPU utilisation and speed.
- Memory usage.
- Disk activity.
- Wi-Fi activity.
- GPU utilisation and other Task Manager readings.

**Evidence:** Task Manager screenshots, recorded observations and comparison tables.

## Mission 3 – Explore, Experiment and Build

This mission investigates how workload size affects program execution time using Python in Google Colab.

The experiment performs a sum-of-squares calculation using three workload sizes:

| Workload | Input size |
|---|---:|
| Small | 100,000 |
| Medium | 500,000 |
| Large | 1,000,000 |

Each workload was executed three times using Python's `time.perf_counter()` for elapsed-time measurement.

**Files and experimental results:**

1. `Mission3_Workload_Performance_Investigation_Corrected.ipynb` – Executed Google Colab notebook containing the Python source code and experimental output.

2. `Mission3_Individual_Results.csv` – Nine individual timing measurements.

3. `Mission3_Average_Results.csv` – Average, minimum and maximum execution times.

4. `Mission3_Performance_Graph_Corrected.png` – Corrected comparison graph showing the relationship between workload size and execution time.

**Supporting screenshots:**

- `Mission3_Colab_Environment_Output.png` – Python version, operating system, processor architecture and available CPU cores.
- `Mission3_Workload_Execution_Time_Graph.png` – Performance graph displayed in the Google Colab notebook.
- `Mission3_Performance_Graph_Corrected_Screenshot.png` – Clean, standalone image of the corrected performance graph.

**Important observation:**

The experiment was conducted using Google Colab's remote Linux runtime. Therefore, the recorded execution times represent the Colab environment and are not presented as direct performance measurements of my Dell laptop.

## Mission 4 – Engineering Notebook

This mission presents the conclusions and reflections drawn from the investigation.

It includes:
- Observations and surprising findings.
- Conclusions supported by experimental evidence.
- Limitations of the investigation.
- Possible future experiments.
- A thoughtful computing systems question.
- Personal reflection and AI-use declaration.

## Repository Structure

```text
Dell-Computing-Systems-Investigation/
│
├── README.md
│
├── Mission1_Know_Your_Machine/
│   └── Supporting Windows Evidence
│
├── Mission2_Follow_a_Computing_Task/
│   └── Task Manager Evidence
│
├── Mission3_Explore_Experiment_and_Build/
│   │
│   ├── Mission3_Workload_Performance_Investigation_Corrected.ipynb
│   ├── Mission3_Individual_Results.csv
│   ├── Mission3_Average_Results.csv
│   ├── Mission3_Performance_Graph_Corrected.png
│   │
│   └── Mission3_Screenshots/
│       ├── Mission3_Colab_Environment_Output.png
│       ├── Mission3_Workload_Execution_Time_Graph.png
│       └── Mission3_Performance_Graph_Corrected_Screenshot.png
│
├── Mission4_Engineering_Notebook/
│   └── Reflection_and_AI_Use_Record
│
└── Final_Report/
    └── Dell_Windows11_Computing_Systems_Assignment_MISSIONS_1_TO_4_GPU_AND_CHART_UPDATED.docx
```

## Tools and Technologies Used

- Microsoft Windows 11
- Windows Task Manager
- Windows System Information
- Device Manager
- Python 3
- Google Colab
- Pandas
- Matplotlib
- GitHub

## AI Usage Declaration

ChatGPT was restricted to providing ideas, explanations, technical guidance and assistance in organising the investigation.

The device observations, experimental execution, review of generated results and selection of supporting evidence were performed and checked by me. The experimental measurements were not fabricated using AI.

## Conclusion

This project helped me understand the relationship between computer hardware, software, operating-system behaviour and computational performance. By completing the four missions, I gained practical experience in system monitoring, experimental programming, data interpretation and technical documentation.

The repository preserves the source notebook, experimental results, visual evidence and documentation for review and reproducibility.

**Project:** The Computing Systems Investigator  
**Device:** Dell Inspiron 15 3520  
**Operating System:** Windows 11  
**Course:** BSc 1st Semester – Data Science & AI
