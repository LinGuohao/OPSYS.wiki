```c
struct sigaction
{
    void (*sa_handler)(int);
    void (*sa_sigaction)(int, siginfo_t*, void*);
    sigset_t sa_mask;
    int sa_flags;
};
```
![sigaction](image/sigaction.png)
[sigaction](https://www.jianshu.com/p/bf4476440515)
