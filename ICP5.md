# In Class Programming: 5

## Problem Statements:

1. Use Sqoop to import and export mySQL Tables to HDFS.
2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
3. Perform three queries from databases.

## Part-1:
### Steps followed:

1. Created Database "ICP5", table "student" and inserted data into it.

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ExportHDFS2Sql.PNG)


![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ExportHDFS2Sql-1.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ExportHDFS2Sql-2.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ExportHDFS2Sql-3.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ExportHDFS2Sql-4.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ImportSql2HDFS.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/ImportSql2HDFS-Output.PNG)

## Part-2:
### Steps followed:


![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-1.PNG)


![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-2.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-3.PNG)


![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-4.PNG)
![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-5.PNG)


![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part2-6.PNG)


## Part-3

1) Used the shakespeare dataset for the query
![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part3-1.PNG)

2) Created tables that loads the dataset and saves the content as words.
![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part3-2.PNG)

![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part3-3.PNG)

3) Here we used the compute statistics functionality provided in hive. This returns the stats about the word_count table which is shown below
![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part3-4.PNG)

4) Using HQL a pattern match is applied to the word_Count table.
![](https://raw.githubusercontent.com/pavankotas/BigDataProgramming/master/ICP5/Images/Part3-5.PNG)

## My Learning Outcomes
Sqoop is one of the more fascinating tool that I have learning from this ICP.
In day to day data mining and data analysis tasks we often need to use frameworks like hdfs and relational databases. In such scenarios to achieve the best of the both worlds tool like sqoop is very crucial. From this exercise I had hands on experience is using the tool.

Another thing that I have learnt and understood more was the HQL (Hive Quer Language).

## Team:

* Dharani Muli
* Chakra Pavan Kumar Kota
* Teja Devarapalli