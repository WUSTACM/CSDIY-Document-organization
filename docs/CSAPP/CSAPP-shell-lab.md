---
title: CSAPP-shell lab思路
order: 7
---

**在此感谢本文主要笔者 25级开发组成员 Chord**

# shell lab 学习思路

这次我们来学习 shell 与内核的神奇之处,当然在我们完成 lab 的过程中,也会带着了解下异步的处理方法,和编程习惯

## 导入文本翻译

老规矩先翻译文本

### README 翻译

文件说明
|文件名|说明|
|:---:|:---:|
|Makefile|编译你的 Shell 程序并运行测试|
|README|本说明文件|
|tsh.c|你需要编写并最终提交的 Shell 程序|
|tshref|参考 Shell 的二进制可执行文件|

以下文件用于测试你的 Shell
|文件名|说明|
|:---:|:---:|
|sdriver.pl|由测试轨迹驱动的 Shell 测试程序|
|trace*.txt|用于控制 Shell 测试驱动程序的 15 个测试轨迹文件|
|tshref.out|参考 Shell 在全部 15 个测试轨迹下的示例输出|

由测试轨迹文件调用的小型 C 程序
|文件名|说明|
|:---:|:---:|
|myspin.c|接收参数 n,并持续忙等待 n 秒|
|mysplit.c|创建一个子进程,该子进程持续忙等待 n 秒|
|mystop.c|持续忙等待 n 秒,然后向自身发送 SIGTSTP 信号|
|myint.c|持续忙等待 n 秒,然后向自身发送 SIGINT 信号|

### 指导书的部分翻译

为了帮助你开始实验,我们已经实现了一些不太重要的函数,你的任务是完成下面列出的,尚未实现的函数

#### 需实现的功能

作为参考,我们还列出了参考答案中各函数的大致代码行数,其中包含了大量注释
|函数|功能|代码行|
|:---:|:---:|:---:|
|eval|解析并解释命令行的主函数|70|
|builtin_cmd|识别并执行内置命令:quit、fg、bg 和 jobs|25|
|do_bgfg|实现 bg 和 fg 内置命令|50|
|waitfg|等待前台作业完成|20|
|sigchld_handler|捕获 SIGCHLD 信号|80|
|sigint_handler|捕获 SIGINT(Ctrl+C)信号|15|
|sigtstp_handler|捕获 SIGTSTP(Ctrl+Z)信号|15|

要运行你自己的 Shell,可以在命令行中输入
```txt
make
unix> ./tsh
tsh> [在这里输入交给你的 Shell 执行的命令]
```

#### 测试文件

sdriver.pl 程序会将一个 Shell 作为子进程运行,根据测试轨迹文件(Trace File)的指示向它发送命令和信号,然后捕获并显示该 Shell 的输出

例如,你可以使用以下命令,通过 trace01.txt 测试自己的 Shell
```bash
unix> ./sdriver.pl -t trace01.txt -s ./tsh -a "-p"
```
> 其中, -a "-p" 参数告诉你的 Shell 不要输出提示符

#### shell 概述,以及格式规范

以下是 shell 的概述,和 tsh 格式规范内容
<details>

<summary>点我展开</summary>

Shell 是一种交互式命令行解释器,它代表用户运行程序

Shell 会不断重复以下过程:打印提示符,等待从标准输入(stdin)读取一条命令行,然后根据命令行中的内容执行相应的操作

命令行由一系列以空白字符分隔的 ASCII 文本单词组成

命令行中的第一个单词,要么是内置命令的名称,要么是某个可执行文件的路径名,剩余的单词则是命令行参数

如果第一个单词是内置命令,那么 Shell 会立即在当前进程中执行该命令

否则,Shell 会将这个单词视为可执行程序的路径名,在这种情况下,Shell 会创建(fork)一个子进程,然后在该子进程的上下文中加载并运行这个程序

由解释同一条命令行而创建的所有子进程,统称为一个作业(Job)

通常,一个作业可以由多个通过 Unix 管道(Pipe)连接起来的子进程组成

如果命令行以 & 符号结尾,那么这个作业将在后台运行

这意味着 Shell 不需要等待该作业终止,就可以打印提示符并等待下一条命令行

否则,该作业将在前台运行,这意味着 Shell 必须等待该作业终止,然后才能等待下一条命令行

因此，在任意时刻
```txt
最多只能有一个作业在前台运行
可以有任意数量的作业在后台运行
```

例如,输入以下命令
```bash
tsh> jobs
```
会使 Shell 执行内置的 jobs 命令

输入以下命令
```bash
tsh> /bin/ls -l -d
```
会使 ls 程序在前台运行

按照惯例,Shell 必须保证当程序开始执行其 main 函数时
```C
int main(int argc, char *argv[])
```

参数 argc 和 argv 具有以下值
```txt
argc == 3

argv[0] == "/bin/ls"
argv[1] == "-l"
argv[2] == "-d"
```

或者,输入以下命令
```bash
tsh> /bin/ls -l -d &
```
就会使 ls 程序在后台运行

作业控制(Job Control)  
Unix Shell 支持作业控制的概念,它允许用户在前台和后台之间移动作业,并改变作业中进程的状态
```txt
- Running:    运行
- Stopped:    停止
- Terminated: 终止
```

按下 Ctrl+C 会向前台作业中的每一个进程发送 SIGINT 信号
> SIGINT 信号的默认行为是终止进程

类似地，按下 Ctrl+Z 会向前台作业中的每一个进程发送 SIGTSTP 信号
> SIGTSTP 信号的默认行为是使进程进入停止状态,进程会一直保持该状态,直到接收到 SIGCONT 信号而被唤醒

Unix Shell 还提供了各种支持作业控制的内置命令,例如

|命令|功能|
|:---:|:---:|
|jobs|列出正在运行和已经停止的后台作业|
|`bg <job>`|将已经停止的后台作业转换为正在运行的后台作业|
|`fg <job>`|将已经停止或正在运行的后台作业转换为正在运行的前台作业|
|`kill <job>`|终止一个作业|

tsh 的功能规范  
你编写的 tsh Shell 应当具备以下功能

1. 提示符

提示符应当是字符串 "tsh> ",注意末尾有一个空格

2. 命令行解析与执行

用户输入的命令行应当由一个名称和零个或多个参数组成,各部分之间由一个或多个空格分隔

如果该名称是内置命令,那么 tsh 应当立即处理它,然后等待下一条命令行

否则,tsh 应当认为该名称是一个可执行文件的路径,并在一个初始子进程的上下文中加载和运行该程序

3. 不需要实现管道与重定向

tsh 不需要支持管道 `|`,也不需要支持输入输出重定向 `<` 和 `>`

4. 信号处理

按下 Ctrl+C 或 Ctrl+Z 时,应当向当前前台作业及其所有后代进程发送相应的 SIGINT 或 SIGTSTP 信号

例如,也需要向该作业通过 fork 创建的子进程发送信号

如果当前不存在前台作业,那么该信号不应产生任何效果

5. 前后台运行

如果命令行以 & 结尾,那么 tsh 应当在后台运行该作业。

否则,应当在前台运行该作业

6. 作业标识

每个作业都可以通过以下两种方式之一进行标识

|标识|含义|
|:---:|:---:|
|PID(Process ID)|进程 ID|
|JID(Job ID)|由 tsh 分配的正整数作业 ID|

在命令行中,JID 应当使用 % 作为前缀

例如
```txt
5     # 表示 PID 为 5
%5    # 表示 JID 为 5
```
> 我们已经为你提供了操作作业列表所需要的全部函数

7. 内置命令

tsh 应当支持以下内置命令

|命令|功能|
|:---:|:---:|
|quit|终止 Shell|
|jobs|列出所有后台作业|
|`bg <job>`|向指定作业发送 SIGCONT 信号,使其恢复执行,并在后台运行|
|`fg <job>`|向指定作业发送 SIGCONT 信号,使其恢复执行,并在前台运行|
> 其中,bg 和 fg 的作业参数既可以是 PID,也可以是 JID

8. 回收僵尸进程

tsh 应当回收(Reap)所有属于自己的僵尸子进程(Zombie Children)

如果某个作业因为接收到一个未被其捕获的信号而终止,那么 tsh 应当识别这一事件,并打印一条消息,其中包含该作业的 PID 和导致其终止的信号描述

</details>

#### 提示

以下是提示内容

<details>

<summary>点我展开</summary>

实验提示  
1. 阅读教材  
仔细阅读教材第八章(Exceptional Control Flow,异常控制流)的每一个字

2. 循序渐进地进行测试  
使用测试轨迹文件来指导你的 Shell 开发过程

从 trace01.txt 开始,确保你的 Shell 产生与参考 Shell 完全相同的输出

然后继续完成 trace02.txt,以此类推

3. 可能用到的系统调用  
以下函数将会非常有用
```txt
waitpid()
kill()
fork()
execve()
setpgid()
sigprocmask()
```

此外,waitpid 函数的以下两个选项也会很有用
```txt
WUNTRACED
WNOHANG
```

4. 向整个进程组发送信号  
当你实现信号处理函数(Signal Handler)时,务必将 SIGINT 和 SIGTSTP 信号发送给整个前台进程组(Foreground Process Group)
> 具体来说,在调用 kill 函数时,应当使用 -pid 而不是 pid 作为参数

sdriver.pl 程序会专门测试这一错误

5. 合理分配 waitfg 和 sigchld_handler 的工作  
本实验的一个难点是,如何在 waitfg 和 sigchld_handler 两个函数之间分配工作

我们推荐以下方法
```txt
在 waitfg 中,使用一个包含 sleep 函数的循环来等待
在 sigchld_handler 中,只使用一处对 waitpid 的调用
```
> 虽然也存在其他解决方案,例如在 waitfg 和 sigchld_handler 中都调用 waitpid,但这些方案可能会让人感到非常困惑

将所有子进程回收工作集中在信号处理函数中会更加简单

6. 避免竞争条件(Race Condition)  
在 eval 函数中,父进程必须在调用 fork 创建子进程之前,使用 sigprocmask 阻塞 SIGCHLD 信号

然后,在通过调用 addjob 将子进程添加到作业列表之后,再次使用 sigprocmask 解除对这些信号的阻塞

由于子进程会继承父进程的信号阻塞向量,因此子进程必须确保在执行新程序之前,解除对 SIGCHLD 信号的阻塞

