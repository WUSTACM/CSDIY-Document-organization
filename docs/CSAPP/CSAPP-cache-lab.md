---
title: CSAPP-cache lab思路
order: 6
---

**在此感谢本文主要笔者 25级开发组成员 Chord**

# Cache lab 学习思路

本篇我们将深入了解缓存在一套系统中的工作原理
> 其实从体感上这个 lab 会比前面的 arch 要简单些,况且那么难的都过了,这次会感觉~~轻松不少~~

## 文本翻译

老规矩，先翻译一些必要文本。

### README

这是 CS:APP Cache Lab 的实验材料目录。跑测试前，先编译。

```bash
make
```

用下面的命令检查缓存模拟器算得对不对。

```bash
./test-csim
```

矩阵转置既要检查结果，也要统计缓存未命中次数。下面三条命令分别对应三种矩阵尺寸。

```bash
./test-trans -M 32 -N 32
./test-trans -M 64 -N 64
./test-trans -M 61 -N 67
```

也可以用同一个脚本跑完两部分，课程评分时用的也是它。

```bash
./driver.py
```

需要修改并提交的文件有两个。

| 文件 | 用途 |
| --- | --- |
| `csim.c` | 写缓存模拟器 |
| `trans.c` | 写矩阵转置函数 |


其余是实验说明和配套工具。

| 文件 | 用途 |
| --- | --- |
| `Makefile` | 编译缓存模拟器和配套工具 |
| `README` | 实验目录说明 |
| `driver.py` | 调用 `test-csim` 和 `test-trans`，汇总两部分的测试结果 |
| `cachelab.c` | 提供实验用的辅助函数 |
| `cachelab.h` | 实验用的头文件 |
| `csim-ref` | 可直接运行的参考缓存模拟器 |
| `test-csim` | 测试缓存模拟器 |
| `test-trans.c` | 矩阵转置测试程序的源码 |
| `tracegen.c` | 转置测试用来生成访存记录的辅助程序源码 |
| `traces/` | 缓存模拟器测试用的访存记录 |

### Cache Lab 实验要求

#### Part A 写一个缓存模拟器

在 `csim.c` 里写一个程序,给它一份访存记录,让它算出一共发生了多少次命中,未命中和驱逐

参考程序 `csim-ref` 可以拿来对照

1. 先按命令行参数建缓存,`-s` 是组索引的位数,`-E` 是每组的行数,`-b` 是块内偏移的位数,`-t` 指定要读的访存记录,测试会换不同的缓存配置,所以组和行要按参数动态分配
2. 再按顺序模拟每条记录,地址是 64 位的十六进制数,`I` 是取指令,跳过即可,`L` 和 `S` 各算一次访问,`M` 要对同一地址先读再写,算两次,题目保证单次访问不会跨块,所以记录里的 `size` 可以忽略,未命中且目标组已经满了,就换掉这一组中最久没访问过的行(LRU)
3. 全部处理完后,调用 `printSummary(hits, misses, evictions)` 输出统计,`-v` 可以用来逐条打印结果,方便调试,这个选项可以自行决定是否实现

Part A 有 8 个测试,共 27 分。先运行 `make`,再运行 `./test-csim`,就能看到自己的计数和参考结果

#### Part B 优化矩阵转置

在 `trans.c` 里写 `transpose_submit`,保留描述字符串 `"Transpose submission"`,评分程序靠它找到提交的函数,转置结果得先做对,然后才看缓存未命中次数,测试用的是 1 KiB 的直接映射缓存,每块 32 字节,矩阵有 32×32、64×64 和 61×67 三种尺寸,可以各写一套处理方式

局部 `int` 变量最多用 12 个,调用辅助函数时,要把同时在栈上的局部变量一起算进去,不能用 `long` 或位运算绕开这个限制,也不能额外声明数组,动态分配内存,递归或修改输入矩阵 `A`,

Part B 共 26 分,整份实验还有 7 分代码风格分

### trans.c 内的注释翻译

<details>
<summary>点我展开</summary>

```c
/*
 * trans.c - 矩阵转置 B = A^T
 *
 * 每个转置函数的原型必须采用以下形式：
 * void trans(int M, int N, int A[N][M], int B[M][N]);
 *
 * 评分时统计转置函数在容量为 1 KB、块大小为 32 字节的
 * 直接映射缓存上的未命中次数。
 */
#include <stdio.h>
#include "cachelab.h"

int is_transpose(int M, int N, int A[N][M], int B[M][N]);

/*
 * transpose_submit - Part B 提交并评分的转置函数。
 *     请保留描述字符串 "Transpose submission"，
 *     评分程序通过该字符串识别需要评分的转置函数。
 */
char transpose_submit_desc[] = "Transpose submission";
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
}

/*
 * 你可以在下面定义其他转置函数。这里提供了一个简单的实现供入门参考。
 */

/*
 * trans - 用作性能基线的简单转置函数，未经缓存优化。
 */
char trans_desc[] = "Simple row-wise scan transpose";
void trans(int M, int N, int A[N][M], int B[M][N])
{
    int i, j, tmp;

    for (i = 0; i < N; i++) {
        for (j = 0; j < M; j++) {
            tmp = A[i][j];
            B[j][i] = tmp;
        }
    }    

}

/*
 * registerFunctions - 向测试程序注册转置函数。
 *     测试程序运行时会评估每个已注册的函数并汇总其性能，
 *     方便比较不同的转置策略。
 */
void registerFunctions()
{
    /* 注册提交评分的转置函数 */
    registerTransFunction(transpose_submit, transpose_submit_desc); 

    /* 注册其他转置函数 */
    registerTransFunction(trans, trans_desc); 

}

/*
 * is_transpose - 检查 B 是否为 A 的转置。
 *     可以在转置函数返回前调用它，验证转置结果是否正确。
 */
int is_transpose(int M, int N, int A[N][M], int B[M][N])
{
    int i, j;

    for (i = 0; i < N; i++) {
        for (j = 0; j < M; ++j) {
            if (A[i][j] != B[j][i]) {
                return 0;
            }
        }
    }
    return 1;
}
```

