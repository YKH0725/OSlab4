# Lab4 进程管理 实验报告
2313923 叶坤豪 
2314033 潘涛
2213633 翟玉坤
## 练习1：分配并初始化一个进程控制块（需要编码）

**问题**

alloc_proc函数（位于kern/process/proc.c中）负责分配并返回一个新的struct proc_struct结构，用于存储新建立的内核线程的管理信息。ucore需要对这个结构进行最基本的初始化，你需要完成这个初始化过程。请在实验报告中简要说明你的设计实现过程。

**解答**

我们在proc.h找到proc_struct的定义部分,如下：

```cpp
struct proc_struct
{
    enum proc_state state;        // Process state
    int pid;                      // Process ID
    int runs;                     // the running times of Proces
    uintptr_t kstack;             // Process kernel stack
    volatile bool need_resched;   // bool value: need to be rescheduled to release CPU?
    struct proc_struct *parent;   // the parent process
    struct mm_struct *mm;         // Process's memory management field
    struct context context;       // Switch here to run process
    struct trapframe *tf;         // Trap frame for current interrupt
    uintptr_t pgdir;              // the base addr of Page Directroy Table(PDT)
    uint32_t flags;               // Process flag
    char name[PROC_NAME_LEN + 1]; // Process name
    list_entry_t list_link;       // Process link list
    list_entry_t hash_link;       // Process hash list
};
```

alloc_proc函数的作用是分配一个新的proc_struct内存块，并进行初始化PCB的各项字段为默认值。在alloc_proc函数中，已经为进程proc分配了一个内存块了，我们需要实现的就是对这个进程的所有属性进行初始化操作。根据实验指导书，我们可以知道大部分成员变量的初始化是直接进行清零处理，而其中state、pid、pgdir需要设置默认值。对于state，表示是当前进程的状态（有PROC_UNINIT、PROC_SLEEPING、PROC_RUNNABLE、PROC_ZOMBIE四种），在这里需要设置为PROC_UNINIT，表示设置进程为“初始”态。对于pid，表示是进程的编号，这里初始化为-1，表示进程程的“身份证号”还没有办好。对于pgdir，保存的就是每个进程的页表根节点的物理地址，由于该内核线程在内核中运行，故采用为uCore内核已经建立的页表，即设置为在uCore内核页表的起始地址boot_pgdir_pa。完整的实现如下：

```cpp
static struct proc_struct *
alloc_proc(void)
{
    struct proc_struct *proc = kmalloc(sizeof(struct proc_struct));
    if (proc != NULL)
    {
        proc->state = PROC_UNINIT;
        proc->pid = -1;
        proc->runs = 0;
        proc->kstack = 0;
        proc->need_resched = 0;
        proc->parent = NULL;
        proc->mm = NULL;
        memset(&(proc->context),0,sizeof(struct context));
        proc->tf = NULL;
        proc->pgdir = boot_pgdir_pa;
        proc->flags = 0;
        memset(proc->name,0,PROC_NAME_LEN+1);
    }
    return proc;
}
```

**问题**

请说明proc_struct中struct context context和struct trapframe *tf成员变量含义和在本实验中的作用是啥？（提示通过看代码和编程调试可以判断出来）

**解答**

1. context 中保存了进程执行的上下文，也就是几个关键的寄存器的值。这些寄存器的值用于在进程切换中还原之前进程的运行状态。我们可以看到context是由ra，sp，s0~s11共14个寄存器构成。在进程切换时，会首先找到合适的进程（在本实验中是由0到1进程进行切换），然后调用proc_run（）函数，在其中通过switch_to函数进行进程上下文的保存与恢复。在操作系统中，进程上下文指的是进程在某一时刻的运行现场。为了让进程在被打断后能够原样继续，我们需要把当下的 CPU 状态保存下来。直观地理解，可以先把它看作把所有寄存器的值都保存到内存里，稍后再原样恢复回寄存器。等该进程再次被调度时，再把这些值恢复回去。
   
```cpp
struct context
{
    uintptr_t ra;
    uintptr_t sp;
    uintptr_t s0;
    uintptr_t s1;
    uintptr_t s2;
    uintptr_t s3;
    uintptr_t s4;
    uintptr_t s5;
    uintptr_t s6;
    uintptr_t s7;
    uintptr_t s8;
    uintptr_t s9;
    uintptr_t s10;
    uintptr_t s11;
};
```


2. tf里保存了进程的中断帧，且结构定义如下，包括32个通用寄存器以及和异常相关的寄存器。当进程从用户空间跳进内核空间的时候，进程的执行状态被保存在了中断帧中。系统调用可能会改变用户寄存器的值，我们可以通过调整中断帧来使得系统调用返回特定的值。