父进程之所以需要以这种方式阻塞 SIGCHLD 信号,是为了避免以下竞争条件

```txt
子进程在父进程调用 addjob 之前,就已经被 sigchld_handler 回收,并因此从作业列表中移除 # 未阻塞 SIGCHLD 时可能发生这种的情况
```

7. 不要运行复杂的终端程序  
诸如以下程序会对终端设置进行一些特殊操作
```txt
more
less
vi
emacs
```
> 不要在你自己的 Shell 中运行这些程序

请使用简单的,基于文本的程序,例如
```txt
/bin/ls
/bin/ps
/bin/echo
```

8. 为子进程创建独立的进程组  
当你从标准 Unix Shell 中运行自己编写的 Shell 时,你的 Shell 正在前台进程组中运行

如果你的 Shell 随后创建了一个子进程,那么默认情况下,该子进程也将成为这个前台进程组的成员

由于按下 Ctrl+C 会向前台进程组中的每一个进程发送 SIGINT 信号,因此按下 Ctrl+C 将会同时向你的 Shell,以及由你的 Shell 创建的所有进程发送 SIGINT 信号
> 这显然是不正确的

解决方法如下
```txt
在调用 fork 之后,调用 execve 之前,子进程应当调用
    setpgid(0, 0);

这会将子进程放入一个新的进程组中,该进程组的 ID 与子进程的 PID 相同

这能够确保原来的前台进程组中只剩下一个进程,也就是你的 Shell

当你按下 Ctrl+C 时,Shell 应当捕获由此产生的 SIGINT 信号,然后将该信号转发给相应的前台作业

更准确地说,是转发给包含该前台作业的进程组
```

</details>

## shell 实现

可以看到这次我们的项目结构非常简单,除了一堆测试文件,我们只需要对 tsh.c 进行编辑就可以了
> 最终实现的效果,我们可以以 tshref 来作为参考

那么接下来我们不妨按照 trace 的测试顺序,依次来实现各个 shell 的指令吧!

### tsh.c 结构初步分析

由于这个 lab 我们所有的修改都在 tsh.c,所以我们在正式开始前先来熟悉下这个代码的结构

我们先来看下全局变量
|变量|作用|
|:---:|:---:|
|environ|环境变量,用来存储必要的环境信息|
|prompt|提示符|
|verbose|是否为调试状态(默认 0)|
|nextjid|分配的下一个作业的id|
|sbuf|字符串缓冲区|
|job|作业列表(数据类型为 job_t 结构体)|

当然我们主要分析的还是 main() 函数

先来看第一个部分
```C
int main(int argc, char **argv) 
{
    char c;
    char cmdline[MAXLINE];
    int emit_prompt = 1; /* emit prompt (default) */

    /* Redirect stderr to stdout (so that driver will get all output
     * on the pipe connected to stdout) */
    dup2(1, 2);
}
```

前三个变量分别是

|变量|作用|
|:---:|:---:|
|c|命令行解析的结果|
|cmdline|存储一整条命令|
|emit_prompt|是否输出 Shell 提示符(默认 1)|

随后这个 dup2(1, 2) 则是将标准错误输出的目标(stderr)改为与标准输出一致的目标(stdout)
> 一般每个进程启动的时候,都会有三个文件描述符 `stdin` `stdout` `stderr`,这里是让 stdout 和 stderr 在同一个地方输出,便于测试程序捕获

接着来看第二个部分
```C
int main(int argc, char **argv) 
{
    /* Parse the command line */
    while ((c = getopt(argc, argv, "hvp")) != EOF) {
        switch (c) {
        case 'h':             /* print help message */
            usage();
	    break;
        case 'v':             /* emit additional diagnostic info */
            verbose = 1;
	    break;
        case 'p':             /* don't print a prompt */
            emit_prompt = 0;  /* handy for automatic testing */
	    break;
	default:
            usage();
	}
    }
}
```

这里是跟我们之前 cache lab 一样的命令行参数读取,各个作用如下
|参数|作用|
|:---:|:---:|
|h|打印 help 信息|
|v|输出额外的调试信息|
|p|隐藏 Shell 提示符|

接着来看第三部分
```C
int main(int argc, char **argv) 
{
    /* Install the signal handlers */

    /* These are the ones you will need to implement */
    Signal(SIGINT,  sigint_handler);   /* ctrl-c */
    Signal(SIGTSTP, sigtstp_handler);  /* ctrl-z */
    Signal(SIGCHLD, sigchld_handler);  /* Terminated or stopped child */

    /* This one provides a clean way to kill the shell */
    Signal(SIGQUIT, sigquit_handler); 

    /* Initialize the job list */
    initjobs(jobs);
}
```

可以看到这里我们有 4 个注册的信号,通过 Signal() 函数,让我们对不同的信号进行不同的处理,具体如下表
|信号|执行函数|作用|
|:---:|:---:|:---:|
|SIGINT|sigint_handler|终止前台作业|
|SIGTSTP|sigtstp_handler|暂停前台作业|
|SIGCHLD|sigchld_handler|子进程状态通知|
|SIGQUIT|sigquit_handler|退出 Shell|

随后还有初始化作业列表 initjobs(jobs)

这里对 job_t 数据类型稍微细讲下
|成员变量|作用|
|:---:|:---:|
|pid|初始子进程id|
|jid|作业id|
|state|当前状态|
|cmdline|启动作业的原始命令行|
> 状态分为四种: UNDEF 未定义,FG 前台运行,BG 后台运行,ST 暂停

接下来是第四个部分
```C
int main(int argc, char **argv) 
{
    /* Execute the shell's read/eval loop */
    while (1) {

	/* Read command line */
	if (emit_prompt) {
	    printf("%s", prompt);
	    fflush(stdout);
	}
	if ((fgets(cmdline, MAXLINE, stdin) == NULL) && ferror(stdin))
	    app_error("fgets error");
	if (feof(stdin)) { /* End of file (ctrl-d) */
	    fflush(stdout);
	    exit(0);
	}

	/* Evaluate the command line */
	eval(cmdline);
	fflush(stdout);
	fflush(stdout);
    } 
}
```

这里就是主循环部分了
```txt
第一个判断 if (emit_prompt) -> 如果成立则输出 Shell 提示符
第二个判断 if ((fgets(cmdline, MAXLINE, stdin) == NULL) && ferror(stdin)) -> 读取用户输入
第三个判断 if (feof(stdin)) -> 遇到 EOF 则退出

随后正常执行命令 eval(cmdline)
```

这就是我们这个 shell 的基本工作流程

### 函数库

本文件就已经为我们提供了许多有用的函数,我们不妨先看一遍,方便后面使用
|函数|作用|
|:---:|:---:|
|eval|解析并执行用户输入的命令(待补充)|
|builtin_cmd|判断命令是否为内置命令(待补充)|
|do_bgdf|恢复作业并调整其前后台状态(待补充)|
|waitfg|等待指定作业不再处于前台运行状态(待补充)|
|sigchld_handler|处理子进程状态变化|
|sigtstp_handler|捕获 SIGTSTP 信号|
|sigint_handler|捕获 SIGINT 信号|
|parseline|将命令行拆分为 argv 参数数组,并判断是否为后台作业|
|sigquit_handler|捕获 SIGQUIT 信号|
|clearjob|清空指定作业中的数据|
|initjobs|初始化整个作业数组|
|maxjid|查找当前作业列表中最大的 JID|
|addjob|向作业列表中添加一个新作业|
|deletejob|根据 PID 从作业列表中删除指定作业|
|fgpid|获取当前前台作业的 PID|
|getjobpid|根据 PID 查找对应的作业|
|getjobjid|根据 JID 查找对应的作业|
|pid2jid|根据 PID 获取对应作业的 JID|
|listjobs|遍历作业列表|
|usage|输出 Shell 的 help 内容|
|unix_error|根据 errno 输出系统错误信息|
|app_error|输出程序自定义的错误信息|
|handler_t|定义信号处理函数的函数类型|
|Signal|用于注册指定信号的处理函数|

### trace1 CLOSE 测试

我们不妨先跑个测试,看下效果
```bash
make
./sdriver.pl -t trace01.txt -s ./tsh -a "-p"
```

给我们的效果

```bash
#
# trace01.txt - Properly terminate on EOF.
#
```

看起来第一个测试并没有什么要输出的,就是希望我们能正常实现程序的进入和退出,我们可以去看看目前 tsh.c 是怎么实现的

在 main 函数里
```C
if (feof(stdin))
{ /* End of file (ctrl-d) */
    fflush(stdout);
    exit(0);
}
```

看起来 tsh 本身就已经实现了程序的退出,所以第一个测试我们并不需要做任何修改

### trace2 创建 quit 进程

可以先看下 trace2 用了什么指令
```txt
quit
WAIT
```
显然这个 quit 指令,在我们目前这个 shell 里面并不存在

这里就要我们实操了,按照我们的正常流程, quit 最后会落在 eval(),也就是正常执行指令的函数里

目前这个 eval() 函数是空的,所以我们要自己加东西

我们不妨设想下,这个 quit 在 eval() 里面应该是怎么个流程

根据函数表,我们大概要这么设计
```txt
1.parseline 解析指令
2.builtin_cmd 判断为内置指令
3.直接退出程序
```

由于 eval() 和 builtin_cmd() 函数都为空,所以这次我们修改的部分就是这两个

大致结构如下
```C
/* 
 * builtin_cmd - If the user has typed a built-in command then execute
 *    it immediately.  
 * 返回值约定:
 *    1 内置命令执行完毕
 *    0 非内部指令
 */
int builtin_cmd(char **argv) 
{
    if(strcmp(argv[0], "quit") == 0) /* 用户输入 quit 指令 */
    {
        exit(0);
    }

    return 0;     /* not a builtin command */
}

void eval(char *cmdline) 
{
    /* 解析输入的指令 */
    char* argv[MAXARGS];
    parseline(cmdline, argv);

    if(argv[0] == NULL) /* 若输入为空 */
    {
        return;
    }

    /* 判断是否为内置指令 */
    if(builtin_cmd(argv))
    {
        /* 方便后续拓展 */
        return;
    }

    return;
}
```

我们不妨测试下
```bash
make
./sdriver.pl -t trace02.txt -s ./tsh -a "-p"
```

```txt
#
# trace02.txt - Process builtin quit command.
#
```