</details>

## partA

我们先来完成 partA 的部分

按照 pdf 的翻译指示,我们需要实现与 csim-ref 相同的程序

这里我们可以先试着用 csim-ref 看看输出应该是怎样的
```bash
./csim-ref -v -s 1 -E 1 -b 4 -t traces/dave.trace # 这里 -t traces/dave.trace 是指定用 dave 的访问记录测试
```

得到输出
```txt
L 10,4 miss 
S 18,4 hit 
L 20,4 miss 
S 28,4 hit 
S 50,4 miss eviction 
hits:2 misses:3 evictions:1
```

通过 dave.trace 的访问记录我们可以知道我们对 csim-ref 进行了如下操作
```txt
L(Load 读) S(Store 存)
1.在 0x10 读 4 字节
2.在 0x18 存 4 字节
3.在 0x20 读 4 字节
4.在 0x28 存 4 字节
5.在 0x50 存 4 字节
```

随后经过 csim 的统计我们最后会输出对应内容
```txt
miss(未命中) hit(命中) eviction(驱逐)
1.miss
2.hit
3.miss
4.hit
5.miss eviction
输出统计值: .......
```

可知我们要写的 csim 程序就是用来统计 miss, hit 和 eviction 的工具

对于 miss, hit, eviction 以及缓存相关的工作机制,可以展开下方了解

<details>
<summary>点我展开</summary>

在 cpu 和内存条(主存)之间进行信息交互的时候,两个地方之间进行数据传输的时候总是会有些延迟,而在这等待期间 cpu 本可以处理很多事情,因而为了利用这些时间,我们在 cpu 和主存之间加入了一个中间商-缓存(高速缓存)
> 该缓存结构在 cpu 内部

一般这个缓存空间非常小,但是与 cpu 之间进行数据传输非常的块,能够提高 cpu 的处理效率

### 缓存结构

就跟我们前面讲指令将虚拟地址翻译成物理地址从而取值一样(三级表),缓存也是有自己的一套索引规则

缓存分为 `组` `行` `块`
```txt
缓存由若干组组成,每组有若干行,每个有效的缓存行存放一个来自内存的数据块

每个缓存行除了存放块,还存放两个数据(tag, valid, update)
{
    tag       是块的身份证,用来 cpu 确认是否为需要的块(若是行里换成了别的块,行的 tag 也要变)
    valid     是有效位,告诉 cpu 该行是否为空
    lastUsed 是块的最新访问时间
}

我们查找某一数据时,先根据 Set 下标找到我们要的组,再根据 Tag 一一匹配每一个行,如果 Tag = 当前行的 Tag 且 valid = 1,则该行为我们要找的行,随后通过 Offset 找到我们要的指定数据
```
> 每个缓存行只有一个块,也就是说从行索引取指跟从块索引取值是一样的

现在我们来看看 cpu 具体是怎么取值的

比如 cpu 要访问地址 0x12B6

我们先转成二进制
```txt
0001 0010 1011 0110
```

其中
```txt
000100101 011 0110
   Tag    Set Offset
```

cpu 再根据 Set, Tag, Offset 最终来找到我们的值
> 其中,如果找到对应的缓存行就称为 hit,没有找到就称为 miss

### 缓存工作原理

就像前面说的,缓存的空间有限,为了高效利用这些空间,缓存有自己的一套存放机制

假设我们的缓存为空(预设只有一个组,一个组里只有两行)

第一轮, cpu 向我们发来了读取指令,它在缓存找不到我们要的缓存行,于是返回 miss,这时缓存会在主存读取 cpu 要的数据并存在自己的空间里,然后再把数据交给 cpu,我们不妨记这个块为 A

那么这个时候缓存的结构就是 [A, NULL]

第二轮, cpu 又向我们发来了读取指令,读取的地址跟 A 不相同,所以同上,缓存又新增了一个块,我们不妨记为 B

现在缓存的结构就是 [A, B]

第三轮, cpu 向我们查询 A 的地址,显然现在缓存里存有 A 所以缓存直接把 A 里的数据交给了 cpu,同时更新我们缓存的结构 [B, A]
> 实际上是更新每个块的最新访问时间,不是直接交换位置

第四轮, cpu 向我们查询一个新的地址(我们记为 C),但是现在缓存的空间满了,所以我们只好排出一个我们不用的块来存新块(按照我们预设的结构图就是把最左边的块驱逐(eviction))

所以新的缓存结构为 [A, C]

这就是我们缓存的基本工作原理~~感觉比主存的流水线要好理解~~

### 块的奇妙之处

上面缓存的 存入与驱逐 都是以块为基本操作单位的,这样的操作形式会带来一些你意想不到的好处

假定我们的块占 16字节 也就是 4int,每次缓存向主存索要数据的时候总会带一些其他的数据一起上船(改数据所在的同一个块的数据),这样的话若是 cpu 想再查询该数据附近的其他数据,就不需要再从主存寻找,而是直接从缓存读取,速度会快上不少