```cpp
struct pushregs
{
    uintptr_t zero; // Hard-wired zero
    uintptr_t ra;   // Return address
    uintptr_t sp;   // Stack pointer
    ......
    uintptr_t t6;   // Temporary
};

struct trapframe
{
    struct pushregs gpr;
    uintptr_t status;
    uintptr_t epc;
    uintptr_t badvaddr;
    uintptr_t cause;
};
```

在本实验中，在内核线程创建的过程中，kernel_thread 函数通过一个局部变量 tf 来放置保存内核线程的临时中断帧。这个中断帧保存了该进程的寄存器状态、栈指针、程序计数器（PC）等关键信息。

```cpp
int kernel_thread(int (*fn)(void *), void *arg, uint32_t clone_flags)
{
    struct trapframe tf;
    memset(&tf, 0, sizeof(struct trapframe));
    tf.gpr.s0 = (uintptr_t)fn;
    tf.gpr.s1 = (uintptr_t)arg;
    tf.status = (read_csr(sstatus) | SSTATUS_SPP | SSTATUS_SPIE) & ~SSTATUS_SIE;
    tf.epc = (uintptr_t)kernel_thread_entry;
    return do_fork(clone_flags | CLONE_VM, 0, &tf);
}
```

随后，kernel_thread函数将中断帧的指针传递给do_fork函数，而do_fork函数会调用copy_thread函数来在新创建的进程内核栈上专门给进程的中断帧分配一块空间。copy_thread如下。copy_thread 在新进程的内核栈顶写入初始 trapframe，并把地址存入 proc->tf，设置好 a0/epc，使新进程被调度后能从该 trapframe 恢复并开始执行。proc->context.sp 指向 proc->tf，switch_to 切换后通过 forkret/forkrets 使用 proc->tf 恢复寄存器并返回到用户态或线程入口。

```
static void
copy_thread(struct proc_struct *proc, uintptr_t esp, struct trapframe *tf) {
    proc->tf = (struct trapframe *)(proc->kstack + KSTACKSIZE - sizeof(struct trapframe));
    *(proc->tf) = *tf;

    // Set a0 to 0 so a child process knows it's just forked
    proc->tf->gpr.a0 = 0;
    proc->tf->gpr.sp = (esp == 0) ? (uintptr_t)proc->tf : esp;

    proc->context.ra = (uintptr_t)forkret;
    proc->context.sp = (uintptr_t)(proc->tf);
}
```

总结：proc->tf 是内核与进程用户/线程上下文之间的桥梁，用于保存 trap 时的寄存器状态、在 fork/创建线程时设置初始寄存器状态，并作为恢复执行（返回用户或启动线程）的关键数据结构。


## 练习2 为新创建的内核线程分配资源 

## 练习2要求 完成在kern/process/proc.c中的do_fork函数中的处理过程，简要说明你的设计实现过程，并回答如下问题：请说明ucore是否做到给每个新fork的线程一个唯一的id？请说明你的分析和理由。

### 练习2实现
```
    if ((proc = alloc_proc()) == NULL) {
        goto fork_out;
    } // call alloc_proc to allocate a proc_struct

    if (setup_kstack(proc) != 0) {
        goto bad_fork_cleanup_proc;
    } // call setup_kstack to allocate a kernel stack for child process

    if (copy_mm(clone_flags, proc) != 0) {
        goto bad_fork_cleanup_kstack;
    } // call copy_mm to dup OR share mm according clone_flag

    copy_thread(proc, stack, tf); // call copy_thread to setup tf & context in proc_struct

    // insert proc_struct into hash_list && proc_list
    bool intr_flag;
    local_intr_save(intr_flag);
    {
        proc->pid = get_pid();
        hash_proc(proc);
        list_add(&proc_list, &(proc->list_link));
        nr_process++;
    }
    local_intr_restore(intr_flag);

    wakeup_proc(proc); // call wakeup_proc to make the new child process RUNNABLE

    ret = proc->pid; // set ret value using child proc's pid
```
do_fork函数实现过程大致可以分为以下步骤:

分配进程控制块->分配内核栈空间->复制内存管理信息->复制执行上下文->加入进程列表并分配PID->唤醒新进程->返回新进程的PID

### 问题回答

- 请说明ucore是否做到给每个新fork的线程一个唯一的id？请说明你的分析和理由。

做到了，因为在proc.c中，get_pid函数会遍历所有现有进程来避免重复，以及local_intr_save会确保 PID 分配和加入列表的原子性从而防止在分配过程中发生进程切换导致重复分配。