嗯,效果挺好,这样我们就写好了一个 `quit` 指令

### trace3 创建进程输出 quit

接着我们来看下 trace3
```txt
/bin/echo tsh> quit
quit
```

跟 trace2 的 quit 不一样,这里是想我们写一个前台的 quit 指令

按照约束,我们需要对非内置指令创建一个子进程,然后在子进程里执行 `/bin/echo` 输出 tsh> quit

至于效果我们可以先拿样例程序看一下
```bash
./sdriver.pl -t trace03.txt -s ./tshref -a "-p"
```

```txt
#
# trace03.txt - Run a foreground job.
#
tsh> quit
```

可见,我们输出的结果是 tsh> quit

那么这次我们主要执行的过程如下
```txt
1.parseline 解析指令
2.builtin_cmd 判断不为内置指令
3.fork 一个子进程
4.
{
    1.在子进程解析指令,随后执行 execve 执行外部指令 /bin/echo,如果运行失败则输出报错信息
    2.父进程调用 waitpid 等待回收子进程
}
5.父进程退出程序
```
> 其中 `fork` `execve` `waitpid` 是 linux 提供的调用接口,通过 C 语言我们直接调用

因而这次我们主要修改的是 eval() 函数

具体结构如下
```C
void eval(char *cmdline) 
{
    /* 解析输入的指令 */
    char* argv[MAXARGS];
    parseline(cmdline, argv);

    if(argv[0] == NULL) /* 若输入为空 */
    {
        return;
    }

    /* 判断是否为内置指令 */
    if(builtin_cmd(argv))
    {
        /* 方便后续拓展 */
        return;
    }

    /* 在确认不是内部指令后,创建一个子进程 */
    pid_t pid = fork(); // pid
    if(pid < 0) /* 子进程创建失败 */
    {
        perror("fork"); // 输出错误信息
        return;
    }
    else if(pid == 0) /* 子进程 */
    {
        execve(argv[0], argv, environ); // 若是 execve 正常执行,永不会返回
        unix_error("execve");
    }
    else /* 父进程 */
    {
        if(waitpid(pid, NULL, 0) < 0)
        {
            unix_error("waitpid");
        }
    }

    return;
}
```
> fork() 后子进程的状态与父进程完全一致,所以会同时进行程序的下一条,因而这种根据 pid 来写的分支才能成立

不妨试一下
```bash
make
./sdriver.pl -t trace03.txt -s ./tsh -a "-p"
```

```txt
#
# trace03.txt - Run a foreground job.
#
tsh> quit
```

嗯,符合我们的预期

### trace4 创建后台进程

老规矩,看下 trace 内容
```txt
/bin/echo -e tsh> ./myspin 1 \046
./myspin 1 &
```

看起来这次是想我们实现后台作业的内容了

第一行指令就是我们之前实现的 /bin/echo 输出逻辑

第二行才是我们要实现的新东西
```bash
./myspin 1 &
```

我们先看下样例程序是怎么输出的
```txt
#
# trace04.txt - Run a background job.
#
tsh> ./myspin 1 &
[1] (43484) ./myspin 1 &
```
> 可以看到后台进程会先输出当前进程的 [jid] (uid) 以及命令行

按照要求,也就是创建个后台进程运行我们当前路径下的 myspin 程序,通过对该程序的了解,这是个 sleep 程序,例如我们输入 1 则进程停止 1s

所以我们要先实现后台进程的一套逻辑

为此我们需要修改 eval() 函数

怎么区分进程是前台还是后台呢?

还记得我们的 parseline() 函数吧,它是有返回值的,我们约束 1表示为后台进程, 0表示前台进程

同时由于这里引入了后台进程,我们需要管理 job 列表,所以不能像之前一样只管一个进程了

所以 eval() 我们可以这样改
```C
void eval(char *cmdline)
{
    // ..... 其他部分
    int bg = parseline(cmdline, argv); // bg 表示是否为后台工作

    // ..... 其他部分
    else /* 父进程 */
    {
        if(!addjob(jobs, pid, (bg) ? BG : FG, cmdline)) /* 添加一个工作 */
        { /* 异常情况作业无法创建,删除该进程并回收 */
            kill(pid, SIGKILL);
            waitpid(pid, NULL, 0);
            return;
        }

        if(bg)
        {
            /* 输出后台作业信息 */
            printf("[%d] (%d) %s", pid2jid(pid), pid, cmdline);
        }
        else
        {
            if(waitpid(pid, NULL, 0) < 0)
            {
                unix_error("waitpid");
            }
            deletejob(jobs, pid);
        }
    }
}
```
> 当然这里还存有遗留问题,目前后台进程运行结束后,jobs 并没有与之对应的删除工作,不过目前的 trace4 并没有对此有要求,这需要我们在后续来实现他

现在我们来测试下
```bash
make
./sdriver.pl -t trace04.txt -s ./tsh -a "-p"
```

```txt
#
# trace04.txt - Run a background job.
#
tsh> ./myspin 1 &
[1] (46560) ./myspin 1 &
```

符合我们的预期

### trace5 jobs 输出指令实现

先看看内容
```txt
/bin/echo -e tsh> ./myspin 2 \046
./myspin 2 &

/bin/echo -e tsh> ./myspin 3 \046
./myspin 3 &

/bin/echo tsh> jobs
jobs
```

可以看到,这次的指令由原来的唤起单进程,变成唤起多进程

可见我们这次需要管理并且处理好各个工作的关系

最后还有个 jobs 指令,所以我们需要输出各个 job 的工作状态

我们先看看样例是怎么输出的
```txt
#
# trace05.txt - Process jobs builtin command.
#
tsh> ./myspin 2 &
[1] (20195) ./myspin 2 &
tsh> ./myspin 3 &
[2] (20197) ./myspin 3 &
tsh> jobs
[1] (20195) Running ./myspin 2 &
[2] (20197) Running ./myspin 3 &
```

我们先来实现 jobs 指令吧(w^w)
> 这里 jobs 指令没有什么第三方的路径,显然是个内置指令

这里需要对 builtin_cmd 函数做些修改
```C
int builtin_cmd(char **argv) 
{
    // ....之前的部分
    else if(strcmp(argv[0], "jobs") == 0) /* 用户输入 jobs 指令 */
    {
        listjobs(jobs);
        return 1;
    }
}
```

ok,来看看测试效果
```bash
make
./sdriver.pl -t trace05.txt -s ./tsh -a "-p"
```

```txt
#
# trace05.txt - Process jobs builtin command.
#
tsh> ./myspin 2 &
[1] (21375) ./myspin 2 &
tsh> ./myspin 3 &
[2] (21377) ./myspin 3 &
tsh> jobs
[1] (21375) Running ./myspin 2 &
[2] (21377) Running ./myspin 3 &
```

与样例一致!

### trace6 Ctrl+C 信号接收

老规矩
```txt
/bin/echo -e tsh> ./myspin 4
./myspin 4 

SLEEP 2
INT
```

样例效果
```txt
#
# trace06.txt - Forward SIGINT to foreground job.
#
tsh> ./myspin 4
Job [1] (23298) terminated by signal 2
```

这里开始上难度了,我们先是创建了一个前台进程,执行的是 sleep 4s,但是在程序的第二秒有 `INT` 也就是 ctrl+c 信号传了过来,我们需要模拟进程被终止的过程

还记得在 main() 里面的 Signal(SIGINT,  sigint_handler) 吗?

这是个信号处理函数,当程序传来 SIGINT 信号时,该函数告诉内核去执行 sigint_handler 函数,也就是一会我们要写的地方

所以我们的大致流程如下
```txt
1.模拟器执行 INT
2.传信号 SIGINT 给内核
3.内核让 sigint_handler 工作
4.sigint_handler 让前台进程终止
```

#### sigint_handler 函数实现

所以我们先来写一下 sigint_handler 函数吧
```C
void sigint_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        kill(pid, sig); // 终止进程
    }
    return;
}
```

来看下效果
```bash
make
./sdriver.pl -t trace06.txt -s ./tsh -a "-p"
```

```txt
#
# trace06.txt - Forward SIGINT to foreground job.
#
tsh> ./myspin 4
```

你会发现我们少了个来源信号的输出,我们得赶紧补上

但是这里因为是异步的状态,我们不能直接用 printf 来输出,那么我们该怎么做呢?
> 防止 printf 本身在操作缓冲区时,有另一个 printf 进来,导致未定义行为

其实这里有一套机制
```txt
1.收到 SIGINT 信号
2.sigint_handler() 中的 kill() 转发信号
3.子进程终止
4.内核发送 SIGCHLD 信号
5.sigchld_handler() 获取信号
```
> SIGCHLD 信号是在子进程状态发生变化时被发送,用来告诉父进程有进程需要处理

所以如果要输出的话我们要在 sigchld_handler() 里面写

每次等待进程结束后,子进程会给父进程一个信号,基本的信号有这些
|信号|作用|
|:---:|:---:|
|WIFEXITED|正常退出|
|WIFSIGNALED|信号终止|
|WIFSTOPPED|信号暂停|
|WTERMSIG|获取终止信号|
|WSTOPSIG|获取暂停信号|

所以我们可以这样写
```C
void sigchld_handler(int sig) 
{
    int originErrno = errno; // 保留原始的错误信息,避免被修改

    int status;
    pid_t pid;
    while((pid = waitpid(-1, &status, WNOHANG | WUNTRACED)) > 0)
    {
        struct job_t *job = getjobpid(jobs, pid);
        if(job == NULL) // 排除掉未注册的进程
        {
            continue;
        }

        if(WIFEXITED(status)) // 正常退出
        {
            deletejob(jobs, pid);
        }
        else if(WIFSIGNALED(status)) // 终止
        {
            printf("Job [%d] (%d) terminated by signal %d\n", job->jid, pid, WTERMSIG(status));
            deletejob(jobs, pid);
        }
        else if(WIFSTOPPED(status)) // 暂停
        {
            job->state = ST;
            printf("Job [%d] (%d) stopped by signal %d\n",
                       job->jid, pid, WSTOPSIG(status));
        }
    }

    errno = originErrno; // 恢复原错误信息
    return;
}
```

#### 优化 eval() -> 下放职责给  sigint_handler

还记得我们在 eval() 里对于进程回收和处理吗?