同时由于缓存神奇的驱逐机制对于最近读写过的数据,我们不需要再从主存拿也会快上不少
> 这里主讲的是读取的例子,写入也是同理,缓存可以把一个块的数据先在缓存上写好再写回到主存或者内存,从而提高效率(而不是直接在主存或者内存上操作)

</details>

那么我们便开始吧

可以看到 csim.c 的文件内容少的可怜
```C
#include "cachelab.h"

int main()
{
    printSummary(0, 0, 0);
    return 0;
}
```

但是这个 `cachelab.h` 却很关键,按照前面的翻译我们可以知道这个是我们的辅助函数库,有了这个我们就什么都不怕了()

### 读取参数设计

按照要求,我们需要能识别这些参数
```txt
-v 逐条打印结果
-s 组索引的位数
-E 每组的行数
-b 块内偏移
-t 指定要读的访存记录
```
> 这里还可以加个 -h 显示help文本

那么大致的结构设计可以这样
> 默认各位知道参数读取,文件操作的方法,这里不细讲

```C
static const char helpText[] = 
    "Usage: ./csim [-hv] -s <num> -E <num> -b <num> -t <file>\n"
    "Options:\n"
    "   -h         Print this help message.\n"
    "   -v         Optional verbose flag.\n"
    "   -s <num>   Number of set index bits.\n"
    "   -E <num>   Number of lines per set.\n"
    "   -b <num>   Number of block offset bits.\n"
    "   -t <file>  Trace file.\n"
    "\n"
    "Examples:\n"
    "   linux>  ./csim -s 4 -E 1 -b 4 -t traces/yi.trace\n"
    "   linux>  ./csim -v -s 8 -E 2 -b 4 -t traces/yi.trace\n";

int parseInt(const char* text, int minimum, int* target)
{
    errno = 0; // 错误变量
    char* end; // 读取到的数字部分的尾指针
    long value = strtol(text, &end, 10);

    if (errno == ERANGE || end == text || *end != '\0' ||
        value < minimum || value > INT_MAX)
    {
        fprintf(stderr, "Invalid argument: %s\n", text);
        return 0;
    }

    *target = (int)value;
    return 1;
}


int main(int argc, char *argv[])
{
    const char *tracePath = NULL;
    /*
        verbose    是否逐条输出
        setSize    组索引的位数
        lineSize   每组的缓存行数
        offsetSize 块内偏移的位数
    */
    int verbose = 0;
    int setSize = -1, lineSize = -1, offsetSize = -1;

    int option;
    while((option = getopt(argc, argv, "hvs:E:b:t:")) != -1)
    {
        switch(option) 
        {
            case 'h':
                fputs(helpText, stdout);
                return 0;
            case 'v':
                verbose = 1;
                break;
            case 's':
                if(!parseInt(optarg, 0, &setSize))
                {
                    return 1;
                }
                break;
            case 'E':
                if(!parseInt(optarg, 1, &lineSize))
                {
                    return 1;
                }
                break;
            case 'b':
                if(!parseInt(optarg, 0, &offsetSize))
                {
                    return 1;
                }
                break;
            case 't':
                tracePath = optarg;
                if(tracePath == NULL)
                {
                    fprintf(stderr, "Invalid argument: tracePath should not be empty\n");
                    return 1;
                }
                break;
            default:
                return 1;
        }
    }

    if(setSize < 0 || lineSize < 0 || offsetSize < 0 || tracePath == NULL)
    {
        fputs(helpText, stderr);
        return 1;
    }

    // 对 Cache 的操作
    // .......
    return 0;
}
```

通过这样的结构我们就成功获取了输入参数的信息,接下来就是处理了

### 文件处理

接下来我们要处理指定的文件信息,对 `I`,`S`,`L`,`M` 指令做不同的处理

可以用如下结构
```C
typedef struct
{
    int valid;
    uint64_t tag;
    uint64_t lastUsed;
} CacheLine;

typedef struct
{
    int setSize, lineSize, offsetSize;
    CacheLine* lines;

    size_t accessCount;
    
    size_t hits, misses, evictions;
} Cache;

typedef enum
{
    CACHE_HIT,
    CACHE_MISS,
    CACHE_MISS_EVICTION
} AccessResult;

void printAccessResult(AccessResult res)
{
    switch(res)
    {
        case CACHE_HIT:
            fputs(" hit", stdout);
            break;
        case CACHE_MISS:
            fputs(" miss", stdout);
            break;
        case CACHE_MISS_EVICTION:
            fputs(" miss eviction", stdout);
    }
}

// 读取指定文件的内容,并按照指令对缓存进行操作
int replayTrace(const char* tracePath, Cache* cache, int verbose)
{
    FILE* file = fopen(tracePath, "r");
    if(file == NULL)
    {
        perror(tracePath);
        return 1;
    }

    char line[256];
    while(fgets(line, sizeof(line), file) != NULL)
    {
        char op;
        uint64_t address;
        size_t size;

        if(sscanf(line, " %c %" SCNx64 ", %zu", &op, &address, &size) != 3)
        {
            continue;
        }

        if(verbose && op != 'I')
        {
            printf("%c %" PRIx64 ",%zu", op, address, size);
        }

        AccessResult res;
        switch(op)
        {
            case 'L':
            case 'S':
                res = accessCache(address, cache);
                break;
            case 'M':
                res = accessCache(address, cache);
                if(verbose)
                {
                    printAccessResult(res);
                }
                res = accessCache(address, cache);
                break;
            case 'I':
                continue;
        }

        if(verbose)
        {
            printAccessResult(res);
            putchar('\n');
        }
    }

    int readFailed = ferror(file);
    if(readFailed)
    {
        perror(tracePath);
    }

    fclose(file);
    return readFailed ? 1 : 0;
}
```

