Welcome to the JinYongArena wiki!

# 用Hadoop分析金庸人物关系网

--- 用大数据粗略的分析金庸人物关系网



## 整体结果报告
达到预期目标并完成了选做内容  
![Gephi-OverAll](https://github.com/zyad86/JinYongArena/blob/master/wiki-src/Gephi-OverAll.jpg?raw=true)

### 实验目标描述：
> 金庸的江湖
> 课程设计目标
> 通过一个综合数据分析案例：”金庸的江湖--金庸武侠小说中的任务关系挖掘“，来学习和掌握MapReduce程序设计。通过本课程设计的学习，可以体会如何使用MapReduce完成一个综合性的数据挖掘任务，包括全流程的数据预处理、数据分析、数据后处理等。
> 涉及的编程技能：
> 1.Hadoop中使用第三发JAR包辅助分析   
> 2.掌握简单的MapReduce算法设计:  
>	a) 单词同现算法；  
>	b) 数据整理与归一化算法  
> 	c) 数据排序（选做）  
> 3.掌握带有迭代特性的MapReduce算法设计:   
> 	a) PageRank算法  
> 	b) 标签传播（Label Propagation）算法（选座）
> ...etc  具体见课程设计要求


## 编写环境  
编写环境:		VMware WorkStation 11 Ubuntu  Hadoop 2.7.1 IDEA  
测试编译环境:	macOS Sierra 10.12.6 IDEA 2017  
实际运行集群:	南京大学计算机系pasa大数据集群   
编译依赖包:  
[ansj_seg-5.1.3.jar](https://oss.sonatype.org/content/repositories/releases/org/ansj/ansj_seg/)  
[nlp-lang-1.7.3.jar](https://oss.sonatype.org/content/repositories/releases/org/nlpcn/nlp-lang/)  
[hadoop-common-2.7.1.jar](https://mirrors.tuna.tsinghua.edu.cn/apache/hadoop/common/hadoop-2.7.1/)  
[hadoop-dfs-2.7.1.jar](https://mirrors.tuna.tsinghua.edu.cn/apache/hadoop/common/hadoop-2.7.1/)  
[hadoop-mapreduce-client-core-2.7.1.jar](https://mirrors.tuna.tsinghua.edu.cn/apache/hadoop/common/hadoop-2.7.1/)

![JarDependence](https://github.com/zyad86/JinYongArena/blob/master/wiki-src/Jardependence.jpg?raw=true)
带依赖打包运行在2.7.1的hadoop集群即可

## 实验进展流程图：
Task         | Main   
------------ | ------------
Task1	|	提取人名，清理无关文本（使用已提供的名字册）
Task2	|	人名同现统计
Task3	|	人物关系图构建与特征归一化
Task4	|	基于人物关系图的PageRank计算
Task5	|	数据分析：在人物关系图上的标签传播 并根据结果染色
Task6	|	分析结果整理


## 实现代码模块
Module |  Function
-----|-----
数据预处理 | Task1-Task3 
数据处理-PageRank | Task4
数据处理-LPA  | Task5

#### 代码注解：
1. Txt2name:
	* TransferTask.java: 实现数据与处理方面的mapreduce的job设置，同时将人名列表放入cache中，方便后续的读取。 
	* TransferMapper.java: 完成自定义词典的配置，进行中文分词操作，提取出其中词性为Name的分词(在自定义词典时，将所有要提取的任务名称的词性均置为Name)，提取出人名同现键对，以此作为reducer函数的输入。其中<value,key>为输出，value为人名，key为与其同现过的人名。
	* TransferReducer.java: 以mapper的输出键对作为输入，将同样的键值对进行合并输出类似于<(a,b),time>的键对,以a为主要人物,进行下一步的权重归一化操作，根据不同键值对出现次数的不同，计算权重，将输出格式设为”人名1  人名2：权重2，人名3：权重3……”，各权重值之和为1。

2. PageRank:
	* PageRankDriver.java: 对外接口函数，可通过操作此函数来实现对其余功能的调用，并实现驱动多趟循环的功能
	* GraphBuilder.java: 该java文件主要进行初始化操作，输入的<key,value>为<文本行号，文本内容>，对之进行处理，赋予初始的pr值输出为key：关系有向图节点人名，value:带pr值的从属人名
	* PageRankIter.java: 此java文件包含了pagerank功能函数，，对初始化的pr的值进行迭代工作，参考书上内容后我们设置为迭代次数固定为30次，不对其进行是否收敛的判断以减少工作量。其中mapper函数的输入为上一轮迭代的输出,<key,value>中key为行号，value为每一行的内容，输出<key,value>中，key为人物名，value为更新后的pr值。将mapper的输出传入reducer函数中，输出新一轮迭代后的文件，格式为：”人名1  PR值 人名2:权重2，人名3:权重3,……”。
	* PageRankViewer.java: 主要针对最后一次迭代的结果进行处理，调整其存储结构，只提取<人名，pr值>，将其输出到txt文件中，其中FinalRank中存储最后的PageRank结果。除此之外，在次函数中同时实现了对所有人名pr值的排序工作，将其从大到小一次排序。

3. TagVisual:
	* LPADriver.java: 为对外接口函数，调用此函数可以完成对LPA算法的调用，同时为满足多次迭代操作，在其中设置for循环，实现多趟操作功能。
	* GraphBuilder.java: 对分词后的输出结果进行处理，将其格式设置为：”人名1 Tag |人名2：权重2：Tag2，人名3：权重3：Tag3，……”，在初始化时每个人物的标签设置为其本身。
	* LPA.java: 此文件实现了LPA算法，将上一次迭代的输出文件作为下一次的输入文件，根据权重调整人名1的Tag值，并将其传送给与其相关的人物，监督其也调整Tag值。
	* TagViewer.java: 在LPADriver.java中设置迭代次数为10次,因此TagViewer.java的输入文件为LPA迭代十次后的输出文件。首先自定义一个map存储结构，选取14篇文章中的”主人公”,将其Tag置为1~14后存入map中。对输入文件进行提取工作,(人名，Label)，其中Label值为1~14。此Project主要为可视化操作提供文件输入。

4. Gephi:  
	* 针对1模块输出的txt用python处理得到边的csv，通过2，3模块得到的pr和lpa tag处理得到点的csv。导入后稍加调整即可获得所需图像
	
	
## 具体模块内实现细节：
* Module1 没什么好说的，借助外部jar还是很好写的
* Module2 这部分的pagerank迭代参照书上MapReduce算法部分，结构相同，也没什么好说的，关键就是处理好map和reduce以及定义好处理的数据格式。实现上还需要注意pagerank的溢出和泄露问题，加个判断语句即可。
* Module3 这部分debug时间较长细节处会说

##### Module1:
就不给出详细描述了，详见作业设计中
这里仅仅给出应有的输入输出的图片
![Task1](https://github.com/zyad86/JinYongArena/blob/master/wiki-src/pic/task1.png?raw=true)
![Task2](https://github.com/zyad86/JinYongArena/blob/master/wiki-src/pic/task2.png?raw=true)
![Task3](https://github.com/zyad86/JinYongArena/blob/master/wiki-src/pic/task3.png?raw=true)
对于的处理结果可见处理的中间结果

##### Module2:
PageRank算法



### Contributer:

ID           | Task       
------------ | ------------- 
Ericyz		   | 组长，主要完成LPA部分Debug，数据可视化处理，实验报告总结。    
你爱上的我		| 主要完成PageRank–MapReduce算法设计，LPA-MapReduce算法设计。  
MissAngel		| 主要完成小说中文分词功能，LPA部分Debug，实验报告撰写。  
福克斯四世		| 主要完成小说中文分词功能，实验报告完善，jar包编译调试。



### Reference:
> [金庸的江湖，人物关系分析   Jinyong-Novels-Analysis -Wayne1234  标签算法部分描述很好](https://github.com/Wayne1234/Jinyong-Novels-Analysis)  
> [基于15本金庸小说的人物关系图挖掘  MapReduce-JinYongsWorld  -sunfvrise 代码框架结构很好 分成三个模块](https://github.com/sunfvrise/MapReduce-JinYongsWorld)