## 练习3：编写proc_run 函数（需要编码）
proc_run用于将指定的进程切换到CPU上运行。它的大致执行步骤包括：

- 检查要切换的进程是否与当前正在运行的进程相同，如果相同则不需要切换。
- 禁用中断。你可以使用/kern/sync/sync.h中定义好的宏local_intr_save(x)和local_intr_restore(x)来实现关、开中断。
- 切换当前进程为要运行的进程。
- 切换页表，以便使用新进程的地址空间。/libs/riscv.h中提供了lsatp(unsigned int pgdir)函数，可实现修改SATP寄存器值的功能。
- 实现上下文切换。/kern/process中已经预先编写好了switch.S，其中定义了switch_to()函数。可实现两个进程的context切换。
- 允许中断。

### 代码实现
代码实现如下：
```c
void proc_run(struct proc_struct *proc)
{
    if (proc != current)
    {
        
         bool intr_flag;
         struct proc_struct *prev = current, *next = proc;
         local_intr_save(intr_flag);//保存中断开关状态
         {
             current = proc;//设置当前进程为proc
             lsatp(next->pgdir);
             switch_to(&(prev->context), &(next->context));//切换当前进程和新进程的上下文
         }
         local_intr_restore(intr_flag);//恢复中断开关状态
    }
}
```

### 问题回答

**问题：**在本实验的执行过程中，创建且运行了几个内核线程？

**回答：**2个内核线程。idleproc，主要功能是在系统没有其他任务需要执行时，占用 CPU 时间，同时便于进程调度的统一化；initproc，在本实验中的功能为输出一段字符串hello world。

## 扩展练习 Challenge
### Challenge1：
说明语句local_intr_save(intr_flag);....local_intr_restore(intr_flag);是如何实现开关中断的？

**回答：**
在sync.h中，定义了\__intr_save和\__intr_restore两个函数,并通过define进行宏定义包装。
```c
static inline bool __intr_save(void) {
    if (read_csr(sstatus) & SSTATUS_SIE) {  // 检查SSTATUS寄存器的SIE位
        intr_disable();                     // 如果中断开启，则关闭中断
        return 1;                           // 返回true表示之前中断是开启的
    }
    return 0;                               // 返回false表示之前中断就是关闭的
}

static inline void __intr_restore(bool flag) {
    if (flag) {
        intr_enable();                      // 根据保存的状态恢复中断
    }
}
#define local_intr_save(x) \
    do {                   \
        x = __intr_save(); \
    } while (0)
#define local_intr_restore(x) __intr_restore(x);
```
在proc_run函数里的具体执行过程：

1. local_intr_save(intr_flag)
- 读取 sstatus CSR 寄存器

- 检查 SSTATUS_SIE 位（Supervisor Interrupt Enable）

- 如果SIE=1（中断开启）：调用 intr_disable() 清除SIE位，返回true

- 如果SIE=0（中断关闭）：直接返回false

- 将结果保存到 intr_flag 变量

2.保护区内的操作：
- 修改当前进程指针 current

- 切换页表寄存器 satp

- 执行上下文切换 switch_to

- 所有这些操作都在中断关闭状态下执行，保证原子性

3.local_intr_restore(intr_flag)

- 检查保存的 intr_flag

- 如果为true（之前中断是开启的）：调用 intr_enable() 设置SIE位

- 如果为false（之前中断就是关闭的）：什么也不做

### Challenge2：

深入理解不同分页模式的工作原理（思考题）

get_pte()函数（位于kern/mm/pmm.c）用于在页表中查找或创建页表项，从而实现对指定线性地址对应的物理页的访问和映射操作。这在操作系统中的分页机制下，是实现虚拟内存与物理内存之间映射关系非常重要的内容。

- get_pte()函数中有两段形式类似的代码， 结合sv32，sv39，sv48的异同，解释这两段代码为什么如此相像。
- 目前get_pte()函数将页表项的查找和页表项的分配合并在一个函数里，你认为这种写法好吗？有没有必要把两个功能拆开？

**回答：**
一.
首先找到这两段相似的代码。