### 缓存模拟

最后便是对缓存进行模拟也就是我们 accessCache() 函数的实现

通过该函数,实现对 main() 函数的 cache 变量计数以及状态进行更新

所以我们先把 main() 缺失的部分补齐
```C
{
    // ....mian 上面的部分

    Cache cache = {0};
    cache.lines = calloc((1 << setSize) * lineSize, sizeof(CacheLine));
    if(cache.lines == NULL)
    {
        perror("calloc");
        return 1;
    }
    cache.lineSize = lineSize;
    cache.offsetSize = offsetSize;
    cache.setSize = setSize;

    if(!replayTrace(tracePath, &cache, verbose))
    {
        printSummary(cache.hits, cache.misses, cache.evictions);
    }

    free(cache.lines);
    return 0;
}
```

接着实现 accessCache() 函数

```C
// 对缓存进行操作
AccessResult accessCache(uint64_t address, Cache* cache)
{
    // 解析地址,拆分出 tag/set/offset
    // offsetNum 为 offset 的编号不是大小
    uint64_t offsetNum = address >> cache->offsetSize;
    uint64_t tag = offsetNum >> cache->setSize;
    uint64_t setMask = (UINT64_C(1) << cache->setSize) - 1;
    size_t setIndex = offsetNum & setMask;
    CacheLine* set = &cache->lines[setIndex * cache->lineSize];

    size_t now = ++(cache->accessCount); // 当前调用的次数
    CacheLine* empty = NULL;             // 指向空缓存,可作为下一个存放的位置
    CacheLine* oldest = NULL;            // 最久没访问的有效行
    for(int i = 0; i < cache->lineSize; ++i)
    {
        CacheLine* curLine = &set[i];
        if(!curLine->valid)
        {
            if(empty == NULL)
            {
                empty = curLine;
            }
            continue;
        }

        if(curLine->tag == tag)
        {
            ++(cache->hits);
            curLine->lastUsed = now;

            return CACHE_HIT;
        }

        if(oldest == NULL || curLine->lastUsed < oldest->lastUsed)
        {
            oldest = curLine;
        }
    }

    ++(cache->misses);

    CacheLine* target = empty;
    AccessResult res = CACHE_MISS;

    if(target == NULL)
    {
        target = oldest;
        ++(cache->evictions);
        res = CACHE_MISS_EVICTION;
    }

    target->valid = 1;
    target->tag = tag;
    target->lastUsed = now;
    return res;
}
```

### 结算