那个时候我们写了一个回收进程的处理,但是由于现在我们有了专门的回收函数,为了避免两个回收导致的 cpu 空转我们需要对原来 eval() 函数进行处理
```C
void eval(char *cmdline)
{
    // ....前面的内容
    if(!addjob(jobs, pid, (bg) ? BG : FG, cmdline)) /* 添加一个工作 */
    { /* 异常情况作业无法创建,删除该进程并回收 */
        kill(pid, SIGKILL);
        /* waitpid(pid, NULL, 0); 删去 */
        return;
    }
    
    if(bg)
    {
        /* 输出后台作业信息 */
        printf("[%d] (%d) %s", pid2jid(pid), pid, cmdline);
    }
    else
    {
        /* if(waitpid(pid, NULL, 0) < 0)
        {
            unix_error("waitpid");
        }
        deletejob(jobs, pid); 原来的代码 */
    
        waitfg(pid); // 现在的代码
    }
}
```
> waitfg() 效果是等待指定作业不再位于前台,目前函数为空,后续我们来实现它

#### 修复 eval() 历史遗留问题 -> 添加信号屏蔽

但是目前我们这个结构有个问题

由于进程的创建(fork) 先于 addjob() 函数,所以在 fork 后父进程和子进程同时进行,我们无法保证父进程里面的 addjob() 函数能先于子进程运行,所以这样容易出现问题 -> 子进程都结束了,父进程才给他创建工作,导致这个工作一直存在,无法处理

为此我们需要设置信号屏蔽
> 让进程屏蔽掉 SIGCHLD 信号再恢复,这样可以保证先创建作业然后再运行,避免发生错误

具体来讲我们可以这样写
```C
void eval(char *cmdline) 
{
    // ....判断完不是内置指令后

    /* 设置屏蔽信号 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD); // 将 SIGCHLD 信号存入 mask
    sigprocmask(SIG_BLOCK, &mask, &prev_mask); // 将当前 mask 存入 prev_mask 同时屏蔽信号

    /* 在确认不是内部指令后,创建一个子进程 */
    pid_t pid = fork(); // pid
    if(pid < 0) /* 子进程创建失败 */
    {
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复屏蔽信号字

        // 输出错误信息
    }
    else if(pid == 0) /* 子进程 */
    {
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复屏蔽信号字

        // 执行 execve 
    }
    else /* 父进程 */
    {
        if(!addjob(jobs, pid, (bg) ? BG : FG, cmdline)) /* 添加一个工作 */
        { /* 异常情况作业无法创建,删除该进程并回收 */
            kill(pid, SIGKILL);
            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
            return;
        }

        if(bg)
        {
            /* 输出后台作业信息 */

            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
        }
        else
        {
            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
            waitpid(pid, NULL, 0);
        }
    }

    return;
}
```

#### waitfg() 函数实现

还记得我们在 eval() 写的 waitfg() 吗?

现在我们要来实现它

waitfg() 的工作原理大致如下
```txt
1.确认当前前台 pid 为我们指定的 pid
2.只要指定的进程仍然是前台作业,Shell 就应该继续等待
```

所以我们大致可以这样写
```C
void waitfg(pid_t pid)
{
    /* 一套信号屏蔽机制 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD);
    sigprocmask(SIG_BLOCK, &mask, &prev_mask);

    while(pid == fgpid(jobs)) /* 当目标进程仍是前台作业时 */
    {
        sigsuspend(&prev_mask); /* 临时替换信号屏蔽字并挂起进程，信号处理结束后自动恢复原屏蔽字 */
    }

    sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
    return;
}
```

这样就实现了前台进程的等待

alright 来测试下呗
```bash
make
./sdriver.pl -t trace06.txt -s ./tsh -a "-p"
```

```txt
#
# trace06.txt - Forward SIGINT to foreground job.
#
tsh> ./myspin 4
Job [1] (30462) terminated by signal 2
```

诶,跟样例一致(^a^)
> 这里处理异步信号是一件很头疼的事,各位可以慢慢消化

### trace7 Ctrl+C 信号进一步约束

看指令
```txt
/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

/bin/echo -e tsh> ./myspin 5
./myspin 5 

SLEEP 2
INT

/bin/echo tsh> jobs
jobs
```

输出
```txt
#
# trace07.txt - Forward SIGINT only to foreground job.
#
tsh> ./myspin 4 &
[1] (30964) ./myspin 4 &
tsh> ./myspin 5
Job [2] (30966) terminated by signal 2
tsh> jobs
[1] (30964) Running ./myspin 4 &
```

看起来这次是希望我们对 ctrl+c 信号做进一步的约束(希望这个信号只对前台进程起作用,后台照旧)

但实际上我们在写 trace6 的时候就已经实现了
```C
void sigint_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    // ....终止进程
}
```

我们是找到前台的 pid 然后终止进程,所以天然符合 trace7 的条件

我们不妨测试看看
```bash
make
./sdriver.pl -t trace07.txt -s ./tsh -a "-p"
```

```txt
#
# trace07.txt - Forward SIGINT only to foreground job.
#
tsh> ./myspin 4 &
[1] (31427) ./myspin 4 &
tsh> ./myspin 5
Job [2] (31429) terminated by signal 2
tsh> jobs
[1] (31427) Running ./myspin 4 &
```

与样例一致!

### trace8 Ctrl+Z 信号实现

命令内容
```txt
/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

/bin/echo -e tsh> ./myspin 5
./myspin 5 

SLEEP 2
TSTP

/bin/echo tsh> jobs
jobs
```

样例
```txt
#
# trace08.txt - Forward SIGTSTP only to foreground job.
#
tsh> ./myspin 4 &
[1] (31817) ./myspin 4 &
tsh> ./myspin 5
Job [2] (31819) stopped by signal 20
tsh> jobs
[1] (31817) Running ./myspin 4 &
[2] (31819) Stopped ./myspin 5
```

指令内容多了个 `TSTP` 是给模拟器的暂停指令,根据约束,我们只对前台进程暂停

由于之前我们在 trace6 就写好了暂停信号的分支
```C
void sigchld_handler(int sig) 
{
    // ...前面的部分
    else if(WIFSTOPPED(status)) // 暂停
        {
            job->state = ST;
            printf("Job [%d] (%d) stopped by signal %d\n",
                       job->jid, pid, WSTOPSIG(status));
        }

    errno = originErrno; // 恢复原错误信息
    return;
}
```
> 与终止不同的是暂停进程需要修改作业的状态 job->state = ST

所以输出部分我们可以不做修改,只需要写一个 sigtstp_handler() 就可以了

#### sigtstp_handler() 函数实现

具体来说,这个函数这样写
```C
void sigtstp_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        kill(pid, sig); // 暂停进程
    }
    return;
}
```
> 其实跟 sigint_handler() 一模一样

kill 会根据传来的 sig 信号自行处理(暂停,终止,恢复)

我们来测试下
```txt
make
./sdriver.pl -t trace08.txt -s ./tsh -a "-p"
```

```txt
#
# trace08.txt - Forward SIGTSTP only to foreground job.
#
tsh> ./myspin 4 &
[1] (32702) ./myspin 4 &
tsh> ./myspin 5
Job [2] (32704) stopped by signal 20
tsh> jobs
[1] (32702) Running ./myspin 4 &
[2] (32704) Stopped ./myspin 5 
^C
```

你会发现进程一直被挂起,显然我们是哪里出了些问题

#### 引入进程组

这里我们要引入进程组的概念
<details>

<summary>点我展开</summary>

在 linux 里每个进程除了有自己的 pid 其实还有个自己的 pgid(Process Group ID)

一个指令可能会有多个进程

例如我们这里的 trace8 在执行完指令后会是如下状态
```txt
进程组 PGID = 1000
┌──────────────────────────────┐
│ tsh       PID = 1000         │
│ myspin 4  PID = 1001  BG     │
│ myspin 5  PID = 1002  FG     │
└──────────────────────────────┘
```

由于 fork() 会让子进程继承父继承的信息,自然他们的 pgid 相同,处于同一个进程组

那么什么样的情况下一个进程组会是孤儿进程组呢?

相比起孤儿进程,孤儿进程组的定义会严格些

如果一个进程组中的所有成员，其父进程要么属于该进程组,要么属于其他会话,那么这个进程组就是孤儿进程组
> 换句话说,如果这个进程组没有父进程能够对其负责以及操控,那么这个进程组就变为孤儿进程组

按照我们 trace8 的模拟
```txt
进程组 PGID = 1000
┌──────────────────────────────┐
│ tsh       PID = 1000         │
│ myspin 4  PID = 1001  BG     │
│ myspin 5  PID = 1002  FG     │
└──────────────────────────────┘
```

此时 myspin4 在后台运行,myspin5 暂停,按照我们的代码逻辑,tsh 可以继续读下一个指令,由于没有下一个指令,所以模拟器 sdriver.pl 向 tsh 关闭了输入,tsh 接收到 EOF 进程结束于是,进程组变成

```txt
进程组 PGID = 1000
┌──────────────────────────────┐  
│ myspin 4  PID = 1001 BG(完成)│
│ myspin 5  PID = 1002 FG(暂停)│
└──────────────────────────────┘
```

myspin5 还等着恢复的信号,但是 tsh 已经结束了进程

sdriver.pl 发现进程组还有未完成的进程,于是一直等待,导致了我们看到的悬挂状态

</details>

可知我们需要为我们创建的进程设置自己的进程组,来避免孤儿进程组的问题

具体来讲我们会这么想
```txt
1.对于每个外部作业,单独开一个进程组
2.让 tsh 管理这些进程组
```

所以这些地方我们需要修改
```C
void eval(char *cmdline)
{
    else if(pid == 0) /* 子进程 */
    {
        if(setpgid(0, 0)) /* 将当前进程归到以自己的 pid 为 pgid 的进程组 */
        {
            unix_error("setpgid");
        }

        // .....剩下的内容
    }
    else /* 父进程 */
    {
        if (setpgid(pid, pid) == -1 && errno != EACCES)
        { /* 若对子进程修改组号失败 */
          /* 且不为 EACCES 情况(当子进程 execve 后父进程再修改组号就会返回该错误) */
            int saved_errno = errno;
            perror("setpgid");

            if (saved_errno != ESRCH)
            { /* 找不到符合目标的子进程,可能是 pid 不存在,或者非所属子进程 */
                kill(pid, SIGKILL); // 终止该进程
            }

            sigprocmask(SIG_SETMASK, &prev_mask, NULL);
            return;
        }

        if(!addjob(jobs, pid, (bg) ? BG : FG, cmdline)) /* 添加一个工作 */
        { /* 异常情况作业无法创建,删除该进程并回收 */
            /* kill(pid, SIGKILL); 原代码*/
            kill(-pid, SIGKILL); // 现代码
            
            // ....其他部分
        }

        // ....其他部分
    }

    return;
}

void sigint_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        /* kill(pid, sig); 原代码*/
        kill(-pid, sig); // 现代码
    }
    return;
}

void sigtstp_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        /* kill(pid, sig); 原代码*/
        kill(-pid, sig); // 现代码
    }
    return;
}
```

