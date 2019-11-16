````java
    private final AtomicInteger ctl = new AtomicInteger(ctlOf(RUNNING, 0));
    // 高3位和低29位分别表示状态和线程数
    private static final int COUNT_BITS = Integer.SIZE - 3;
    // 1左移29位减一得到低29位都是1，即线程的最大数量，大概5亿多
    private static final int CAPACITY   = (1 << COUNT_BITS) - 1;

    // runState is stored in the high-order bits
    // 1110 0000 0000 0000 0000 0000 0000 0000
    private static final int RUNNING    = -1 << COUNT_BITS;
    // 0000 0000 0000 0000 0000 0000 0000 0000
    private static final int SHUTDOWN   =  0 << COUNT_BITS;
    // 0010 0000 0000 0000 0000 0000 0000 0000
    private static final int STOP       =  1 << COUNT_BITS;
    // 0100 0000 0000 0000 0000 0000 0000 0000
    private static final int TIDYING    =  2 << COUNT_BITS;
    // 0110 0000 0000 0000 0000 0000 0000 0000
    private static final int TERMINATED =  3 << COUNT_BITS;

    // 高3位的状态值--线程池状态
    private static int runStateOf(int c)     { return c & ~CAPACITY; }
    // 后29位状态值--工作线程数
    private static int workerCountOf(int c)  { return c & CAPACITY; }
    // 合并状态
    private static int ctlOf(int rs, int wc) { return rs | wc; }
````

**runState**下面这些值去控制整个生命周期；  
**RUNNING**:    接收新任务处理队列中的任务；  
**SHUTDOWN**:   不接收新任务，但是处理队列中的任务；  
**STOP**:       不接收新任务，但是处理队列中的任务并且中断正在处理的任务；   
**TIDYING**:    所有任务都终止，线程数为0， 线程过度到TIDYING时会调用terminated钩子方法；  
**TERMINATED**: terminated方法执行完成；  
  
**execute方法**
````java
    public void execute(Runnable command) {
        if (command == null)
            throw new NullPointerException();
        /*
         * Proceed in 3 steps:
         *
         * 1. If fewer than corePoolSize threads are running, try to
         * start a new thread with the given command as its first
         * task.  The call to addWorker atomically checks runState and
         * workerCount, and so prevents false alarms that would add
         * threads when it shouldn't, by returning false
         * 1.如果运行的线程数小于corePoolSize ，尝试去启动一个新的线程去运行作为第一个任务
         *
         * 2. If a task can be successfully queued, then we still need
         * to double-check whether we should have added a thread
         * (because existing ones died since last checking) or that
         * the pool shut down since entry into this method. So we
         * recheck state and if necessary roll back the enqueuing if
         * stopped, or start a new thread if there are none.
         *
         * 3. If we cannot queue task, then we try to add a new
         * thread.  If it fails, we know we are shut down or saturated
         * and so reject the task.
         */
        int c = ctl.get();
        // 工作线程数量小于corePoolSize
        if (workerCountOf(c) < corePoolSize) {
            // 添加线程并执行任务
            if (addWorker(command, true))
                return;
            c = ctl.get();
        }
        // 线程数大于核心线程数
        // 如果线程池running状态且添加任务到队列成功
        if (isRunning(c) && workQueue.offer(command)) {
            int recheck = ctl.get();
            // 如果线程池不是运行状态，队列移除任务，使用拒绝策略处理任务
            if (! isRunning(recheck) && remove(command))
                reject(command);
            // 
            else if (workerCountOf(recheck) == 0)
                addWorker(null, false);
        }
        // 队列满，添加线程失败，使用拒绝策略处理任务
        else if (!addWorker(command, false))
            reject(command);
    }
````

**addWorker方法**
````java
    private boolean addWorker(Runnable firstTask, boolean core) {
        retry:
        for (;;) {
            int c = ctl.get();
            // 线程池状态
            int rs = runStateOf(c);

            // Check if queue empty only if necessary.
            // 如果运行状态大于等于SHUTDOWN，不再接受新的任务，返回false
            // 如果运行状态等于SHUTDOWN且firstTask不为空，继续执行下去，如果firstTask为空，queue为空，
            // 返回false，否则继续执行；只要SHUTDOWN状态下还有任务在，就需要往下执行，可能需要新建worker执行
            if (rs >= SHUTDOWN &&
                ! (rs == SHUTDOWN &&
                   firstTask == null &&
                   ! workQueue.isEmpty()))
                return false;

            for (;;) {
                // 线程池中运行的线程池数
                int wc = workerCountOf(c);
                // 如果线程数量大于容量或者当core为true时wc大于等于核心线程数，
                // 当core为falsewc大于等于最大线程数量时，返回false
                if (wc >= CAPACITY ||
                    wc >= (core ? corePoolSize : maximumPoolSize))
                    return false;
                // 状态值+1
                if (compareAndIncrementWorkerCount(c))
                    break retry;
                c = ctl.get();  // Re-read ctl
                // 当前装填不等于和之前状态值不等进行自悬操作
                if (runStateOf(c) != rs)
                    continue retry;
                // else CAS failed due to workerCount change; retry inner loop
            }
        }
        // 工作线程是否开始
        boolean workerStarted = false;
        // 工作线程是否添加成功
        boolean workerAdded = false;
        Worker w = null;
        try {
            // 创建一个工作线程
            w = new Worker(firstTask);
            final Thread t = w.thread;
            if (t != null) {
                // 可重入互斥锁
                final ReentrantLock mainLock = this.mainLock;
                // 加锁
                mainLock.lock();
                try {
                    // Recheck while holding lock.
                    // Back out on ThreadFactory failure or if
                    // shut down before lock acquired.
                    // 线程池中运行的线程数
                    int rs = runStateOf(ctl.get());
                    //如果rs是RUNNING或者SHUTDOWN且firstTask为null
                    //因为SHUTDOWN时还需要执行queue中的任务 
                    if (rs < SHUTDOWN ||
                        (rs == SHUTDOWN && firstTask == null)) {
                        if (t.isAlive()) // precheck that t is startable
                            throw new IllegalThreadStateException();
                        // 往线程池中添加worker
                        workers.add(w);
                        int s = workers.size();
                        // 记录线程池出现的最大线程数量
                        if (s > largestPoolSize)
                            largestPoolSize = s;
                        workerAdded = true;
                    }
                } finally {
                    mainLock.unlock();
                }
                if (workerAdded) {
                    // 启动worker
                    t.start();
                    workerStarted = true;
                }
            }
        } finally {
            if (! workerStarted)
                addWorkerFailed(w);
        }
        return workerStarted;
    }
````