我们不妨把所有的结合到一起
```C
#include "cachelab.h"
#include <getopt.h>
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>
#include <errno.h>
#include <inttypes.h>

static const char helpText[] = 
    "Usage: ./csim [-hv] -s <num> -E <num> -b <num> -t <file>\n"
    "Options:\n"
    "   -h         Print this help message.\n"
    "   -v         Optional verbose flag.\n"
    "   -s <num>   Number of set index bits.\n"
    "   -E <num>   Number of lines per set.\n"
    "   -b <num>   Number of block offset bits.\n"
    "   -t <file>  Trace file.\n"
    "\n"
    "Examples:\n"
    "   linux>  ./csim -s 4 -E 1 -b 4 -t traces/yi.trace\n"
    "   linux>  ./csim -v -s 8 -E 2 -b 4 -t traces/yi.trace\n";

typedef struct
{
    int valid;
    uint64_t tag;
    uint64_t lastUsed;
} CacheLine;

typedef struct
{
    int setSize, lineSize, offsetSize;
    CacheLine* lines;

    size_t accessCount;
    
    size_t hits, misses, evictions;
} Cache;

typedef enum
{
    CACHE_HIT,
    CACHE_MISS,
    CACHE_MISS_EVICTION
} AccessResult;

int parseInt(const char* text, int minimum, int* target)
{
    errno = 0; // 错误变量
    char* end; // 读取到的数字部分的尾指针
    long value = strtol(text, &end, 10);

    if (errno == ERANGE || end == text || *end != '\0' ||
        value < minimum || value > INT_MAX)
    {
        fprintf(stderr, "Invalid argument: %s\n", text);
        return 0;
    }

    *target = (int)value;
    return 1;
}

// 对缓存进行操作
AccessResult accessCache(uint64_t address, Cache* cache)
{
    // 解析地址,拆分出 tag/set/offset
    // offsetNum 为 offset 的编号不是大小
    uint64_t offsetNum = address >> cache->offsetSize;
    uint64_t tag = offsetNum >> cache->setSize;
    uint64_t setMask = (UINT64_C(1) << cache->setSize) - 1;
    size_t setIndex = offsetNum & setMask;
    CacheLine* set = &cache->lines[setIndex * cache->lineSize];

    size_t now = ++(cache->accessCount); // 当前调用的次数
    CacheLine* empty = NULL;             // 指向空缓存,可作为下一个存放的位置
    CacheLine* oldest = NULL;            // 最久没访问的有效行
    for(int i = 0; i < cache->lineSize; ++i)
    {
        CacheLine* curLine = &set[i];
        if(!curLine->valid)
        {
            if(empty == NULL)
            {
                empty = curLine;
            }
            continue;
        }

        if(curLine->tag == tag)
        {
            ++(cache->hits);
            curLine->lastUsed = now;

            return CACHE_HIT;
        }

        if(oldest == NULL || curLine->lastUsed < oldest->lastUsed)
        {
            oldest = curLine;
        }
    }

    ++(cache->misses);

    CacheLine* target = empty;
    AccessResult res = CACHE_MISS;

    if(target == NULL)
    {
        target = oldest;
        ++(cache->evictions);
        res = CACHE_MISS_EVICTION;
    }

    target->valid = 1;
    target->tag = tag;
    target->lastUsed = now;
    return res;
}

void printAccessResult(AccessResult res)
{
    switch(res)
    {
        case CACHE_HIT:
            fputs(" hit", stdout);
            break;
        case CACHE_MISS:
            fputs(" miss", stdout);
            break;
        case CACHE_MISS_EVICTION:
            fputs(" miss eviction", stdout);
    }
}

// 读取指定文件的内容,并按照指令对缓存进行操作
int replayTrace(const char* tracePath, Cache* cache, int verbose)
{
    FILE* file = fopen(tracePath, "r");
    if(file == NULL)
    {
        perror(tracePath);
        return 1;
    }

    char line[256];
    while(fgets(line, sizeof(line), file) != NULL)
    {
        char op;
        uint64_t address;
        size_t size;

        if(sscanf(line, " %c %" SCNx64 ", %zu", &op, &address, &size) != 3)
        {
            continue;
        }

        if(verbose && op != 'I')
        {
            printf("%c %" PRIx64 ",%zu", op, address, size);
        }

        AccessResult res;
        switch(op)
        {
            case 'L':
            case 'S':
                res = accessCache(address, cache);
                break;
            case 'M':
                res = accessCache(address, cache);
                if(verbose)
                {
                    printAccessResult(res);
                }
                res = accessCache(address, cache);
                break;
            case 'I':
                continue;
        }

        if(verbose)
        {
            printAccessResult(res);
            putchar('\n');
        }
    }

    int readFailed = ferror(file);
    if(readFailed)
    {
        perror(tracePath);
    }

    fclose(file);
    return readFailed ? 1 : 0;
}

int main(int argc, char *argv[])
{
    const char *tracePath = NULL;
    /*
        verbose    是否逐条输出
        setSize    组索引的位数
        lineSize   每组的缓存行数
        offsetSize 块内偏移的位数
    */
    int verbose = 0;
    int setSize = -1, lineSize = -1, offsetSize = -1;

    int option;
    while((option = getopt(argc, argv, "hvs:E:b:t:")) != -1)
    {
        switch(option) 
        {
            case 'h':
                fputs(helpText, stdout);
                return 0;
            case 'v':
                verbose = 1;
                break;
            case 's':
                if(!parseInt(optarg, 0, &setSize))
                {
                    return 1;
                }
                break;
            case 'E':
                if(!parseInt(optarg, 1, &lineSize))
                {
                    return 1;
                }
                break;
            case 'b':
                if(!parseInt(optarg, 0, &offsetSize))
                {
                    return 1;
                }
                break;
            case 't':
                tracePath = optarg;
                if(tracePath == NULL)
                {
                    fprintf(stderr, "Invalid argument: tracePath should not be empty\n");
                    return 1;
                }
                break;
            default:
                return 1;
        }
    }

    if(setSize < 0 || lineSize < 0 || offsetSize < 0 || tracePath == NULL)
    {
        fputs(helpText, stderr);
        return 1;
    }

    Cache cache = {0};
    cache.lines = calloc((1 << setSize) * lineSize, sizeof(CacheLine));
    if(cache.lines == NULL)
    {
        perror("calloc");
        return 1;
    }
    cache.lineSize = lineSize;
    cache.offsetSize = offsetSize;
    cache.setSize = setSize;

    if(!replayTrace(tracePath, &cache, verbose))
    {
        printSummary(cache.hits, cache.misses, cache.evictions);
    }

    free(cache.lines);
    return 0;
}
```

这就是我们 partA 的实现啦!

我们不妨赶紧来试试
```bash
make
./test-csim
```

最后测评 27 分,满分!

## partB

我们现在再打开 `trans.c` 文件

通过前文翻译我们可以知道,我们的任务是对一个转置函数,进行优化,让他的运行效率提高

既然这个是 cache-lab 自然我们的优化方向就是提高 cpu 的命中率,让 miss 尽可能的少发生

我们不妨先来试一下,文件提供的基本实现方法能拿多少分

先装一下 valgrind
```bash
sudo apt install valgrind
```

将 `trans` 内的代码复制到 `transpose_submit`  
然后测试
```bash
make
./test-trans -M 32 -N 32
```

可以得到如下信息
```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:869, misses:1184, evictions:1152

Function 1 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 1 (Simple row-wise scan transpose): hits:869, misses:1184, evictions:1152

Summary for official submission (func 0): correctness=1 misses=1184

TEST_TRANS_RESULTS=1:1184
```

按照教材的评分标准
|矩阵尺寸|满分条件|零分条件|满分|
|:---:|:---:|:---:|:---:|
|32×32|Misses < 300|Misses > 600|8|
|64×64|Misses < 1300|Misses > 2000|8|
|61×67|Misses < 2000|Misses > 3000|10|

显然目前的算法是不符合要求的,为此我们需要进行优化

### 32x32 矩阵优化

整理下目前我们已有的信息
```txt
32x32 矩阵下,缓存容量 1kb
s=5, E=1, b=5 -> 有 32 组,每组 1 缓存行,每个块占 32 字节(也就是 8int)
```