接着我们再来看下测试结果吧
```txt
#
# trace08.txt - Forward SIGTSTP only to foreground job.
#
tsh> ./myspin 4 &
[1] (85437) ./myspin 4 &
tsh> ./myspin 5
Job [2] (85439) stopped by signal 20
tsh> jobs
[1] (85437) Running ./myspin 4 &
[2] (85439) Stopped ./myspin 5 
```

正常退出,与结果一致,好耶

### trace9 bg 指令实现

先来看下内容
```txt
/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

/bin/echo -e tsh> ./myspin 5
./myspin 5 

SLEEP 2
TSTP

/bin/echo tsh> jobs
jobs

/bin/echo tsh> bg %2
bg %2

/bin/echo tsh> jobs
jobs
```

输出
```txt
tsh> ./myspin 4 &
[1] (85788) ./myspin 4 &
tsh> ./myspin 5
Job [2] (85790) stopped by signal 20
tsh> jobs
[1] (85788) Running ./myspin 4 &
[2] (85790) Stopped ./myspin 5 
tsh> bg %2
[2] (85790) ./myspin 5 
tsh> jobs
[1] (85788) Running ./myspin 4 &
[2] (85790) Running ./myspin 5
```

显然这次是想我们实现 bg 指令

bg 具体来讲有这些功能
```txt
bg %1      # 通过 JID 指定作业,将暂停作业变为后台运行
bg 1234    # 通过 PID 指定作业,将暂停作业变为后台运行
```

显然这是个内置指令,所以我们需要修改  builtin_cmd()
```C
int builtin_cmd(char **argv) 
{
    else if(strcmp(argv[0], "bg") == 0 ||
            strcmp(argv[0], "fg") == 0) /* 用户输入 bg/fg */
    {
        do_bgfg(argv);
        return 1;
    }
}
```

接着我们来写 do_bgfg() 函数
```C
void do_bgfg(char **argv) 
{
    if(argv[1] == NULL) /* 用户没有输入参数 */
    {
        printf("%s command requires PID or %%jobid argument\n", argv[0]);
        return;
    }

    /* 预处理数据 */
    int isJID = (argv[1][0] == '%');

    char* str = (isJID ? argv[1] + 1 : argv[1]);
    char* end;
    errno = 0;
    long id = strtol(str, &end, 10);
    
    /* 检查参数是否合法 */
    if (!isdigit((unsigned char)str[0]) ||
        end == str ||
        *end != '\0' ||
        errno == ERANGE)
    {/* 排除首字符为空,符号,字母,以及非纯数字等情况 */
        printf("%s: argument must be a PID or %%jobid\n", argv[0]);
        return;
    }

    /* 增加信号屏蔽 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD);
    sigaddset(&mask, SIGINT);
    sigaddset(&mask, SIGTSTP);
    sigprocmask(SIG_BLOCK, &mask, &prev_mask);

    struct job_t *job;
    if(isJID)
    { /* jid 查询方法 */
        job = getjobjid(jobs, (int)id);
    }
    else
    { /* pid 查询方法 */
        job = getjobpid(jobs, (pid_t)id);
    }

    if (job == NULL) /* 判断作业不为空 */
    {
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */

        if (isJID)
        {
            printf("%s: No such job\n", argv[1]);
        }
        else
        {
            printf("(%ld): No such process\n", id);
        }
        return;
    }

    kill(-job->pid, SIGCONT); /* 恢复进程 */
    if(strcmp(argv[0], "bg") == 0) /* 处理 bg 情况 */
    {
        job->state = BG;
        printf("[%d] (%d) %s", job->jid, job->pid, job->cmdline);
    
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */
    }
    else if(strcmp(argv[0], "fg") == 0) /* 处理 fg 情况 */
    {
        job->state = FG;
        pid_t pid = job->pid;

        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */

        waitfg(pid); /* 注:waitfg内部不能有多余信号屏蔽,所以这里先恢复再等待 */
    }

    return;
}
```

大致这样,我们来看下测试结果
```txt
#
# trace09.txt - Process bg builtin command
#
tsh> ./myspin 4 &
[1] (101490) ./myspin 4 &
tsh> ./myspin 5
Job [2] (101495) stopped by signal 20
tsh> jobs
[1] (101490) Running ./myspin 4 &
[2] (101495) Stopped ./myspin 5 
tsh> bg %2
[2] (101495) ./myspin 5 
tsh> jobs
[1] (101490) Running ./myspin 4 &
[2] (101495) Running ./myspin 5 
```

输出一致!

### trace10 fg 指令实现

看下内容
```txt
/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

SLEEP 1
/bin/echo tsh> fg %1
fg %1

SLEEP 1
TSTP

/bin/echo tsh> jobs
jobs

/bin/echo tsh> fg %1
fg %1

/bin/echo tsh> jobs
jobs
```

输出
```txt
#
# trace10.txt - Process fg builtin command. 
#
tsh> ./myspin 4 &
[1] (101865) ./myspin 4 &
tsh> fg %1
Job [1] (101865) stopped by signal 20
tsh> jobs
[1] (101865) Stopped ./myspin 4 &
tsh> fg %1
tsh> jobs
```

这里是要实现 fg 指令,由于我们已经在 trace9 把 fg 指令一带实现了,所以这里可以跳过

看看测试
```txt
#
# trace10.txt - Process fg builtin command. 
#
tsh> ./myspin 4 &
[1] (102189) ./myspin 4 &
tsh> fg %1
Job [1] (102189) stopped by signal 20
tsh> jobs
[1] (102189) Stopped ./myspin 4 &
tsh> fg %1
tsh> jobs
```

结果一致

### trace11 ctrl+c 对进程组的控制实现

看下内容
```txt
/bin/echo -e tsh> ./mysplit 4
./mysplit 4 

SLEEP 2
INT

/bin/echo tsh> /bin/ps a
/bin/ps a
```

输出
```txt
#
# trace11.txt - Forward SIGINT to every process in foreground process group
#
tsh> ./mysplit 4
Job [1] (102508) terminated by signal 2
tsh> /bin/ps a
    PID TTY      STAT   TIME COMMAND
   6427 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session --session=ubuntu
   6443 tty2     Sl+    0:00 /usr/libexec/gnome-session-init-worker ubuntu
 102343 pts/0    Ss     0:00 /usr/bin/bash --init-file /usr/share/code/resources/app/out/vs/workbench/contrib/terminal/common/scripts/shellIntegration-bash.sh
 102505 pts/0    S+     0:00 /usr/bin/perl ./sdriver.pl -t trace11.txt -s ./tshref -a -p
 102506 pts/0    S+     0:00 ./tshref -p
 102525 pts/0    R      0:00 /bin/ps a
```

这里使用了两个新指令, `./mysplit 4` 和 `/bin/ps a`

而 `mysplit` 使我们项目提供的文件,通过观察我们可以发现 `mysplit` 的功能
```txt
1.mysplit 先读取用户的输入参数
2.随后 fork() 一个子进程将输入参数传给 myspin 让 myspin 执行之前的 sleep() 程序
```

也就是说,相比起我们之前的测试程序, mysplit 在自身的子进程上又开了一个子进程,这是我们一次遇到多进程的程序

这会与我们之前的进程组,联系起来

既然这里传入了 ctrl+c 的终止信号,那么我们需要对前台的进程组,做终止反应

庆幸的是我们之前就写好了进程组的逻辑,所以这里我们什么都不用做

接下来再看 /bin/ps a 指令,这是 linux 内置的指令,它能够显示与目前值终端关联的相关进程信息

来看下测试结果
```txt
#
# trace11.txt - Forward SIGINT to every process in foreground process group
#
tsh> ./mysplit 4
Job [1] (62152) terminated by signal 2
tsh> /bin/ps a
    PID TTY      STAT   TIME COMMAND
   5600 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session --session=ubuntu
   5620 tty2     Sl+    0:00 /usr/libexec/gnome-session-init-worker ubuntu
  61964 pts/0    Ss     0:00 /usr/bin/bash --init-file /usr/share/code/resources/app/out/vs/workbench/contrib/terminal/common/scripts/shellIntegration-bash.sh
  62149 pts/0    S+     0:00 /usr/bin/perl ./sdriver.pl -t trace11.txt -s ./tsh -a -p
  62150 pts/0    S+     0:00 ./tsh -p
  62169 pts/0    R      0:00 /bin/ps a
```

我们可以看到 COMMAND 这里没有任何 ./split 指令的进程存在,说明我们进程清除的很成功

自然也符合了这个 trace 的要求

### trace12 ctrl+z 对进程组的控制实现

先看内容
```txt
/bin/echo -e tsh> ./mysplit 4
./mysplit 4 

SLEEP 2
TSTP

/bin/echo tsh> jobs
jobs

/bin/echo tsh> /bin/ps a
/bin/ps a
```

再看输出
```txt
#
# trace12.txt - Forward SIGTSTP to every process in foreground process group
#
tsh> ./mysplit 4
Job [1] (62969) stopped by signal 20
tsh> jobs
[1] (62969) Stopped ./mysplit 4 
tsh> /bin/ps a
    PID TTY      STAT   TIME COMMAND
   5600 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session --session=ubuntu
   5620 tty2     Sl+    0:00 /usr/libexec/gnome-session-init-worker ubuntu
  62767 pts/1    Ss     0:00 /usr/bin/bash --init-file /usr/share/code/resources/app/out/vs/workbench/contrib/terminal/common/scripts/shellIntegration-bash.sh
  62966 pts/1    S+     0:00 /usr/bin/perl ./sdriver.pl -t trace12.txt -s ./tshref -a -p
  62967 pts/1    S+     0:00 ./tshref -p
  62969 pts/1    T      0:00 ./mysplit 4
  62970 pts/1    T      0:00 ./mysplit 4
  62988 pts/1    R      0:00 /bin/ps a
```

