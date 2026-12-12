# Log-File-Analyzer
A C++ Log File Analyzer that uses STL containers to process server logs, analyze log-level frequencies, track IP addresses, filter error messages, search keywords, and calculate requests within specified time intervals. Demonstrates file handling, OOP, and STL concepts.
1. Brief About the Project
The Log File Analyzer is a C++ based application used to read, process, and analyze server log files. It uses STL containers such as Vector, Map, Unordered Map, and Multimap to store and organize log information efficiently.

The project analyzes log levels, tracks frequently occurring IP addresses, displays error messages, searches logs using keywords, and calculates the number of requests within a specified time interval.
2. Project Overview
The main objective of this project is to simplify server log analysis by automatically processing log files and generating useful statistics.

Main operations:
1. Read log data from logfile.txt.
2. Extract timestamp, log level, IP address, and message.
3. Store log entries using STL containers.
4. Calculate log-level frequency.
5. Identify the top 3 IP addresses.
6. Filter and display ERROR messages.
7. Search log messages using keywords.
8. Calculate requests within a specified time window.
3. Overview of Project Files
4. 
File Name	Description
main.cpp	Main function that executes the program and accepts user input.
LogEntry.h	Defines the LogEntry structure to store timestamp, log level, IP address, and message.
LogAnalyzer.h	Contains the LogAnalyzer class declaration and function prototypes.
LogAnalyzer.cpp	Implements log reading, parsing, frequency counting, IP analysis, error filtering, and keyword searching.
logfile.txt	Contains sample server log entries used as input.
README.md	Provides project description, features, compilation steps, and usage instructions.
Makefile	Contains commands to compile the project.

5. Technologies Used
- Programming Language: C++
- Concepts: OOP and STL
- File Handling: ifstream
- Containers: Vector, Map, Unordered Map, Multimap
- Compiler: GCC (g++)
- 
5. Conclusion
This project demonstrates the practical use of C++ STL containers, file handling, and object-oriented programming. It helps analyze server log data, identify errors, track IP addresses, and generate useful statistics efficiently.

Developed by 
Ravulakollu Shirisha

Project : Log file Analyzer
