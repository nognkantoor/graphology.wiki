# Project Outline

## Introduction

The four freedoms are:
  * Freedom 0: The freedom to run the program for any purpose.
  * Freedom 1: The freedom to study and modify the program.
  * Freedom 2: The freedom to copy the program so you can help your neighbor.
  * Freedom 3: The freedom to improve the program, and release your improvements to the public, so that the whole community benefits.

In the field of handwriting analysis, there is no generally available software that meets those four criteria.  This project attempts to remedy that situation.

## Details 

### Spreadsheets 

Open Document Format was chosen for the spreadsheets as it is an ISO standard.  Tools that can utilize this format are freely available.  

These were delivered as LibreOffice.org Templates.

### Databases 

SQLite was chosen as the database. The primary factors in selecting this database engine are:
  * All tables are combined into one file --- easy transportability of individual databases;
  * Platform independence;
    * It has been ported to a number of operating systems;
    * It has been ported to a number of programming languages;

### Stand Alone Tools

The first version of the stand alone tools will be written in Python.
The second version of the stand alone tools will be written in the R Programming Language.
Tools for mobile platforms will be ported to Kotlin.