可以看到我们的两个 split 进程都暂停了

这个 trace 也是希望我们实现,对前台进程组的暂停效果

well 不过这个同上一个 trace,我们也是在 trace8 的时候就一并实现了对进程组的控制,所以这里不用做任何修改

### trace13 fg 对进程组控制的实现

先看内容
```txt
#
# trace13.txt - Restart every stopped process in process group
#
/bin/echo -e tsh> ./mysplit 4
./mysplit 4 

SLEEP 2
TSTP

/bin/echo tsh> jobs
jobs

/bin/echo tsh> /bin/ps a
/bin/ps a

/bin/echo tsh> fg %1
fg %1

/bin/echo tsh> /bin/ps a
/bin/ps a
```

再看输出
```txt
#
# trace13.txt - Restart every stopped process in process group
#
tsh> ./mysplit 4
Job [1] (64070) stopped by signal 20
tsh> jobs
[1] (64070) Stopped ./mysplit 4 
tsh> /bin/ps a
    PID TTY      STAT   TIME COMMAND
   5600 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session --session=ubuntu
   5620 tty2     Sl+    0:00 /usr/libexec/gnome-session-init-worker ubuntu
  63889 pts/0    Ss     0:00 /usr/bin/bash --init-file /usr/share/code/resources/app/out/vs/workbench/contrib/terminal/common/scripts/shellIntegration-bash.sh
  64067 pts/0    S+     0:00 /usr/bin/perl ./sdriver.pl -t trace13.txt -s ./tshref -a -p
  64068 pts/0    S+     0:00 ./tshref -p
  64070 pts/0    T      0:00 ./mysplit 4
  64071 pts/0    T      0:00 ./mysplit 4
  64088 pts/0    R      0:00 /bin/ps a
tsh> fg %1
tsh> /bin/ps a
    PID TTY      STAT   TIME COMMAND
   5600 tty2     Ssl+   0:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session --session=ubuntu
   5620 tty2     Sl+    0:00 /usr/libexec/gnome-session-init-worker ubuntu
  63889 pts/0    Ss     0:00 /usr/bin/bash --init-file /usr/share/code/resources/app/out/vs/workbench/contrib/terminal/common/scripts/shellIntegration-bash.sh
  64067 pts/0    S+     0:00 /usr/bin/perl ./sdriver.pl -t trace13.txt -s ./tshref -a -p
  64068 pts/0    S+     0:00 ./tshref -p
  64111 pts/0    R      0:00 /bin/ps a
```

可以看到两个 split 进程在重启后进程正常结束了

所以这里是想我们实现 fg 对进程组的控制

当然...我们也提前实现了,所以跳过

### trace 14 错误处理

先看下内容
```txt
#
# trace14.txt - Simple error handling
#
/bin/echo tsh> ./bogus
./bogus

/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

/bin/echo tsh> fg
fg

/bin/echo tsh> bg
bg

/bin/echo tsh> fg a
fg a

/bin/echo tsh> bg a
bg a

/bin/echo tsh> fg 9999999
fg 9999999

/bin/echo tsh> bg 9999999
bg 9999999

/bin/echo tsh> fg %2
fg %2

/bin/echo tsh> fg %1
fg %1

SLEEP 2
TSTP

/bin/echo tsh> bg %2
bg %2

/bin/echo tsh> bg %1
bg %1

/bin/echo tsh> jobs
jobs
```

再看下输出
```txt
#
# trace14.txt - Simple error handling
#
tsh> ./bogus
./bogus: Command not found
tsh> ./myspin 4 &
[1] (65606) ./myspin 4 &
tsh> fg
fg command requires PID or %jobid argument
tsh> bg
bg command requires PID or %jobid argument
tsh> fg a
fg: argument must be a PID or %jobid
tsh> bg a
bg: argument must be a PID or %jobid
tsh> fg 9999999
(9999999): No such process
tsh> bg 9999999
(9999999): No such process
tsh> fg %2
%2: No such job
tsh> fg %1
Job [1] (65606) stopped by signal 20
tsh> bg %2
%2: No such job
tsh> bg %1
[1] (65606) ./myspin 4 &
tsh> jobs
[1] (65606) Running ./myspin 4 &
```

首先我们需要明确一点 `./bogus` 程序不存在,所以按照 trace 的指令我们需要做对应的错误处理

我们先看看需要做哪些错误处理好了
```txt
1. ./bogus    未知程序错误
2. fg         fg 不带参数错误
3. bg         bg 不带参数错误
4. fg a       fg 带错误参数错误
5. bg a       bg 带错误参数错误
6. bg 9999999 id 不存在错误
7. fg 9999999 id 不存在错误
8. fg %2      id 不存在错误
9. bg %2      id 不存在错误
```

上述错误中,我们可以发现 2-9 的错误我们已经在 trace9 实现 do_bgfg() 的时候都避免了,所以我们只需要单独处理 ./bogus 就可以了

还记得 trace3 吗?

我们当时对于外部程序的错误处理是这样的
```C
void eval(char *cmdline)
{
    // .... 前半部分
    else if(pid == 0) /* 子进程 */
    {
        // ....前半部分

        execve(argv[0], argv, environ); // 若是 execve 正常执行,永不会返回
        unix_error("execve");
    }
    // ....后半部分
}
```

也就是说当 execve 运行异常的时候,会返回运行 `unix_error` 输出
```txt
execve: No such file or directory
```

不过根据样例的输出,内容是
```txt
./bogus: Command not found
```

所以我们稍微修改下输出内容
```C
void eval(char *cmdline)
{
    // .... 前半部分
    else if(pid == 0) /* 子进程 */
    {
        // ....前半部分

        execve(argv[0], argv, environ); // 若是 execve 正常执行,永不会返回
        /* unix_error("execve");  原代码*/
        printf("%s: Command not found\n", argv[0]); // 现代码
        exit(1); // 程序异常退出
    }
    // ....后半部分
}
```

测试一下
```txt
#
# trace14.txt - Simple error handling
#
tsh> ./bogus
./bogus: Command not found
tsh> ./myspin 4 &
[1] (25654) ./myspin 4 &
tsh> fg
fg command requires PID or %jobid argument
tsh> bg
bg command requires PID or %jobid argument
tsh> fg a
fg: argument must be a PID or %jobid
tsh> bg a
bg: argument must be a PID or %jobid
tsh> fg 9999999
(9999999): No such process
tsh> bg 9999999
(9999999): No such process
tsh> fg %2
%2: No such job
tsh> fg %1
Job [1] (25654) stopped by signal 20
tsh> bg %2
%2: No such job
tsh> bg %1
[1] (25654) ./myspin 4 &
tsh> jobs
[1] (25654) Running ./myspin 4 &
```

与样例结果相同

### trace 15 全家福(/^o^)

看内容
```txt
/bin/echo tsh> ./bogus
./bogus

/bin/echo tsh> ./myspin 10
./myspin 10

SLEEP 2
INT

/bin/echo -e tsh> ./myspin 3 \046
./myspin 3 &

/bin/echo -e tsh> ./myspin 4 \046
./myspin 4 &

/bin/echo tsh> jobs
jobs

/bin/echo tsh> fg %1
fg %1

SLEEP 2
TSTP

/bin/echo tsh> jobs
jobs

/bin/echo tsh> bg %3
bg %3

/bin/echo tsh> bg %1
bg %1

/bin/echo tsh> jobs
jobs

/bin/echo tsh> fg %1
fg %1

/bin/echo tsh> quit
quit
```

再看输出
```txt
#
# trace15.txt - Putting it all together
#
tsh> ./bogus
./bogus: Command not found
tsh> ./myspin 10
Job [1] (26183) terminated by signal 2
tsh> ./myspin 3 &
[1] (26200) ./myspin 3 &
tsh> ./myspin 4 &
[2] (26202) ./myspin 4 &
tsh> jobs
[1] (26200) Running ./myspin 3 &
[2] (26202) Running ./myspin 4 &
tsh> fg %1
Job [1] (26200) stopped by signal 20
tsh> jobs
[1] (26200) Stopped ./myspin 3 &
[2] (26202) Running ./myspin 4 &
tsh> bg %3
%3: No such job
tsh> bg %1
[1] (26200) ./myspin 3 &
tsh> jobs
[1] (26200) Running ./myspin 3 &
[2] (26202) Running ./myspin 4 &
tsh> fg %1
tsh> quit
```

其实这就是个大型测试 trace 把我们之前的所有内容放在一块测试了下,如果你前面没什么问题,这里自然能通过测试
> 得益于我们写了信号屏蔽,不然这没准会有些竞争的问题

跳过

### trace 16 处理程序自身发送信号的情况

先看内容
```txt
/bin/echo tsh> ./mystop 2 
./mystop 2

SLEEP 3

/bin/echo tsh> jobs
jobs

/bin/echo tsh> ./myint 2 
./myint 2
```

再看输出
```txt
#
# trace16.txt - Tests whether the shell can handle SIGTSTP and SIGINT
#     signals that come from other processes instead of the terminal.
#
tsh> ./mystop 2
Job [1] (26957) stopped by signal 20
tsh> jobs
[1] (26957) Stopped ./mystop 2
tsh> ./myint 2
Job [2] (26991) terminated by signal 2
```

这里用到了剩下的两个程序文件 `mystop` `myint` 是想用来测试我们的 shell 能否处理当程序自身就能处理 `SIGTSTP` 和 `SIGINT` 的时候,能否正常输出

我们不妨分析下
```txt
1.myint 自己等几秒后向自己的进程发送 SIGINT 信号,进程结束
2.sigchld_handler 接收到这种信号,做出对应处理
```

与我们普通的程序不同,这是程序自身发送了信号,所以会绕过 `sigint_handler` 和 `sigtstp_handler` 的处理,所以这题是希望我们的错误输出能在 `sigchld_handler` 处理

