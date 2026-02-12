This repository of code exists for me (Nick Meredith) to quickly organize and reference any plots or data that I made or used. This repository was created in February of 2026, so it is missing all of the work I did as an undergraduate (for COHERENT and LANL). I have attempted to import the graduate work I have done with COHERENT to this repository, though there may be gaps that I only discover once it is too late.

This repository must be updated at least weekly, if not daily. I would like to build a habit of updating it before I finish working each day.

Comments are something you write before you write the code.

Self-documenting code uses clever naming schema and organization to clearly communicate the flow of logic.

Anything belongs in this archive, but the primary design is for plotting data and scripts to be saved adjacent to eachother.

The Plots sub directory contains a list of project directories (YYMM_projectname). Each project directory contains data (in csv format) and accompanying julia scripts for plotting. If more than 10 csv files are saved into one directory, create a sub directory (YYMM_subprojectname). If no scientific delineation can be made, separate the files based on time.

Some csvs may contain data for more than one plotting script, and some scripts may create multiple plots. No script should reference more than one csv file, and it is preferrable for each plotting script to plot 1 (or 1 type of) plot. So ideally the csv file is referenced by 3 or 4 scripts, which each display a different part of the data.

The preferred julia package for plotting is Gadfly. Plots.jl will appear in some of these scripts, but Gadfly offers more customization and should be chosen when possible. Some scripts may be in python or other languages. This is fine, though julia is preferrable.

Do not give any of the csv files or plots to AI, though AI help can be solicited for optimizing plotting scripts (be careful though, AI does not respect intellectual property).