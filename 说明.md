## 一、程序的工作流程
* 完成对全国所有/24网段(至2016年8月约有17万个)和国外在BGP路由表中声明的前缀(至2016年八月约有210万个)的收集(数据的来源是俄勒冈大学的routeviews项目提供的BGP快照)，并生成目的IP地址列表。
* 使用scamper工具，对目的IP地址列表中的IP地址进行并发的traceroute测量。
* 分析上一步traceroute测量得到结果，统计traceroute的路径中出现的IP地址，作为下一步接口合并(将同一路由器上的不同IP接口映射到一起)的输入。
* 使用iffinder工具(基于相同源地址原理的接口合并工具)，对输入中的IP地址进行一系列主动探测，基于探测结果进行接口合并。
* iffinder接口合并结束后，使用midar工具(基于IPID计数器原理的接口合并工具)，对与iffinder同样的输入进行基于主动探测和推断的接口合并。  

## 二、测量结果数据的目录结构
### 参数说明：  
&ensp;&ensp;&ensp;&ensp;`工作目录`是配置文件config.ini中的cwd字段。`测量ID`是系统的8位日期(`date +%Y%m%d`)。`节点ID`是config.ini中自定义的node字段，用于标识本机。保存traceroute中出现的IP地址的文件名是config.ini中的`trace_ip_file`字段。  

### 结果文件的路径：
* traceroute测量原始结果数据 ————路径是`$工作目录/$测量ID.$节点ID.warts`
* traceroute路径中出现的IP地址集合 ————路径是`$工作路径/$trace_ip_file`
* iffinder测量结果 ————路径是`$工作路径/$测量ID.$节点ID.iffinder`
* midar测量结果 ————路径是`$工作路径/run-$测量ID/midar-analysis/midar-noconflicts.sets`  

## 三、关于测量工具的说明
### 关于midar测量工具
  &ensp;&ensp;&ensp;&ensp;midar工具是CAIDA组织的Ken Keys和Young Hyun开发并维护的，支持三种模式：midar-cor，midar-full(local)，midar-full(distributed)  
  &ensp;&ensp;&ensp;&ensp;本程序使用了第二种midar-full(local)模式，适用的问题规模在40000左右。  
  &ensp;&ensp;&ensp;&ensp;midar的运行流程步骤较多，每个步骤由大步骤和子步骤两部分组成。大步骤有"est", "disc", "elim", or "cor"，代表estimation,discover,eliminate，corroboration。小步骤有"-probe"，"-an"，代表probe,analyze。中间结果都被保存在了工作目录中run-$测量ID/路径下的以步骤名称命名的文件夹中。  

(详见http://www.caida.org/tools/measurement/midar/README.midar)