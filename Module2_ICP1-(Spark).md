# Module2_ICP1

## Problem Statements:

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.
2. Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
3. Bonus: Looking at the word count example above, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

### Configurations/ steps followed:
**_`1. Installed required Softwares like spark, intelliJ and performed required configurations.`_**
**_`2. Updated SBT file:`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SBT.PNG)

**_`3. Implemented WordCount and InverstedWordCount code base given by instructor.`_**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/WordOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Inverstedoutput1.PNG)

## Part-1
_**1. Performed below transformations.**_

_1. Filter._

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Filter.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/FilterOutput.PNG)


_2. Sorting._

**Input:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Sort.PNG)


**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/SortOutput2.PNG)


_3. Distinct._

**Input:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Input1.PNG)


**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctcode.PNG)

**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/distinctoutput.PNG)


_**2. Performed below Scala Actions.**_

_1. Count._

**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/Actions.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/ActionOutput.PNG)



_2. Take._


**Code:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takecode.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takecode1.PNG)


**Output:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takeoutput.PNG)


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/takeoutput1.PNG)

## Part-2

**Input:**
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/part1input.jpg)

**Code:**
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/part2code.jpg)

**Output:**
![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/part2ouput.jpg)



**_Bonus: _**
Looking at the word count exampleabove, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm

**Code:**

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusCode.PNG)


**Output:**


![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput1.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput2.PNG)

![](https://raw.githubusercontent.com/DharaniMuli/BigDataProgramming/master/Module_2/ICP_1/Images/BonusOutput3.PNG)


## My Learning Outcomes

I understood how spark works. Also learned how write scala program to perform mapreduce functionality. Applied few transformation functions and actions on the given code.

##Video Submission:


## References:
* https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/
* https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
* https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html
* http://spark.apache.org/downloads.html
* http://public-repo-1.hortonworks.com/hdp-win-alpha/winutils.exe