....不过嘛,我们早就这么做了
```C
void sigchld_handler(int sig)
{
    // .... 上半部分

    while((pid = waitpid(-1, &status, WNOHANG | WUNTRACED)) > 0)
    {
        // ....上半部分

        else if(WIFSIGNALED(status)) // 终止
        {
            printf("Job [%d] (%d) terminated by signal %d\n", job->jid, pid, WTERMSIG(status));
            deletejob(jobs, pid);
        }
        else if(WIFSTOPPED(status)) // 暂停
        {
            job->state = ST;
            printf("Job [%d] (%d) stopped by signal %d\n",
                       job->jid, pid, WSTOPSIG(status));
        }
    }

    // ....下半部分
}
```

所以这里也不用修改什么

## 结算

最后的整体源码如下
<details>

<summary>点我展开</summary>

```C
/* 
 * tsh - A tiny shell program with job control
 * 
 * <Put your name and login ID here>
 */
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <ctype.h>
#include <signal.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <errno.h>

/* Misc manifest constants */
#define MAXLINE    1024   /* max line size */
#define MAXARGS     128   /* max args on a command line */
#define MAXJOBS      16   /* max jobs at any point in time */
#define MAXJID    1<<16   /* max job ID */

/* Job states */
#define UNDEF 0 /* undefined */
#define FG 1    /* running in foreground */
#define BG 2    /* running in background */
#define ST 3    /* stopped */

/* 
 * Jobs states: FG (foreground), BG (background), ST (stopped)
 * Job state transitions and enabling actions:
 *     FG -> ST  : ctrl-z
 *     ST -> FG  : fg command
 *     ST -> BG  : bg command
 *     BG -> FG  : fg command
 * At most 1 job can be in the FG state.
 */

/* Global variables */
extern char **environ;      /* defined in libc */
char prompt[] = "tsh> ";    /* command line prompt (DO NOT CHANGE) */
int verbose = 0;            /* if true, print additional output */
int nextjid = 1;            /* next job ID to allocate */
char sbuf[MAXLINE];         /* for composing sprintf messages */

struct job_t {              /* The job struct */
    pid_t pid;              /* job PID */
    int jid;                /* job ID [1, 2, ...] */
    int state;              /* UNDEF, BG, FG, or ST */
    char cmdline[MAXLINE];  /* command line */
};
struct job_t jobs[MAXJOBS]; /* The job list */
/* End global variables */


/* Function prototypes */

/* Here are the functions that you will implement */
void eval(char *cmdline);
int builtin_cmd(char **argv);
void do_bgfg(char **argv);
void waitfg(pid_t pid);

void sigchld_handler(int sig);
void sigtstp_handler(int sig);
void sigint_handler(int sig);

/* Here are helper routines that we've provided for you */
int parseline(const char *cmdline, char **argv); 
void sigquit_handler(int sig);

void clearjob(struct job_t *job);
void initjobs(struct job_t *jobs);
int maxjid(struct job_t *jobs); 
int addjob(struct job_t *jobs, pid_t pid, int state, char *cmdline);
int deletejob(struct job_t *jobs, pid_t pid); 
pid_t fgpid(struct job_t *jobs);
struct job_t *getjobpid(struct job_t *jobs, pid_t pid);
struct job_t *getjobjid(struct job_t *jobs, int jid); 
int pid2jid(pid_t pid); 
void listjobs(struct job_t *jobs);

void usage(void);
void unix_error(char *msg);
void app_error(char *msg);
typedef void handler_t(int);
handler_t *Signal(int signum, handler_t *handler);

/*
 * main - The shell's main routine 
 */
int main(int argc, char **argv) 
{
    char c;
    char cmdline[MAXLINE];
    int emit_prompt = 1; /* emit prompt (default) */

    /* Redirect stderr to stdout (so that driver will get all output
     * on the pipe connected to stdout) */
    dup2(1, 2);

    /* Parse the command line */
    while ((c = getopt(argc, argv, "hvp")) != EOF) {
        switch (c) {
        case 'h':             /* print help message */
            usage();
	    break;
        case 'v':             /* emit additional diagnostic info */
            verbose = 1;
	    break;
        case 'p':             /* don't print a prompt */
            emit_prompt = 0;  /* handy for automatic testing */
	    break;
	default:
            usage();
	}
    }

    /* Install the signal handlers */

    /* These are the ones you will need to implement */
    Signal(SIGINT,  sigint_handler);   /* ctrl-c */
    Signal(SIGTSTP, sigtstp_handler);  /* ctrl-z */
    Signal(SIGCHLD, sigchld_handler);  /* Terminated or stopped child */

    /* This one provides a clean way to kill the shell */
    Signal(SIGQUIT, sigquit_handler); 

    /* Initialize the job list */
    initjobs(jobs);

    /* Execute the shell's read/eval loop */
    while (1) {

	/* Read command line */
	if (emit_prompt) {
	    printf("%s", prompt);
	    fflush(stdout);
	}
	if ((fgets(cmdline, MAXLINE, stdin) == NULL) && ferror(stdin))
	    app_error("fgets error");
	if (feof(stdin)) { /* End of file (ctrl-d) */
	    fflush(stdout);
	    exit(0);
	}

	/* Evaluate the command line */
	eval(cmdline);
	fflush(stdout);
	fflush(stdout);
    } 

    exit(0); /* control never reaches here */
}
  
/* 
 * eval - Evaluate the command line that the user has just typed in
 * 
 * If the user has requested a built-in command (quit, jobs, bg or fg)
 * then execute it immediately. Otherwise, fork a child process and
 * run the job in the context of the child. If the job is running in
 * the foreground, wait for it to terminate and then return.  Note:
 * each child process must have a unique process group ID so that our
 * background children don't receive SIGINT (SIGTSTP) from the kernel
 * when we type ctrl-c (ctrl-z) at the keyboard.  
*/
void eval(char *cmdline) 
{
    /* 解析输入的指令 */
    char* argv[MAXARGS];
    int bg = parseline(cmdline, argv); // bg 表示是否为后台工作

    if(argv[0] == NULL) /* 若输入为空 */
    {
        return;
    }

    /* 判断是否为内置指令 */
    if(builtin_cmd(argv))
    {
        return;
    }

    /* 设置屏蔽信号 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD); // 将 SIGCHLD 信号存入 mask
    sigprocmask(SIG_BLOCK, &mask, &prev_mask); // 将当前 mask 存入 prev_mask 同时屏蔽信号

    /* 在确认不是内部指令后,创建一个子进程 */
    pid_t pid = fork(); // pid
    if(pid < 0) /* 子进程创建失败 */
    {
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复屏蔽信号字
        perror("fork"); // 输出错误信息
        return;
    }
    else if(pid == 0) /* 子进程 */
    {
        if(setpgid(0, 0)) /* 将当前进程归到以自己的 pid 为 pgid 的进程组 */
        {
            unix_error("setpgid");
        }

        sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复屏蔽信号字
        execve(argv[0], argv, environ); // 若是 execve 正常执行,永不会返回
        printf("%s: Command not found\n", argv[0]);
        exit(1); // 程序异常退出
    }
    else /* 父进程 */
    {
        if (setpgid(pid, pid) == -1 && errno != EACCES)
        { /* 若对子进程修改组号失败 */
          /* 且不为 EACCES 情况(当子进程 execve 后父进程再修改组号就会返回该错误) */
            int saved_errno = errno;
            perror("setpgid");

            if (saved_errno != ESRCH)
            { /* 找不到符合目标的子进程,可能是 pid 不存在,或者非所属子进程 */
                kill(pid, SIGKILL); // 终止该进程
            }

            sigprocmask(SIG_SETMASK, &prev_mask, NULL);
            return;
        }

        if(!addjob(jobs, pid, (bg) ? BG : FG, cmdline)) /* 添加一个工作 */
        { /* 异常情况作业无法创建,删除该进程并回收 */
            kill(-pid, SIGKILL);
            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
            return;
        }

        if(bg)
        {
            /* 输出后台作业信息 */
            printf("[%d] (%d) %s", pid2jid(pid), pid, cmdline);
            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
        }
        else
        {
            sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
            waitfg(pid);
        }
    }

    return;
}

/* 
 * parseline - Parse the command line and build the argv array.
 * 
 * Characters enclosed in single quotes are treated as a single
 * argument.  Return true if the user has requested a BG job, false if
 * the user has requested a FG job.  
 */
int parseline(const char *cmdline, char **argv) 
{
    static char array[MAXLINE]; /* holds local copy of command line */
    char *buf = array;          /* ptr that traverses command line */
    char *delim;                /* points to first space delimiter */
    int argc;                   /* number of args */
    int bg;                     /* background job? */

    strcpy(buf, cmdline);
    buf[strlen(buf)-1] = ' ';  /* replace trailing '\n' with space */
    while (*buf && (*buf == ' ')) /* ignore leading spaces */
	buf++;

    /* Build the argv list */
    argc = 0;
    if (*buf == '\'') {
	buf++;
	delim = strchr(buf, '\'');
    }
    else {
	delim = strchr(buf, ' ');
    }

    while (delim) {
	argv[argc++] = buf;
	*delim = '\0';
	buf = delim + 1;
	while (*buf && (*buf == ' ')) /* ignore spaces */
	       buf++;

	if (*buf == '\'') {
	    buf++;
	    delim = strchr(buf, '\'');
	}
	else {
	    delim = strchr(buf, ' ');
	}
    }
    argv[argc] = NULL;
    
    if (argc == 0)  /* ignore blank line */
	return 1;

    /* should the job run in the background? */
    if ((bg = (*argv[argc-1] == '&')) != 0) {
	argv[--argc] = NULL;
    }
    return bg;
}

/* 
 * builtin_cmd - If the user has typed a built-in command then execute
 *    it immediately.  
 * 返回值约定:
 *    1 内置命令执行完毕
 *    0 非内部指令
 */
int builtin_cmd(char **argv) 
{
    if(strcmp(argv[0], "quit") == 0) /* 用户输入 quit 指令 */
    {
        exit(0);
    }
    else if(strcmp(argv[0], "jobs") == 0) /* 用户输入 jobs 指令 */
    {
        listjobs(jobs);
        return 1;
    }
    else if(strcmp(argv[0], "bg") == 0 ||
            strcmp(argv[0], "fg") == 0) /* 用户输入 bg/fg */
    {
        do_bgfg(argv);
        return 1;
    }

    return 0;     /* not a builtin command */
}

/* 
 * do_bgfg - Execute the builtin bg and fg commands
 */
void do_bgfg(char **argv) 
{
    if(argv[1] == NULL) /* 用户没有输入参数 */
    {
        printf("%s command requires PID or %%jobid argument\n", argv[0]);
        return;
    }

    /* 预处理数据 */
    int isJID = (argv[1][0] == '%');

    char* str = (isJID ? argv[1] + 1 : argv[1]);
    char* end;
    errno = 0;
    long id = strtol(str, &end, 10);
    
    /* 检查参数是否合法 */
    if (!isdigit((unsigned char)str[0]) ||
        end == str ||
        *end != '\0' ||
        errno == ERANGE)
    {/* 排除首字符为空,符号,字母,以及非纯数字等情况 */
        printf("%s: argument must be a PID or %%jobid\n", argv[0]);
        return;
    }

    /* 增加信号屏蔽 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD);
    sigaddset(&mask, SIGINT);
    sigaddset(&mask, SIGTSTP);
    sigprocmask(SIG_BLOCK, &mask, &prev_mask);

    struct job_t *job;
    if(isJID)
    { /* jid 查询方法 */
        job = getjobjid(jobs, (int)id);
    }
    else
    { /* pid 查询方法 */
        job = getjobpid(jobs, (pid_t)id);
    }

    if (job == NULL) /* 判断作业不为空 */
    {
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */

        if (isJID)
        {
            printf("%s: No such job\n", argv[1]);
        }
        else
        {
            printf("(%ld): No such process\n", id);
        }
        return;
    }

    kill(-job->pid, SIGCONT); /* 恢复进程 */
    if(strcmp(argv[0], "bg") == 0) /* 处理 bg 情况 */
    {
        job->state = BG;
        printf("[%d] (%d) %s", job->jid, job->pid, job->cmdline);
    
        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */
    }
    else if(strcmp(argv[0], "fg") == 0) /* 处理 fg 情况 */
    {
        job->state = FG;
        pid_t pid = job->pid;

        sigprocmask(SIG_SETMASK, &prev_mask, NULL); /* 恢复信号屏蔽 */

        waitfg(pid); /* 注:waitfg内部不能有多余信号屏蔽,所以这里先恢复再等待 */
    }

    return;
}

/* 
 * waitfg - Block until process pid is no longer the foreground process
 */
void waitfg(pid_t pid)
{
    /* 一套信号屏蔽机制 */
    sigset_t mask, prev_mask;

    sigemptyset(&mask);
    sigaddset(&mask, SIGCHLD);
    sigprocmask(SIG_BLOCK, &mask, &prev_mask);

    while(pid == fgpid(jobs)) /* 当目标进程仍是前台作业时 */
    {
        sigsuspend(&prev_mask); /* 临时替换信号屏蔽字并挂起进程，信号处理结束后自动恢复原屏蔽字 */
    }

    sigprocmask(SIG_SETMASK, &prev_mask, NULL); // 恢复信号屏蔽字
    return;
}

/*****************
 * Signal handlers
 *****************/

/* 
 * sigchld_handler - The kernel sends a SIGCHLD to the shell whenever
 *     a child job terminates (becomes a zombie), or stops because it
 *     received a SIGSTOP or SIGTSTP signal. The handler reaps all
 *     available zombie children, but doesn't wait for any other
 *     currently running children to terminate.  
 */
void sigchld_handler(int sig) 
{
    int originErrno = errno; // 保留原始的错误信息,避免被修改

    int status;
    pid_t pid;
    while((pid = waitpid(-1, &status, WNOHANG | WUNTRACED)) > 0)
    {
        struct job_t *job = getjobpid(jobs, pid);
        if(job == NULL) // 排除掉未注册的进程
        {
            continue;
        }

        if(WIFEXITED(status)) // 正常退出
        {
            deletejob(jobs, pid);
        }
        else if(WIFSIGNALED(status)) // 终止
        {
            printf("Job [%d] (%d) terminated by signal %d\n", job->jid, pid, WTERMSIG(status));
            deletejob(jobs, pid);
        }
        else if(WIFSTOPPED(status)) // 暂停
        {
            job->state = ST;
            printf("Job [%d] (%d) stopped by signal %d\n",
                       job->jid, pid, WSTOPSIG(status));
        }
    }

    errno = originErrno; // 恢复原错误信息
    return;
}

/* 
 * sigint_handler - The kernel sends a SIGINT to the shell whenver the
 *    user types ctrl-c at the keyboard.  Catch it and send it along
 *    to the foreground job.  
 */
void sigint_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        kill(-pid, sig); // 终止进程
    }
    return;
}

/*
 * sigtstp_handler - The kernel sends a SIGTSTP to the shell whenever
 *     the user types ctrl-z at the keyboard. Catch it and suspend the
 *     foreground job by sending it a SIGTSTP.  
 */
void sigtstp_handler(int sig) 
{
    pid_t pid = fgpid(jobs); // 找到前台作业的 pid
    if(pid > 0)
    {
        kill(-pid, sig); // 暂停进程
    }
    return;
}

/*********************
 * End signal handlers
 *********************/

/***********************************************
 * Helper routines that manipulate the job list
 **********************************************/

/* clearjob - Clear the entries in a job struct */
void clearjob(struct job_t *job) {
    job->pid = 0;
    job->jid = 0;
    job->state = UNDEF;
    job->cmdline[0] = '\0';
}

/* initjobs - Initialize the job list */
void initjobs(struct job_t *jobs) {
    int i;

    for (i = 0; i < MAXJOBS; i++)
	clearjob(&jobs[i]);
}

/* maxjid - Returns largest allocated job ID */
int maxjid(struct job_t *jobs) 
{
    int i, max=0;

    for (i = 0; i < MAXJOBS; i++)
	if (jobs[i].jid > max)
	    max = jobs[i].jid;
    return max;
}

/* addjob - Add a job to the job list */
int addjob(struct job_t *jobs, pid_t pid, int state, char *cmdline) 
{
    int i;
    
    if (pid < 1)
	return 0;

    for (i = 0; i < MAXJOBS; i++) {
	if (jobs[i].pid == 0) {
	    jobs[i].pid = pid;
	    jobs[i].state = state;
	    jobs[i].jid = nextjid++;
	    if (nextjid > MAXJOBS)
		nextjid = 1;
	    strcpy(jobs[i].cmdline, cmdline);
  	    if(verbose){
	        printf("Added job [%d] %d %s\n", jobs[i].jid, jobs[i].pid, jobs[i].cmdline);
            }
            return 1;
	}
    }
    printf("Tried to create too many jobs\n");
    return 0;
}

/* deletejob - Delete a job whose PID=pid from the job list */
int deletejob(struct job_t *jobs, pid_t pid) 
{
    int i;

    if (pid < 1)
	return 0;

    for (i = 0; i < MAXJOBS; i++) {
	if (jobs[i].pid == pid) {
	    clearjob(&jobs[i]);
	    nextjid = maxjid(jobs)+1;
	    return 1;
	}
    }
    return 0;
}

/* fgpid - Return PID of current foreground job, 0 if no such job */
pid_t fgpid(struct job_t *jobs) {
    int i;

    for (i = 0; i < MAXJOBS; i++)
	if (jobs[i].state == FG)
	    return jobs[i].pid;
    return 0;
}

/* getjobpid  - Find a job (by PID) on the job list */
struct job_t *getjobpid(struct job_t *jobs, pid_t pid) {
    int i;

    if (pid < 1)
	return NULL;
    for (i = 0; i < MAXJOBS; i++)
	if (jobs[i].pid == pid)
	    return &jobs[i];
    return NULL;
}

/* getjobjid  - Find a job (by JID) on the job list */
struct job_t *getjobjid(struct job_t *jobs, int jid) 
{
    int i;

    if (jid < 1)
	return NULL;
    for (i = 0; i < MAXJOBS; i++)
	if (jobs[i].jid == jid)
	    return &jobs[i];
    return NULL;
}

/* pid2jid - Map process ID to job ID */
int pid2jid(pid_t pid) 
{
    int i;

    if (pid < 1)
	return 0;
    for (i = 0; i < MAXJOBS; i++)
	if (jobs[i].pid == pid) {
            return jobs[i].jid;
        }
    return 0;
}

/* listjobs - Print the job list */
void listjobs(struct job_t *jobs) 
{
    int i;
    
    for (i = 0; i < MAXJOBS; i++) {
	if (jobs[i].pid != 0) {
	    printf("[%d] (%d) ", jobs[i].jid, jobs[i].pid);
	    switch (jobs[i].state) {
		case BG: 
		    printf("Running ");
		    break;
		case FG: 
		    printf("Foreground ");
		    break;
		case ST: 
		    printf("Stopped ");
		    break;
	    default:
		    printf("listjobs: Internal error: job[%d].state=%d ", 
			   i, jobs[i].state);
	    }
	    printf("%s", jobs[i].cmdline);
	}
    }
}
/******************************
 * end job list helper routines
 ******************************/


/***********************
 * Other helper routines
 ***********************/

/*
 * usage - print a help message
 */
void usage(void) 
{
    printf("Usage: shell [-hvp]\n");
    printf("   -h   print this message\n");
    printf("   -v   print additional diagnostic information\n");
    printf("   -p   do not emit a command prompt\n");
    exit(1);
}

/*
 * unix_error - unix-style error routine
 */
void unix_error(char *msg)
{
    fprintf(stdout, "%s: %s\n", msg, strerror(errno));
    exit(1);
}

/*
 * app_error - application-style error routine
 */
void app_error(char *msg)
{
    fprintf(stdout, "%s\n", msg);
    exit(1);
}

/*
 * Signal - wrapper for the sigaction function
 */
handler_t *Signal(int signum, handler_t *handler) 
{
    struct sigaction action, old_action;

    action.sa_handler = handler;  
    sigemptyset(&action.sa_mask); /* block sigs of type being handled */
    action.sa_flags = SA_RESTART; /* restart syscalls if possible */

    if (sigaction(signum, &action, &old_action) < 0)
	unix_error("Signal error");
    return (old_action.sa_handler);
}

/*
 * sigquit_handler - The driver program can gracefully terminate the
 *    child shell by sending it a SIGQUIT signal.
 */
void sigquit_handler(int sig) 
{
    printf("Terminating after receipt of SIGQUIT signal\n");
    exit(1);
}

```

</details>

经历了 16 个 trace 的考验,想必你也发现了 shell~~确实挺高深的~~,不过我们也硬啃下来了对吧*(^w^)~
> 信号屏蔽和异步处理确实非常非常头疼