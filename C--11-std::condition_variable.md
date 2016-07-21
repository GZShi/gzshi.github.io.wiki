原文：http://en.cppreference.com/w/cpp/thread/condition_variable

`condition_variable`是一个同步原语，该类型的变量可以使用它阻塞一个或同时阻塞多个线程，当其它的线程修改了条件变量并且通知这个`condition_variable`变量时，这些阻塞的线程将继续执行。

线程修改条件变量状态需要这几个步骤：

1. 获取一个`std::mutex`变量（一般通过`std::lock_guard`获得）
1. 修改锁状态
1. 执行`condition_variable`变量的`notify_one`或`notify_all`方法

就算共享变量是原子态（atomic）的，在修改其状态的时候也必须使用互斥量（mutex）控制，以保证器状态修改事件能正确地通知到各个等待线程。

任何使用`std::condition_variable`进行等待操作的线程，需要：

1. 获取一个`std::unique_lock<std::mutex>`变量，这个互斥量（mutex）同时用来保护共享变量（shared variable）
1. 执行`wait`，`wait_for`或者`wait_until`这些等待操作会***自动释放***这些互斥量，并且将执行操作的线程暂停
1. 当这些条件变量被修改、等待超时或spurious wakeup发生，这个暂停的线程将会被唤醒

示例：  
```cpp
#include <iostream>
#include <string>
#include <thread>
#include <mutex>
#include <condition_variable>
 
std::mutex m;
std::condition_variable cv;
std::string data;
bool ready = false;
bool processed = false;
 
void worker_thread()
{
    // Wait until main() sends data
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, []{return ready;});
 
    // after the wait, we own the lock.
    std::cout << "Worker thread is processing data\n";
    data += " after processing";
 
    // Send data back to main()
    processed = true;
    std::cout << "Worker thread signals data processing completed\n";
 
    // Manual unlocking is done before notifying, to avoid waking up
    // the waiting thread only to block again (see notify_one for details)
    lk.unlock();
    cv.notify_one();
}
 
int main()
{
    std::thread worker(worker_thread);
 
    data = "Example data";
    // send data to the worker thread
    {
        std::lock_guard<std::mutex> lk(m);
        ready = true;
        std::cout << "main() signals data ready for processing\n";
    }
    cv.notify_one();
 
    // wait for the worker
    {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, []{return processed;});
    }
    std::cout << "Back in main(), data = " << data << '\n';
 
    worker.join();
}
```  
输出：  
```
main() signals data ready for processing
Worker thread is processing data
Worker thread signals data processing completed
Back in main(), data = Example data after processing
```  