缓存每次都会以块为单位存入,也就是每次取走 8个int 的数据,按照现在的算法
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    // M = 32, N = 32
    int i, j, tmp;
    for (i = 0; i < N; i++)
    {
        for (j = 0; j < M; j++)
        {
            tmp = A[i][j];
            B[j][i] = tmp;
        }
    } 
}
```

目前 A 每次都是按照一个块一个块来顺序读取的,符合我们的预期,但是 B 呢?

B 的读取顺序是
```txt
B[0][0]
B[1][0]
B[2][0]
....
```
每次都是不同块的第一个数据,这显然不符合我们的预期

那么有什么方法呢?

这里我们可以采用分块矩阵的思路来优化

已知我们的缓存一共有 32 组,每组 8int,也就是说我们能容下 256 个 int 数据

而我们的矩阵为 32x32,若是按照行来看,一行就有 32 个 int,我们一口气能容下 8 行

如果给每个组一个编号那么
```txt
[0][0~7]   就是组 0
[0][8~15]  就是组 1
.....
[7][24~31] 就是组 31

[8][0~7]   就是组 0
```

你可能会想,既然如此要不直接拉满,一口气读取 32 组数据

我们不妨实际模拟下
```txt
假设 B 的 8×32 个元素已经全部装入缓存
    B 的数据	占用的缓存组
    B[0][0~31]	0, 1, 2, 3
    B[1][0~31]	4, 5, 6, 7
    B[2][0~31]	8, 9, 10, 11
    B[3][0~31]	12, 13, 14, 15
    B[4][0~31]	16, 17, 18, 19
    B[5][0~31]	20, 21, 22, 23
    B[6][0~31]	24, 25, 26, 27
    B[7][0~31]	28, 29, 30, 31
```

第一轮
- 读取 A[0][0~7],驱逐组 0 中的 B
- 保存到 8 个临时变量,
- 写入 B[0~7][0]
- 组 0 发生 Miss,其余 7 组 Hit

第二轮
- 读取 A[1][0~7],驱逐组 4 中的 B
- 保存到 8 个临时变量
- 写入 B[0~7][1]
- 组 4 发生 Miss,其余 7 组 Hit

.....

我们可以发现 hit 率确实提高了不少,但是每次 A 只会对八个组进行操作, B 的其余 24 个组没有被用上,而且容易被驱逐

那么,既然每次缓存会读 8int 我们不妨将矩阵按照 8x8 的格子,分成 16 个分块矩阵,既能提高 hit 率,也能提高我们缓存的利用率
```txt
|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|
```

这样我们先把 A 的一个组放入缓存组0
```txt
miss 1
hit 7
```

随后用临时变量,存入这组的数据到 B
```txt
    B组 0[0]  = a0 = A组 0[0]
    B组 4[0]  = a1 = A组 0[1]
    B组 8[0]  = a2 = A组 0[2]
    B组 12[0] = a3 = A组 0[3]
    B组 16[0] = a4 = A组 0[4]
    B组 20[0] = a5 = A组 0[5]
    B组 24[0] = a6 = A组 0[6]
    B组 28[0] = a7 = A组 0[7]
miss 8
``` 

接着再读 A 的第二个组(组4),驱逐 B 的组4,然后将 A 的数据存入临时变量
```txt
miss 1
hit 7
```

随后将临时数据存入 B
```txt
    B组 0[1]  = a0 = A组 4[0]
    B组 4[1]  = a1 = A组 4[1] # 这里组4现在被 A 占着,所以 B 查询的时候为 miss,需要重新获取
    B组 8[1]  = a2 = A组 4[2]
    B组 12[1] = a3 = A组 4[3]
    B组 16[1] = a4 = A组 4[4]
    B组 20[1] = a5 = A组 4[5]
    B组 24[1] = a6 = A组 4[6]
    B组 28[1] = a7 = A组 4[7]
hit 7
miss 1
```

依次类推

这里你可能会疑惑,为什么要用临时变量存 A 读取的数值

若我们写成
```C
B[i][j] = A[j][i];
```
不行吗?

其实正如上面所展示的过程  
若我们不通过临时变量直接赋值
```txt
    B组 0[1]  = A组 4[0]
    B组 4[1]  = A组 4[1]
    B组 8[1]  = A组 4[2]
    B组 12[1] = A组 4[3]
    B组 16[1] = A组 4[4]
    B组 20[1] = A组 4[5]
    B组 24[1] = A组 4[6]
    B组 28[1] = A组 4[7]
```

到 B组 4[1] = A组 4[1] 时,B 先驱逐了原先 A 的组,进入缓存  
随后 B组 8[1] = A组 4[2] 时,B 又找不到原先 A 的组,于是只好再从主存索取

这样我们会无故多了一些本可以避免的 miss
> 这里AB之间会互相驱逐是因为 A 和 B 在缓存上的映射为同一个组,具体来讲
两个数组的地址差 0x040440a0 - 0x040040a0 = 0x40000 刚好是 256kb 也就是缓存的 256 倍,自然两个数组的映射相同

那么顺着这个思路,我们可以这样设计
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    for (int i = 0; i < N; i += 8)
    {
        for (int j = 0; j < M; j += 8)
        {
            for(int k = i; k < i + 8; ++k)
            {
                int a0 = A[k][j];
                int a1 = A[k][j + 1];
                int a2 = A[k][j + 2];
                int a3 = A[k][j + 3];
                int a4 = A[k][j + 4];
                int a5 = A[k][j + 5];
                int a6 = A[k][j + 6];
                int a7 = A[k][j + 7];
                
                B[j][k] = a0;
                B[j + 1][k] = a1;
                B[j + 2][k] = a2;
                B[j + 3][k] = a3;
                B[j + 4][k] = a4;
                B[j + 5][k] = a5;
                B[j + 6][k] = a6;
                B[j + 7][k] = a7;
            }
        }
    } 
}
```