```c
// 第一段：处理Level 2页目录项
pde_t *pdep1 = &pgdir[PDX1(la)];
if (!(*pdep1 & PTE_V)) {
    // 分配并初始化Level 2页表
    struct Page *page;
    if (!create || (page = alloc_page()) == NULL) return NULL;
    set_page_ref(page, 1);
    uintptr_t pa = page2pa(page);
    memset(KADDR(pa), 0, PGSIZE);
    *pdep1 = pte_create(page2ppn(page), PTE_U | PTE_V);
}

// 第二段：处理Level 1页目录项  
pde_t *pdep0 = &((pte_t *)KADDR(PDE_ADDR(*pdep1)))[PDX0(la)];
if (!(*pdep0 & PTE_V)) {
    // 分配并初始化Level 1页表
    struct Page *page;
    if (!create || (page = alloc_page()) == NULL) return NULL;
    set_page_ref(page, 1);
    uintptr_t pa = page2pa(page);
    memset(KADDR(pa), 0, PGSIZE);
    *pdep0 = pte_create(page2ppn(page), PTE_U | PTE_V);
}
```
然后我们分析原因：

1.RISC-V的多级页表设计具有递归对称性

- 每一级的结构完全相同：都是4096字节的页，包含512个8字节的页表项

- 每一级的查找逻辑相同：用地址的对应9位作为索引

- 每一级的分配逻辑相同：都需要分配物理页并初始化

2.页表项格式统一

无论在哪一级，页表项(PTE)的格式都是相同的：

PTE_V: 有效位

PTE_R/W/X: 权限位

PPN: 物理页号

3.SV32/SV39/SV48的一致性

这种对称性在不同地址宽度下保持一致

| 模式  |级别数   |每级位数   |相似   |
| ------------ | ------------ | ------------ | ------------ |
|SV32   |2级   | 10+10+12  |  两级操作相似 |
|SV39   |3级   |  9+9+9+12 |  三级操作相似|
| SV48  |4级   | 9+9+9+9+12 |  四级操作相似|

二.
我认为当前是合理的。

当前合并设计的优点：
- 接口简洁
- 自动级联分配：自动处理中间页表的分配
- 原子性操作：查找和分配在同一个函数中完成
- 代码复用：避免重复的逻辑

如果把他们拆分的话，虽然在函数调用和错误处理上更加灵活，但缺点是接口复杂度增加，多次函数调用可能会产生额外的开销，并且代码重复，各级别的相似逻辑需要重复实现。

## 重要知识点

### 1. 进程管理与进程控制块（PCB）
#### 实验中体现:

```c
struct proc_struct {
    enum proc_state state;    // 进程状态
    int pid;                  // 进程ID
    uintptr_t kstack;         // 内核栈
    struct mm_struct *mm;     // 内存管理
    struct context context;   // 上下文
    struct trapframe *tf;     // 陷阱帧
    // ...
};
```

#### OS原理对应：
- 进程概念：程序的执行实例，拥有独立资源

- PCB作用：操作系统管理进程的核心数据结构

#### 理解与差异：

- 含义：实验中的proc_struct就是PCB的具体实现

- 关系：原理中的抽象概念在实验中具体化为数据结构

- 差异：实验简化了真实OS的PCB，缺少文件描述符、信号等复杂字段

### 2. 进程状态与状态转换

#### 实验中体现:

```c
enum proc_state {
    PROC_UNINIT,  // 未初始化
    PROC_SLEEPING, // 睡眠
    PROC_RUNNABLE, // 可运行
    PROC_ZOMBIE   // 僵尸
};
```

#### OS原理对应：
- 进程五状态模型：新建、就绪、运行、阻塞、终止

- 状态转换：由系统调用和调度引起状态变化

#### 理解与差异：

- 含义：实验实现了简化的四状态模型

- 关系：对应原理中的核心状态，合并了"运行"和"就绪"

- 差异：缺少"挂起"状态，简化了状态转换的复杂性

### 3. 进程调度与上下文切换

#### 实验中体现:

```c
void switch_to(struct context *from, struct context *to);
void proc_run(struct proc_struct *proc);
```

#### OS原理对应：
- 上下文切换：保存当前进程状态，恢复新进程状态

- 调度策略：决定哪个进程获得CPU

#### 理解：

- 含义：switch_to用汇编实现寄存器保存/恢复

- 关系：具体实现了原理中的上下文切换概念

### 4. 中断与异常处理

#### 实验中体现:

```c
static inline bool __intr_save(void) {
    if (read_csr(sstatus) & SSTATUS_SIE) {
        intr_disable();
        return 1;
    }
    return 0;
}
```

#### OS原理对应：
- 中断分类：硬件中断、软件异常、系统调用

- 中断处理：保存现场、处理中断、恢复现场

#### 理解与差异：

- 含义：实验通过RISC-V的CSR寄存器控制中断

- 关系：具体实现了原理中的中断屏蔽机制

- 差异：实验关注内核态中断，用户态中断处理较简单



