To deal with tricky bugs or unexpected behaviors of such a complex system as Linux kernel is never an easy task.
What might help a lot is ability to capture some critical events for at least postmortem analysis.

What's important though capturing of events must be as less invasive as possible so we don't alter normal execution process a lot. Thus obviously `printk()` is a no go as in case of the kernel it triggers execution of way too much code as well as touches peripherals, so that more unwanted IRQs happen etc.

And our solution is to dump events just in memory buffer in form of predefined data structures. This way amount of extra instructions being executed and memory space used is minimal. That's our structure:
```
typedef struct {
	int cpu;
	unsigned long time;
	enum arc_event event;
	unsigned int cause;
	unsigned int  stat32;
	unsigned int pc;
	unsigned int efa;
	unsigned int extra; /* Traps: Syscall num, Intr: IRQ, Excep */
	unsigned int task;
	unsigned int sp;
} timeline_log_t;
```

We dump those structures in statically-allocated array `timeline_log`.

And now the most interesting part - how do we human beings read/interpret that binary dump?
We just ask debugger to do interpretation as it knows how that structure looks like and even which definitions mean what. Just open `timeline_log` in MDB's `Global Variables` view.

![timeline_log in MDB's Global Variables view](https://user-images.githubusercontent.com/1618098/55858586-c15fe080-5b78-11e9-8f0a-3b8b5666cdd4.png)