ok我们不妨再测试一下
```bash
make
./test-trans -M 32 -N 32
```

可以看到
```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:1765, misses:288, evictions:256
```
misses = 288 < 300,成功拿到了满分!

### 64x64 矩阵优化

接着我们来看下 64x64 矩阵的情况
```bash
make
./test-trans -M 64 -N 64
```

```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:3585, misses:4612, evictions:4580

Function 1 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 1 (Simple row-wise scan transpose): hits:3473, misses:4724, evictions:4692

Summary for official submission (func 0): correctness=1 misses=4612

TEST_TRANS_RESULTS=1:4612
```

可以看到缓存的配置没有变,但是 miss 率还是太高了,不符合我们的条件

可见之前的 8x8 优化没有起作用,我们需要特调

那么为什么 miss 率会升高呢?

我们不妨按照 8x8 优化的方案模拟下
```txt
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
|8x8|8x8|8x8|8x8|8x8|8x8|8x8|8x8|
```

我们对第一个 8x8 映射的时候
```txt
B[0][0] -> 组0
B[1][0] -> 组8
B[2][0] -> 组16
B[3][0] -> 组24
B[4][0] -> 组0
```

可见到第 5 行的时候 B 自己就驱逐了自己

与之前的 32x32 不同,这里每行的组变多了,导致我们不能一次处理太大的矩阵

因而,这里我们用 4x4 优化方案进行优化,道理同上,我们可以这样写
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    for (int i = 0; i < N; i += 4)
    {
        for (int j = 0; j < M; j += 4)
        {
            for(int k = i; k < i + 4; ++k)
            {
                int a0 = A[k][j];
                int a1 = A[k][j + 1];
                int a2 = A[k][j + 2];
                int a3 = A[k][j + 3];
                
                B[j][k] = a0;
                B[j + 1][k] = a1;
                B[j + 2][k] = a2;
                B[j + 3][k] = a3;
            }
        }
    } 
}
```

来测试下
```bash
make
./test-trans -M 64 -N 64
```

```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:6497, misses:1700, evictions:1668
```
可见优化确实有效,但还不是我们想要的理想状态,仍然可以继续优化

继续想,我们缓存一次性可以读 8个int 但是这里我们只是对一个 4x4 的矩阵操作,每次读取有 1/2 的空间浪费了,若是我们能利用这些空间,是不是就能提高效率了?

所以我们的设想是,对 8x8 矩阵再细分,细分成 4 个 4x4 矩阵
```txt
|4x4|4x4|
  T1  T2
|4x4|4x4|
  T3  T4
```

这样就可以高效利用缓存了

不过具体的实现需要考虑一些别的因素  
1.T1 可以正常进行转置
2.T2 转置后应放在 T3 的位置,但是若是直接在读取 T1 T2 这一行的时候就放在 T3,由于没有 T3 的缓存我们需要专门读取,那么我们的优化就失效了

那么该怎么做呢?

这里我们可以这样设计 -> 将 T2 转置后矩阵临时存放在 T2 原本的位置,随后在处理 T3 的时候一并将 T2 放回到正确位置

示意图如下
```txt
第一次处理后:(行读取 T1 T2, 列替换 T1 T2)
|T1*|T2*|
|T3|T4|

第二次处理后:(列读取 T3,行读取 T2,行替换 T2 T3)
|T1*|T3*|
|T2*|T4|

第三次处理后:(列读取 T4, 行替换 T4)
|T1*|T3*|
|T2*|T4*|
```

这正是我们设想的步骤,能够最大化利用缓存一次读取 8int 的机制

具体实现如下
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    for (int i = 0; i < N; i += 8)
    {
        for (int j = 0; j < M; j += 8)
        {
            // 第一次处理
            for(int k = i; k < i + 4; ++k)
            {
                // 拿 T1 数据
                int a0 = A[k][j];
                int a1 = A[k][j + 1];
                int a2 = A[k][j + 2];
                int a3 = A[k][j + 3];
                
                // 拿 T2 数据
                int a4 = A[k][j + 4];
                int a5 = A[k][j + 5];
                int a6 = A[k][j + 6];
                int a7 = A[k][j + 7];

                // 存 T1 数据
                B[j][k] = a0;
                B[j + 1][k] = a1;
                B[j + 2][k] = a2;
                B[j + 3][k] = a3;

                // 存 T2 数据
                B[j][k + 4] = a4;
                B[j + 1][k + 4] = a5;
                B[j + 2][k + 4] = a6;
                B[j + 3][k + 4] = a7;
            }

            // 第二次处理
            for(int k = j; k < j + 4; ++k)
            {
                // 拿 T3 数据(列读取)
                int a0 = A[i + 4][k];
                int a1 = A[i + 5][k];
                int a2 = A[i + 6][k];
                int a3 = A[i + 7][k];

                // 拿 T2 数据(行读取)
                int a4 = B[k][i + 4];
                int a5 = B[k][i + 5];
                int a6 = B[k][i + 6];
                int a7 = B[k][i + 7];

                // 存 T3 数据
                B[k][i + 4] = a0;
                B[k][i + 5] = a1;
                B[k][i + 6] = a2;
                B[k][i + 7] = a3;

                // 存 T2 数据
                B[k + 4][i] = a4;
                B[k + 4][i + 1] = a5;
                B[k + 4][i + 2] = a6;
                B[k + 4][i + 3] = a7;
            }

            // 第三次处理
            for(int k = j + 4; k < j + 8; ++k)
            {
                // 拿 T4 数据(列读取)
                int a0 = A[i + 4][k];
                int a1 = A[i + 5][k];
                int a2 = A[i + 6][k];
                int a3 = A[i + 7][k];

                // 存 T4 数据
                B[k][i + 4] = a0;
                B[k][i + 5] = a1;
                B[k][i + 6] = a2;
                B[k][i + 7] = a3;
            }
        }
    }
}
```

赶紧测试下
```bash
make
./test-trans -M 64 -N 64
```

```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:9073, misses:1172, evictions:1140
```

misses = 1140 < 1300,拿到了满分!

### 61x67 不规则矩阵优化

这次显然不太一样

由于矩阵不规则,A B 数组的结构会不太一样

根据每个组号的起始计算公示,我们可以得到每个行的起始组号
```txt
set = ((行号 * 长度 + 列号) / 8) % 32;
```

|行号|A起始组号|B起始组号|
|:---:|:---:|:---:|
|0|0|0|
|1|7|8|
|2|15|16|
|3|22|25|
|4|30|1|
|5|6|9|
|6|13|18|
|7|21|26|
|8|29|3|
|9|4|11|
|10|12|19|
|11|19|28|
|12|27|4|
|13|3|12|
|14|10|21|
|15|18|29|

不难发现每行的组号顺序十分混乱,若是采用分块优化,对于同一行的组数可能不一致
> 一行内可能有 2 组,或者 3 组

由于组号的混乱,对于前面两种的周期性缓存冲突可以有效避免,所以这里我们可以考虑使用,普通的分块优化
> 甚至这次我们都可以不用临时变量来存储数据直接 B[][] = A[][] 了,因为组号不确定,基本上 A 读取也不会跟接下来的 B 在组号上冲突

其实这里有个设计哲学()

我们知道若是想要提高命中率,就要让 B 中缓存行尽可能的利用那些附带的空间,但若是缓存行更新十分频繁,我们读取的 B 的空间还没用上就被覆盖了

所以我们想着在 B 被驱逐之前尽可能地多访问 B 的数据,那么就需要让分块越小越好(这样根据循环,就能读取 B 中更多的数据)

但是同时除了 B 的缓存,我们同样需要 A 的缓存,而对于 A 我们尽可能希望我们一次能读取越多的数据越好(也就是说让分块越大越好)

所以一个希望大,一个希望小,我们需要找到一个权衡点

所以其实这题就是想要我们找出不同分块大小下,最好的一种

考虑到我们缓存只有 32 个组,所以这里我们选择 16x16 的分块规格
> 横向 2-3 组,纵向读取 16 行也就是 16 组,大约占 32-48 组,既能利用空间,同时也能在一定程度上减少缓存冲突

所以这次我们的大致设计如下
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    // 16x16 规格
    for (int i = 0; i < N; i += 16)
    {
        for (int j = 0; j < M; j += 16) 
        {
            for(int k = i; k < i + 16 && k < N; ++k)
            {
                for(int l = j; l < j + 16 && l < M; ++l)
                {
                    B[l][k] = A[k][l];
                }
            }
        }
    }
}
```

赶紧测试下
```bash
make
./test-trans -M 61 -N 67
```

```txt
Function 0 (2 total)
Step 1: Validating and generating memory traces
Step 2: Evaluating performance (s=5, E=1, b=5)
func 0 (Transpose submission): hits:6186, misses:1993, evictions:1961
```

misses = 1993 < 2000,拿了满分!

### 结算

不过这是个统一的测试 lab 所以我们 trans.c 的程序需要对特定情况进行调整  
所以最终我们的结构如下
```C
void transpose_submit(int M, int N, int A[N][M], int B[M][N])
{
    if(M == N && N == 32)
    {
        // 8x8 优化
    }
    else if(M == N && N == 64)
    {
        // 8x8 拆分 4 个 4x4 优化
    }
    else if(M == 61 && N == 67)
    {
        // 16x16 规格优化
    }
    else
    {
        // 正常处理方法
    }
}
```

最后我们带着 partA 对这个 lab 进行个完整的测试
```bash
make
./driver.py
```

```txt
Part A: Testing cache simulator
Running ./test-csim
                        Your simulator     Reference simulator
Points (s,E,b)    Hits  Misses  Evicts    Hits  Misses  Evicts
     3 (1,1,1)       9       8       6       9       8       6  traces/yi2.trace
     3 (4,2,4)       4       5       2       4       5       2  traces/yi.trace
     3 (2,1,4)       2       3       1       2       3       1  traces/dave.trace
     3 (2,1,3)     167      71      67     167      71      67  traces/trans.trace
     3 (2,2,3)     201      37      29     201      37      29  traces/trans.trace
     3 (2,4,3)     212      26      10     212      26      10  traces/trans.trace
     3 (5,1,5)     231       7       0     231       7       0  traces/trans.trace
     6 (5,1,5)  265189   21775   21743  265189   21775   21743  traces/long.trace
    27


Part B: Testing transpose function
Running ./test-trans -M 32 -N 32
Running ./test-trans -M 64 -N 64
Running ./test-trans -M 61 -N 67

Cache Lab summary:
                        Points   Max pts      Misses
Csim correctness          27.0        27
Trans perf 32x32           8.0         8         288
Trans perf 64x64           8.0         8        1172
Trans perf 61x67          10.0        10        1993
          Total points    53.0        53
```

至此,恭喜你完成了 Cache lab 的学习内容